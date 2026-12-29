---
layout: page
title: Traffic-Police Gesture Recognition
description: A real-time video system, not just a model.
img: assets/img/projects/police_deployment.png
importance: 1
category: Safe self-driving
related_publications: true
---

## Why it is needed

Traffic-police hand signals override the normal traffic rules. A vehicle or roadside system that cannot read them will confidently follow the wrong instruction: a red light an officer is waving traffic through, or a green one they are holding. The failure is not a missed detection. It is correct behaviour applied to the wrong ground truth.

## What I did

**The model** is a Linear Transformer that fuses visual appearance with keypoint data. Appearance alone confuses similar arm positions. Keypoints alone lose the uniform and the context that separate an officer from a pedestrian waving.

**The system** is the video pipeline, which I designed: officer detection (YOLOv10), tracking (BoT-SORT) and gesture recognition on the cropped frames. A partner company ran the final version on a GPU at a traffic control tower.

{% include figure.liquid loading="eager" path="assets/img/projects/police_actionnet_v2.svg" class="img-fluid rounded" %}

<div class="caption">The model. A sequence of frames around the tracked officer feeds two branches, appearance and pose keypoints, and a Linear Transformer reads both across the sequence to produce the gesture. An earlier version used ResNet18 with an LSTM.</div>

{% include figure.liquid loading="eager" path="assets/img/projects/police_deployment.svg" class="img-fluid rounded" %}

<div class="caption">The path for each video: find the officer, follow them, cut out the frames, and recognise the gesture.</div>

{% include figure.liquid loading="eager" path="assets/img/projects/police_results.jpg" class="img-fluid rounded z-depth-1" %}

<div class="caption">Output on Korean roads. Left: an officer detected and classified as Traffic_Police, with the gesture read from the frame sequence. Right: the same camera detecting an ambulance alongside cars, traffic signs and traffic lights. The officer's face is blurred here for publication only.</div>

## Result

- **99% accuracy at 33 FPS** on the edge device
- Extended from 7 to 14 hand and wand signals: **98.1%** (625 of 637 clips) in the 2024 project test

Real-time speed came from efficient frame buffering and cutting CPU work. I did not add an accelerator. On a deployment where the hardware is already installed and the budget is already spent, that is the whole problem. "It would be fast enough on better hardware" is not an answer.

Code: [Ganzooo/yolov10_track_ros_gesture](https://github.com/Ganzooo/yolov10_track_ros_gesture), detection, tracking, classification and gesture recognition.

---

<strong>Related</strong> — [Error-pixel detection and recovery]({{ '/projects/11_pixelerror/' | relative_url }}) · [Camera soil detection]({{ '/projects/12_soil/' | relative_url }}) · [Autonomous-driving perception]({{ '/projects/8_perception/' | relative_url }})
