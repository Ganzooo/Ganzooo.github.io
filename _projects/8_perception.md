---
layout: page
title: Autonomous-Driving Perception on Automotive SoCs
description: Segmentation, detection and traffic lights, measured under the conditions the vehicle actually drives in.
img: assets/img/projects/seg_conditions.png
importance: 1
category: Perception
related_publications: true
---

## Why it is needed

Perception research is benchmarked on a workstation GPU against a clean daytime dataset. Perception that ships runs on an automotive SoC that was chosen years before the model existed, in rain, at night, with the sun low on the horizon. Everything below was built for the second case, and checked against each condition separately instead of through one averaged score.

## What I did

**Semantic segmentation.** A UNet architecture with HardNet blocks and a self-attention module, with an end-to-end TensorRT framework ported to ROS. It reaches **77.1% mean IoU on Cityscapes at 102 FPS** on an RTX 2080Ti, and was exported for the target SoC at 1024x512 and 640x384.

Beyond the public benchmark, I validated it on KETI's own 14-class driving dataset under three capture conditions, kept separate.

{% include figure.liquid loading="eager" path="assets/img/projects/seg_conditions.svg" class="img-fluid rounded" %}

**2D detection.** A YOLOv7 detector for emergency-vehicle and traffic-police perception, structurally pruned and adapted to run on an automotive NPU. A second-stage classifier names the emergency-vehicle type.

**Traffic lights.** ResNet and ResNet+LSTM classification with a detector and a SORT tracker, so the decision uses time as well as one frame. A light hidden behind a truck for a moment should not read as "off".

## Result

| Task                       | Result                                                          | Hardware             |
| -------------------------- | --------------------------------------------------------------- | -------------------- |
| Semantic segmentation      | 77.1% mean IoU (Cityscapes) at 102 FPS                          | RTX 2080Ti           |
| Segmentation, KETI dataset | 77% day / 69% night / 77% rain mean IoU                         | -                    |
| 2D detection               | 2x parameter reduction at 0.02 mAP cost                         | Automotive NPU       |
| Emergency-vehicle type     | 97.8% (479 of 490 images, 4 types)                              | -                    |
| Traffic-light recognition  | 99.1% validation accuracy, 7 light states (public AIHub data)   | -                    |
| Error-pixel recovery       | Real-time restoration                                           | TI TDA4VM            |

### What the condition split shows

Averaged over all classes, night costs about 8 points of mIoU and rain costs nothing. That summary is misleading, and the per-class numbers show why:

| Class         | Day      | Night    | Rain     |
| ------------- | -------- | -------- | -------- |
| Road          | 0.98     | 0.98     | 0.99     |
| Car           | 0.94     | 0.91     | 0.96     |
| Traffic light | 0.64     | 0.49     | 0.70     |
| Pole          | 0.62     | 0.49     | 0.62     |
| **Human**     | **0.71** | **0.43** | **0.45** |

Road and Car barely move. They are large and high-contrast, so the model has plenty of signal for them in any condition. The classes that fall are the thin and small ones, and the worst is **Human**. It loses almost 40% of its IoU at night, and does nearly as badly in rain.

This is an uncomfortable result. The single mIoU number goes up fastest if you improve road and sky, which are already solved and cover the most pixels. Meanwhile the class whose failure actually matters gets worse underneath it. That is why I split the validation set by condition. A mixed set would have hidden this.

The same reasoning drives the sensor-integrity work that grew out of this: [camera soil detection]({{ '/projects/12_soil/' | relative_url }}) and [error-pixel recovery]({{ '/projects/11_pixelerror/' | relative_url }}) both exist because a perception stack that trusts a degraded sensor does not fail loudly. It keeps giving confident output from bad input.

---

<strong>Related</strong> — [Traffic-police gesture recognition]({{ '/projects/7_police/' | relative_url }}) · [Driver-state monitoring]({{ '/projects/1_dcas/' | relative_url }})
