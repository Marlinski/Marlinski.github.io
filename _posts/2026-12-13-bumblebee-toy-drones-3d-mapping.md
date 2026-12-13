---
layout: post
title: "Mapping my living room with a toy drone"
date: 2026-12-13
tags: [drone, rust, 3d, computer-vision, ml, esp32]
blurb: "Two cheap WiFi drones, a reverse-engineered protocol, an ESP32 bridge, and four attempts at turning their video into a 3D room."
---

I had two cheap WiFi toy drones lying around and two questions: can I fly them
from my laptop, and can I turn what their camera sees into a 3D model of the
room? No calibration rig, no planned flight path, no lidar. Just me flying
around the living room, and the computer working out the rest.

A person doesn't need a calibrated camera to understand a room from a shaky
video. It turns out a computer doesn't either anymore, but it took me a few
failed attempts to get there. This post goes through the weekend in order,
including the parts that didn't work.

The code is on GitHub: [Marlinski/bumblebee](https://github.com/Marlinski/bumblebee).
Rust for everything that talks to the drone, some Python for the ML side.

## The drones

![The Broadream mini foldable](/images/posts/bumblebee/broadream.jpg)

The red one is a Broadream mini foldable, normally flown with an app called
RCFPVPro. Its camera is mounted upside down and tilted toward the floor, which
ends up mattering a lot.

![The Kavoid K55](/images/posts/bumblebee/k55.jpg)

The grey one is a Kavoid K55, with brushless motors and a camera on a small
tilting gimbal, flown with an app called KY UFO. It looks like the more serious
of the two.

Both create their own WiFi access point, the phone joins it, and everything
goes over UDP. Video is 640×360 MJPEG at around 20 fps, with plenty of
compression artifacts.

## Step 1: talking to the drones

There is no documentation, so I downloaded the APKs, decompiled them with
[jadx](https://github.com/skylot/jadx), and read the Java until it made sense.

For the Broadream, the control protocol is simple. A 14-byte frame is sent 25
times per second to UDP port 7080:

<pre class="post-pre"><span class="hl-dim">CC 5A 01 83 09 | 66</span> <span class="hl-a">ROLL PITCH THR YAW</span> <span class="hl-b">FLAGS</span> <span class="hl-c">X1</span> <span class="hl-dim">99 |</span> <span class="hl-c">X2</span>
<span class="sh-comment"># idle</span>
<span class="hl-dim">CC 5A 01 83 09   66</span> <span class="hl-a">80   80    80  80 </span> <span class="hl-b">00   </span> <span class="hl-c">00</span> <span class="hl-dim">99  </span> <span class="hl-c">74</span></pre>

<span class="hl-a">Sticks</span> are centred at <code class="hl-a">0x80</code>,
<span class="hl-b">flags</span> are bits (<code class="hl-b">0x01</code> takeoff,
<code class="hl-b">0x02</code> land, <code class="hl-b">0x04</code> emergency stop,
<code class="hl-b">0x08</code> flip), and there are two
<span class="hl-c">XOR checksums</span>. The video
comes back split across UDP packets, and it is "encrypted": in each packet,
one byte at a position derived from the frame id and sequence number is XORed
with `0xFF`. One byte per packet.

The K55 is more involved. It has a Bouffalo BL60x WiFi chip, an RTSP server
sending RTP/JPEG video ([RFC 2435](https://datatracker.ietf.org/doc/html/rfc2435),
which I had to implement), a heartbeat to keep the session alive (the server
silently drops the stream about 15 s after `PLAY` if nothing pokes it), and
flight commands on a separate UDP port.

Both end up behind one Rust trait, with one module per drone family, and a CLI
called `bumblebee`: `probe` (video only), `fly` (keyboard), `record`,
`mission`, and a fake drone simulator so I can test without flying anything
into the furniture.

## Step 1b: the bridge

To talk to the drone, the laptop has to join the drone's WiFi, which means
losing the internet. The laptop's WiFi card isn't great at range either.

So I put a microcontroller in the middle. I had just come back from Shenzhen,
where I took part in [MuShenzhen](https://mushenzhen.xyz), and that's where I
came across this neat little device, so this was a good occasion to put it to
use:

![M5Stack StickS3 acting as the WiFi bridge](/images/posts/bumblebee/sticks3.jpg)

An M5Stack StickS3 (ESP32-S3), plugged in over USB. The ESP32 joins the drone's
WiFi and relays everything to the laptop over USB with a small framed protocol
(COBS-encoded messages). The firmware is Rust too
([esp-hal](https://github.com/esp-rs/esp-hal) + embassy), and it does a bit
more than relay:

- it resends the control frame at 25 Hz on its own, so a hiccup on the laptop
  doesn't make the drone stutter;
- if the laptop goes silent for 600 ms, it sends LAND (or hover, for drones
  with optical flow) for 3 s. I didn't want a panic on the laptop to leave
  the drone flying with its last command.

The USB link tops out around 630–790 KB/s depending on the board, which is
enough for the video. A XIAO ESP32-S3 with an external antenna got 20 fps
where an ESP32-C6 without one got 13.

One trap for whoever tries this next: the bridge remembers which IP it is
targeting. Switching from the K55 to the Broadream gave me no video, because
the bridge was still talking to the K55's address. That's fixed now.

Here is what the drone sees, sped up 4×:

<video controls muted loop playsinline style="max-width:100%" src="/images/posts/bumblebee/flight-broadream.mp4"></video>

## Attempt 1: writing my own SLAM

The classic approach is [visual SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping):
detect corners in each frame (FAST-9), describe them (rotated BRIEF, as in
ORB), match them between frames, solve for the camera motion, triangulate 3D
points, keep keyframes, optimise, repeat. I wrote it in Rust, with a two-view
initialisation, a local map and relocalisation, and it worked well on the
simulator.

It needs the camera intrinsics (focal length, optical centre, lens
distortion), so I printed a checkerboard, taped it to the wall and calibrated:
116 views, 0.71 px reprojection error. The printer had scaled the page, so the
"25 mm" squares were actually 22.875 mm. It's worth measuring the printout.

Then I flew the real drone:

![Homemade SLAM on a real flight: a few textured shards](/images/posts/bumblebee/1-homemade-slam.jpg)

A few patches of texture floating in empty space. On the K55 it was worse:
five keyframes and a handful of points.

![Homemade SLAM on the K55 flight](/images/posts/bumblebee/1-homemade-slam-k55.jpg)

Everything that makes SLAM work is missing here: low resolution, heavy JPEG
artifacts, motion blur whenever the drone tilts, a rolling-shutter camera on a
vibrating frame, and a pilot who mostly rotates on the spot, which gives
almost no parallax to triangulate from. Corner matching doesn't find enough
reliable correspondences.

## Attempt 2: COLMAP

Next I tried [COLMAP](https://colmap.github.io/), the reference
structure-from-motion pipeline (through `pycolmap`). Offline, on all frames,
with a self-calibrating camera model (`SIMPLE_RADIAL`), sequential matching
plus loop pairs.

![COLMAP on the K55 flight: a sparse, fragmented cloud](/images/posts/bumblebee/2-colmap-k55.jpg)

Better: you can roughly see the outline of the room. But it's sparse, and
COLMAP split the flight into several disconnected models. Same root cause: not
enough good feature matches.

## Attempt 3: VGGT

[VGGT](https://github.com/facebookresearch/vggt) (Visual Geometry Grounded
Transformer, from Meta and Oxford's VGG, best paper at CVPR 2025) is a
transformer of about a billion parameters that takes a set of images and, in
a single forward pass, predicts for each one:

- the camera pose and intrinsics, so no calibration is needed;
- a depth map;
- a confidence map, how sure it is about each pixel.

There is no feature matching and no iterative optimisation. It has seen
enough rooms to know what one looks like.

I first ran it on my laptop's CPU. It used all 16 GB of RAM and the OOM killer
picked my terminal. So the GPU work moved to an M2 MacBook (8 GB) over ssh,
using Apple's MPS backend: the large aggregator in float16, the small
prediction heads in float32, and the weights memory-mapped so they fit. 8
frames take about 11 s, 32 frames about 97 s.

32 frames of the K55 flight:

![VGGT on 32 frames of the K55 flight](/images/posts/bumblebee/3-vggt-32-frames-k55.jpg)

That is the room: walls, shelves, the sofa, from 32 frames picked more or less
at random and no calibration. This was the first result that actually looked
like the place.

## Attempt 4: the whole flight, in chunks

32 frames isn't a flight, and VGGT's memory grows with the number of images.
So, following [VGGT-Long](https://github.com/DengKaiCQ/VGGT-Long):

1. **Pick frames.** Cut the video into half-second windows and keep the
   sharpest frame of each. Sharpness is the variance of the Laplacian: a
   blurry image has no strong edges, so its second derivative is flat. Then
   drop the blurriest 15 %.
2. **Run VGGT on chunks** of 24 frames that overlap by 8.
3. **Stitch the chunks.** The 8 shared frames have a 3D point per pixel in
   both chunks. Find the similarity transform (rotation, translation and
   scale, since VGGT doesn't know the true scale) that best maps one onto the
   other: RANSAC to ignore the outliers, then iteratively reweighted least
   squares to refine.
4. **Cache every chunk on disk.** The Mac went to sleep in the middle of the
   first run; `caffeinate` fixes that.

![Chunked VGGT on the whole K55 flight](/images/posts/bumblebee/4-vggt-chunked-k55.jpg)

Then I did a second, slower flight with the Broadream, 4½ minutes long, and it
did much better than the K55:

![Chunked VGGT on the Broadream flight: 424 cameras](/images/posts/bumblebee/4-vggt-chunked-broadream.jpg)

424 of 460 frames placed, with alignment residuals between 1 and 5 %. A camera
tilted toward the floor sees a lot of texture (parquet, rugs) and sees objects
from above, which is much easier than a horizontal camera facing white walls.
The first render was upside down, because the camera is mounted upside down,
which I had written in a config file and then forgotten.

## Fusing it into one surface

At this point each frame contributes its own depth surface, so you get 424
slightly offset layers of everything: blurry, doubled objects.

The fix is TSDF fusion (truncated signed distance function), with Open3D's
`VoxelBlockGrid`. Space is cut into small voxels. Each pixel of each depth map
votes along its ray: voxels just in front of the observed surface get a
positive vote, voxels just behind get a negative one. Average all the votes,
and the surface is where the sign flips, extracted with marching cubes. The
per-frame noise averages out.

{% include room-viewer.html model="/images/posts/bumblebee/tsdf.ply"
   path="/images/posts/bumblebee/tsdf-path.json"
   poster="/images/posts/bumblebee/5-tsdf-fusion.jpg"
   alt="TSDF fusion: one surface instead of 424 layers"
   size="6.1 MB" %}

My first try allocated the voxel grid for the worst case, about 16 GB, and the
OOM killer took the terminal again. Anything heavy on the laptop now runs
under `systemd-run --user --scope -p MemoryMax=4G`.

## Loop closure

Chunks are stitched one after another, so small errors add up. By the time
the drone comes back to the sofa, the map thinks it's somewhere slightly
different, and you get two sofas. The fix is to recognise that the drone has
been here before and use that to pull the trajectory back together.

**Recognising a place.** Every frame goes through
[DINOv2](https://github.com/facebookresearch/dinov2) (ViT-S/14, a
self-supervised vision transformer), which turns it into a vector describing
what's in the picture. Comparing every frame with every other gives this
similarity matrix:

![Similarity matrix: the diagonal is "neighbours look alike", the blobs off the diagonal are loops](/images/posts/bumblebee/similarity-matrix.png)

Time runs left to right and top to bottom. The bright diagonal is consecutive
frames looking alike, which is expected. The blobs off the diagonal are two
moments far apart in time that see the same thing: loops. With a similarity
of at least 0.75 and at least 30 frames (15 s) apart, there were 48
candidates.

**Verifying.** Looking alike isn't enough, since white walls all look alike.
For each candidate: match SIFT keypoints between the two frames, filter them
with the epipolar geometry (fundamental matrix and RANSAC), lift the
remaining ones to 3D using each frame's depth, and fit a similarity transform
between the two 3D versions. If enough points agree, the loop is real, and
the transform is the drift. Only 5 of the 48 passed. That's fine: one wrong
loop does much more damage than a missing one.

**Spreading the correction.** I built a pose graph with one node per chunk,
constraints that keep each chunk where it is relative to its neighbour, and a
constraint for each loop saying the two ends must line up. Solved with robust
least squares (`scipy.optimize.least_squares` with a `soft_l1` loss), the
drift at the loop points went from 20.6 % to 4.5 % of the scene size.

![Same viewpoints before (top) and after (bottom) loop closure](/images/posts/bumblebee/loop-before-after.jpg)

Top is before, bottom is after. The striped armchair is no longer doubled, and
the coffee table and red rug in front of the sofa become visible.

Here is the final result. Click it to load the mesh and move around in it; the
green line is the drone's flight path.

{% include room-viewer.html model="/images/posts/bumblebee/room.ply"
   path="/images/posts/bumblebee/room-path.json"
   poster="/images/posts/bumblebee/6-loop-closure.jpg"
   alt="The living room reconstructed from the Broadream flight, after loop closure"
   size="5.6 MB" %}

It's far from photogrammetry quality, but it is the room, reconstructed from a
toy drone's camera with no calibration, and you can move around in it.

## Doing it live

Offline is a start, but the goal is a drone that explores on its own and flies
toward the gaps in its map. For that, the map has to build itself during the
flight. The pipeline:

- the laptop picks one keyframe per second from the live video, the sharpest
  frame of each window as before;
- it streams them as JPEG through an `ssh` pipe to a worker on the Mac, which
  keeps VGGT loaded in memory;
- each VGGT run takes the last 4 frames already placed in the map plus 4 new
  ones. The 4 old ones act as anchors: their 3D points are known, so the new
  frames are stitched onto the existing map with the same similarity
  transform;
- the cameras and coloured points come back over the same pipe and show up in
  the 3D viewer.

If the Mac can't keep up, it keeps the most recent frames, spread out in time,
and drops the rest, so the lag stays around 11–14 s instead of growing. The
map also only starts once the images have some texture: the first test
reconstructed the blurry floor under the drone before takeoff, and then
couldn't align anything else to it.

Left is the drone's video, right is the map building itself, about 12 seconds
behind.

<video controls muted loop playsinline style="max-width:100%" src="/images/posts/bumblebee/live-map.mp4"></video>

This is a replay of the same 4½-minute flight, fed to the pipeline at real
speed as if the drone were flying. It's clearly rougher than the offline
version: 64 keyframes and about 240 000 points, against 424 cameras and a fused
surface. The Mac does one update every 14 s or so, so most frames are dropped,
and near the end three windows in a row failed to line up with their anchors.
Tracking was lost and the map started over. Being chained only to the last few
frames makes it fragile.

## Next

- **Loop closure while flying.** When a new keyframe looks like an old one
  (DINOv2 again), put that old frame into VGGT's context too, so new frames
  are attached directly to the old map instead of drifting away from it.
- **The autopilot.** Take off, fly toward the parts of the map that are still
  empty, come back, land. The drone control and the map are both there now;
  what's missing is the planner.
- **The gimbal.** The K55's camera tilt is controlled by the physical remote,
  not over WiFi. It's a 2.4 GHz radio link, probably an nRF24-compatible chip,
  and an nRF24L01+ module arrives on Wednesday so I can listen to it.

All of this was done over a weekend, pair-programming with AI, which
helped most with reading the decompiled Java and implementing RFC 2435.
