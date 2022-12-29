*Report generated at 2022-12-29T16:17:59Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([3801572111](https://github.com/PINTO0309/onnx2tf/actions/runs/3801572111)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1023-azure-x86_64-with-glibc2.2.5
Python | 3.8.15 (default, Dec  2 2022, 11:48:22)  [GCC 9.4.0]
onnx | 1.12.0
onnx2tf | 1.3.6 ([4f83e58](https://github.com/PINTO0309/onnx2tf/commit/4f83e58ad30c0e6fd065c834bd7f4f8a3e56e703))
tensorflow | 2.10.0

## Summary
Value | Count
---- | -----
Total | 63
:heavy_check_mark: Passed | 63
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
:heavy_check_mark: | 7. convtranspose_3_1_5_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 8. convtranspose_4_5_2_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 9. convtranspose_5_5_6_1 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 10. convtranspose_6_5_5_8 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. convtranspose_7_1_3_4 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 13. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 14. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 15. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 16. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 17. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 18. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 19. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 20. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 21. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 22. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 23. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 24. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 25. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 26. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 27. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 28. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 29. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 30. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 31. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 32. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 33. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 34. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 35. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 36. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 37. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 38. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 39. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 40. rcnn-ilsvrc13-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 41. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 42. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 43. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 44. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 45. retinanet-9 | 6 | 9 | :ok: | :ok:
:heavy_check_mark: | 46. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 47. squeezenet1.0-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 48. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 49. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 50. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 51. vit-b-32_textual | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 52. vit-b-32_visual | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 53. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 54. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 55. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 56. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 57. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 58. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 59. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 60. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 61. yolox_x_crowdhuman_mot17_bytetrack | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 62. zero_dce_640_dele | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 63. zfnet512-12 | 7 | 12 | :ok: | :ok:

