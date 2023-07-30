*Report generated at 2023-07-30T11:10:49Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([5705849483](https://github.com/PINTO0309/onnx2tf/actions/runs/5705849483)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1041-azure-x86_64-with-glibc2.34
Python | 3.8.17 (default, Jun  7 2023, 12:29:56)  [GCC 11.3.0]
onnx | 1.13.1
onnx2tf | 1.15.4 ([e66bca3](https://github.com/PINTO0309/onnx2tf/commit/e66bca3b10abbbf6742d92d27728580e87a1e343))
tensorflow | 2.13.0

## Summary
Value | Count
---- | -----
Total | 80
:heavy_check_mark: Passed | 1
:warning: Limitation | 0
:x: Failed | 79
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:x: | 1. age_googlenet | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 2. arcfaceresnet100-8 | 8 | 8 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 3. baseline_simplified | 8 | 13 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 4. big_slice_11 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 5. caffenet-12 | 8 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 6. convtranspose_3_1_5_2 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 7. convtranspose_4_5_2_2 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 8. convtranspose_5_5_6_1 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 9. convtranspose_6_5_5_8 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 10. convtranspose_7_1_3_4 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 11. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 12. deeplabv3_mobilenet_v3_large | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 13. densenet-12 | 8 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 14. depth_to_spase_17 | 8 | 17 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 15. detr_demo | 8 | 10 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 16. digits | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 17. efficientdet_lite2_detection_1 | 8 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 18. efficientformer_l1 | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 19. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 20. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 21. emotion-ferplus-8_rename | 8 | 8 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 22. face_detection_yunet_2022mar | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:heavy_check_mark: | 23. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:x: | 24. face_recognition_sface_2021dec | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 25. faster_rcnn-10 | 8 | 10 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 26. fastestdet | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 27. fused_conv_clip | 8 | 16 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 28. fused_conv_hardsigmoid | 8 | 16 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 29. fused_conv_leakyrelu | 8 | 16 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 30. fused_conv_relu | 8 | 16 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 31. fused_conv_sigmoid | 8 | 16 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 32. fused_conv_tanh | 8 | 16 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 33. gender_googlenet | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 34. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 35. htnet_1x17x2_without_norm | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 36. iat_llie_180x320 | 8 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 37. if_p1_11 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 38. if_p2_11 | 6 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 39. if_p3_11 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 40. imageclassifier | 8 | 10 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 41. inception-v2-9 | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 42. inverse11 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 43. litetrack | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 44. mhformer_NxFxKxXY_1x27x17x2 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 45. mnist-12 | 7 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 46. mnist | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 47. mobilenetv2-12 | 8 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 48. mosaic-9 | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 49. mosaic_11 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 50. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 51. nanodet-plus-m_416 | 8 | 10 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 52. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 53. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 54. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 55. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 56. ppmattingv2_stdc1_human_480x640 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 57. qlinear_conv_tensor_test | 8 | 13 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 58. regnet_x_400mf | 8 | 14 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 59. resnet18-v1-7 | 8 | 8 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 60. resnet50-v1-12 | 8 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 61. resnet50-v2-7 | 4 | 7 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 62. sinet_320_op | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 63. squeezenet1.0-12 | 7 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 64. super-resolution-10 | 8 | 10 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 65. swinir-m_64x64_12 | 7 | 12 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 66. text_recognition_CRNN_EN_2021sep | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 67. text_recognition_CRNN_EN_2023feb_fp16 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 68. tinyyolov2-8 | 8 | 8 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 69. version-RFB-640 | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 70. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 71. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 72. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 73. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 74. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 75. yolov8n-seg | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 76. yolov8n | 6 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 77. yolox_nano_192x192 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 78. yolox_nano_416x416 | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 79. yolox_s | 8 | 11 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'
:x: | 80. zero_dce_640_dele | 8 | 9 | :ok: | TypeError: convert() got an unexpected keyword argument 'use_cuda'

