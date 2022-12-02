*Report generated at 2022-12-02T15:40:18Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([3602789019](https://github.com/PINTO0309/onnx2tf/actions/runs/3602789019)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1023-azure-x86_64-with-glibc2.2.5
Python | 3.8.14 (default, Sep  7 2022, 14:28:32)  [GCC 9.4.0]
onnx | 1.12.0
onnx2tf | 1.2.0 ([e0b5172](https://github.com/PINTO0309/onnx2tf/commit/e0b5172f78ed7e00f338b7119fce40a6f4206dc7))
tensorflow | 2.10.0

## Summary
Value | Count
---- | -----
Total | 49
:heavy_check_mark: Passed | 49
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
:heavy_check_mark: | 8. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 9. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 10. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 11. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 13. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 14. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 15. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 16. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 17. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 18. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 19. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 20. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 21. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 22. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 23. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 24. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 25. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 26. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 27. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 28. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 29. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 30. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 31. rcnn-ilsvrc13-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 32. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 33. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 34. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 35. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 36. retinanet-9 | 6 | 9 | :ok: | :ok:
:heavy_check_mark: | 37. squeezenet1.0-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 38. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 39. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 40. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 41. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 42. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 43. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 44. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 45. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 46. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 47. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 48. zero_dce_640_dele | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 49. zfnet512-12 | 7 | 12 | :ok: | :ok:

