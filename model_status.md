*Report generated at 2022-11-27T16:00:33Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([3558811287](https://github.com/PINTO0309/onnx2tf/actions/runs/3558811287)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1023-azure-x86_64-with-glibc2.2.5
Python | 3.8.14 (default, Sep  7 2022, 14:28:32)  [GCC 9.4.0]
onnx | 1.12.0
onnx2tf | 1.1.38 ([89b73f2](https://github.com/PINTO0309/onnx2tf/commit/89b73f2cbe555462c952ad8a81fe745a0aa83cd4))
tensorflow | 2.10.0

## Summary
Value | Count
---- | -----
Total | 46
:heavy_check_mark: Passed | 46
:warning: Limitation | 0
:x: Failed | 0
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:heavy_check_mark: | 1. ResNet101-DUC-12 | 4 | 12 | :ok: | :ok:
:heavy_check_mark: | 2. age_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 3. arcfaceresnet100-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 4. baseline_simplified | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 5. bvlcalexnet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 6. caffenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 7. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 8. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 9. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 10. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 13. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 14. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 15. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 16. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 17. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 18. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 19. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 20. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 21. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 22. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 23. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 24. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 25. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 26. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 27. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 28. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 29. rcnn-ilsvrc13-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 30. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 31. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 32. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 33. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 34. retinanet-9 | 6 | 9 | :ok: | :ok:
:heavy_check_mark: | 35. squeezenet1.0-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 36. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 37. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 38. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 39. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 40. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 41. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 42. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 43. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 44. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 45. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 46. zfnet512-12 | 7 | 12 | :ok: | :ok:

