*Report generated at 2023-01-06T00:27:48Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([3851295410](https://github.com/PINTO0309/onnx2tf/actions/runs/3851295410)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1023-azure-x86_64-with-glibc2.2.5
Python | 3.8.15 (default, Dec  2 2022, 11:48:22)  [GCC 9.4.0]
onnx | 1.12.0
onnx2tf | 1.3.17 ([4702560](https://github.com/PINTO0309/onnx2tf/commit/4702560bec1f5e18ae148beb7ce59520e7d87f69))
tensorflow | 2.10.0

## Summary
Value | Count
---- | -----
Total | 76
:heavy_check_mark: Passed | 76
:warning: Limitation | 0
:x: Failed | 0
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:heavy_check_mark: | 1. age_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 2. arcfaceresnet100-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 3. baseline_simplified | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 4. bvlcalexnet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 5. caffenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 6. convtranspose_3_1_5_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 7. convtranspose_4_5_2_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 8. convtranspose_5_5_6_1 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 9. convtranspose_6_5_5_8 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 10. convtranspose_7_1_3_4 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 13. depth_to_spase_17 | 8 | 17 | :ok: | :ok:
:heavy_check_mark: | 14. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 15. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 16. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 17. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 18. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 19. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 20. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 21. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 22. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 23. faster_rcnn-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 24. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 25. fused_conv_clip | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 26. fused_conv_hardsigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 27. fused_conv_leakyrelu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 28. fused_conv_relu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 29. fused_conv_sigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 30. fused_conv_tanh | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 31. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 32. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 33. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 34. if_p1_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 35. if_p2_11 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 36. if_p3_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 37. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 38. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 39. inverse11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 40. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 41. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 42. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 43. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 44. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 45. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 46. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 47. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 48. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 49. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 50. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 51. rcnn-ilsvrc13-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 52. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 53. resnet101-duc-12 | 4 | 12 | :ok: | :ok:
:heavy_check_mark: | 54. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 55. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 56. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 57. retinanet-9 | 6 | 9 | :ok: | :ok:
:heavy_check_mark: | 58. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 59. squeezenet1.0-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 60. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 61. swinir-m_64x64_12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 62. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 63. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 64. vit-b-32_textual | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 65. vit-b-32_visual | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 66. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 67. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 68. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 69. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 70. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 71. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 72. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 73. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 74. yolox_x_crowdhuman_mot17_bytetrack | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 75. zero_dce_640_dele | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 76. zfnet512-12 | 7 | 12 | :ok: | :ok:

