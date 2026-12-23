# swim-pose

Model files for in-browser human pose estimation.

| File | Source | Licence |
| --- | --- | --- |
| `v1/pose.bin` | RTMPose-x body7 384x288 (`rtmpose-x_simcc-body7_pt-body7_700e-384x288-71d7b7e9_20230629`) from [MMPose](https://github.com/open-mmlab/mmpose) | Apache-2.0 |
| `v1/person.bin` | YOLOX-tiny HumanArt (`yolox_tiny_8xb8-300e_humanart-6f3252f9`) from [MMPose](https://github.com/open-mmlab/mmpose) / [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) | Apache-2.0 |

**Modified files.** The original ONNX weights were quantised to 8 bits per channel and repacked into a custom container. They are expanded back to float32 in the browser and are not byte-identical to the originals.

Copyright of the original models belongs to OpenMMLab and Megvii. See `LICENSE`.
