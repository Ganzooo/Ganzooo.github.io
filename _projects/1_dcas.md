---
layout: page
title: Driver-State Monitoring for UN-R171 DCAS
description: Building the device a regulation names, and the gaze model inside it.
img: assets/img/projects/dcas_gaze_zone.png
importance: 1
category: In-cabin sensing
related_publications: false
---

## Why it is needed

UN-R171 is the rule for Driver Control Assistance Systems. It lets a car keep steering and controlling speed, but only if the driver has not stopped paying attention to the road. Section 5.5.4 names the device that has to check this: a driver state monitoring system.

So this is a compliance part, not a demo. It has to give an answer to "was the driver paying attention at time T" that someone else can audit, and it has to give it on hardware inside the car.

## What I did

This is KETI's in-cabin track in a national SDV programme with nine institutions (TRL 4 to 7). I did the whole thing:

- **Specification.** I turned the UN-R171 Section 5.5.4 requirement into a spec we could test against: what to measure, at what threshold, over what time window.
- **Dataset.** I chose the sensor setup (infrared fisheye cameras) and the capture scenarios, decided how to split train and eval, and collected the data by recording ROS bags. I wrote the labeling guide and led two annotators. Real in-cabin data is expensive to collect, so I added synthetic images from image-generation models to the real training data.
- **Calibration.** I calibrated the infrared fisheye cameras with a checkerboard: intrinsics, including the fisheye distortion, and extrinsics, each camera's position and angle in the vehicle.
- **Method.** I proposed the signals: gaze zone, eye closure (EAR), PERCLOS, and head pose.

{% include figure.liquid loading="eager" path="assets/img/projects/dcas_gaze_zone.png" class="img-fluid rounded" %}

<div class="caption">Gaze zone is derived by binning head-pose yaw. The boundaries are per-vehicle and live in the calibration file, not in the code, so a different cabin geometry is a config change rather than a code change.</div>
- **System.** I built the running pipeline, from the camera driver and ROS integration through to the output signals. The camera driver is in C++ and the models run from Python (ONNX Runtime, MediaPipe). It runs live on a Jetson AGX Orin at 9-10 results per second with a face in view. I replayed the recorded ROS bags to debug it.

Those four signals feed a six-rule Euro NCAP state machine. It puts the driver in one of four states: `NORMAL`, `DISTRACTED`, `DROWSY`, `UNRESPONSIVE`.

{% include figure.liquid loading="eager" path="assets/img/projects/dcas_two_track.png" class="img-fluid rounded" %}

<div class="caption">The two tracks that run on the in-cabin camera. Track 1 produces the Euro NCAP driver state; track 2 recognises what the driver is doing. Both start from the same frame.</div>

{% include figure.liquid loading="eager" path="assets/img/projects/dcas_state_machine.png" class="img-fluid rounded" %}

<div class="caption">The rules, with their thresholds. Escalation in red, recovery dashed. Eye-closed for 3s or PERCLOS above 80% over a 60s window gives DROWSY; 6s gives UNRESPONSIVE. Off-road gaze for 3s, or 10s summed over 30s, gives DISTRACTED. States are ordered, so the most serious condition wins.</div>

### One decision I want to explain

Every NCAP threshold lives in a config file. None of them are constants in the code. If you can only read a compliance rule by opening a Python file, nobody outside the team can audit it. Keeping the rule layer separate from the signal layer means the thresholds can be checked against the standard directly, and updated when the standard changes, without touching the recognition code.

I also wrote the conformance mapping across UN-R171, GSR II, Euro NCAP and UN-R157. Doing that is how you find out that requirements which look the same are not. GSR II states its drowsiness criterion in KSS. This system measures PERCLOS. You cannot derive one from the other, and writing that down was more useful than quietly picking one.

## The gaze model: QueryGaze

Gaze zone is the signal the state machine leans on hardest, and it needs a model that can run on the vehicle. Accurate gaze-target models are built for servers: they are large, and they usually run one forward pass per person in the scene. Neither works on an automotive NPU.

QueryGaze runs in a single pass. It reuses the DETR detection queries as gaze prompts for each person, on a frozen DINOv3 backbone. The queries already find each person, so I reuse them to condition that person's gaze prediction. One pass covers everyone in the frame.

The backbone stays frozen. That keeps the number of trained parameters small and makes the model behave more predictably under quantization. The full single-pass pipeline runs in FP16 entirely on Qualcomm NPUs: 14.2 ms on Snapdragon 8 Elite and 32.7 ms on the SA8295P automotive platform, profiled on the physical devices. A smaller 10.2M-parameter variant with a CNN backbone (0.935 AUC) quantizes to INT8 (W8A8) on the Snapdragon 8 Elite NPU with no measurable accuracy loss.

{% include figure.liquid loading="eager" path="assets/img/projects/querygaze_arch.svg" class="img-fluid rounded" %}

<div class="caption">The detection queries that already locate each person are reused to condition that person's gaze prediction, so one forward pass covers everyone in the frame. The DINOv3 backbone stays frozen, which keeps the trained parameter count small.</div>

{% include figure.liquid loading="eager" path="assets/img/projects/querygaze_qualitative.jpg" class="img-fluid rounded z-depth-1" %}

<div class="caption">QueryGaze on GazeFollow and ChildPlay. The green box is the head the model detected itself, the ray is the predicted gaze direction, and the bright region is the predicted gaze target.</div>

**Results.** 0.926 GazeFollow AUC with the 14.8M-parameter model and 0.956 with the ViT-B (95M) model, both above the 0.924 human benchmark.

Checked with multi-seed, placebo-controlled ablations plus zero-shot evaluation on four gaze benchmarks. The placebo control is the important part. If you add a component and accuracy goes up, you have learned nothing until you also add a component that should do nothing and confirm it does nothing. Without that you are measuring seed variance and calling it a result.

## Result

A running system that outputs a driver state for every frame, with the full signal trace behind it. Eye-closure time, off-road gaze time and PERCLOS are each shown against their thresholds, so you can trace any state change back to the rule that caused it.

Porting to Jetson AGX Orin and validation in a real vehicle come in later phases of the programme.

<span class="code-note">Programme code is not public.</span>

---

<strong>Related</strong> — [Multi-camera in-cabin inference]({{ '/projects/2_fms/' | relative_url }}) · [Seat-state and left-object detection]({{ '/projects/9_seatstate/' | relative_url }})
