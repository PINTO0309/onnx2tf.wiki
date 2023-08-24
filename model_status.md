*Report generated at 2023-08-24T02:08:43Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([5958061725](https://github.com/PINTO0309/onnx2tf/actions/runs/5958061725)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1041-azure-x86_64-with-glibc2.34
Python | 3.8.17 (default, Jun  7 2023, 12:29:56)  [GCC 11.3.0]
onnx | 1.13.1
onnx2tf | 1.15.17 ([ca7b9d2](https://github.com/PINTO0309/onnx2tf/commit/ca7b9d2e860edeaab2192e84eddb3a55a4b4e7cb))
tensorflow | 2.13.0

## Summary
Value | Count
---- | -----
Total | 83
:heavy_check_mark: Passed | 83
:warning: Limitation | 0
:x: Failed | 0
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:heavy_check_mark: | 1. CNN_AUTOENCODER | 9 | 12 | ValidationError: Your model ir_version is higher than the checker's. | :ok:
:heavy_check_mark: | 2. age_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 3. arcfaceresnet100-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 4. baseline_simplified | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 5. big_slice_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 6. caffenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 7. convtranspose_3_1_5_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 8. convtranspose_4_5_2_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 9. convtranspose_5_5_6_1 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 10. convtranspose_6_5_5_8 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. convtranspose_7_1_3_4 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 13. deeplabv3_mobilenet_v3_large | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 14. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 15. depth_to_spase_17 | 8 | 17 | :ok: | :ok:
:heavy_check_mark: | 16. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 17. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 18. efficientdet_lite2_detection_1 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 19. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 20. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 21. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 22. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 23. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 24. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 25. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 26. faster_rcnn-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 27. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 28. fused_conv_clip | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 29. fused_conv_hardsigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 30. fused_conv_leakyrelu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 31. fused_conv_relu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 32. fused_conv_sigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 33. fused_conv_tanh | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 34. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 35. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 36. htnet_1x17x2_without_norm | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 37. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 38. if_p1_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 39. if_p2_11 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 40. if_p3_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 41. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 42. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 43. inverse11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 44. litetrack | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 45. mhformer_NxFxKxXY_1x27x17x2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 46. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 47. mnist | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 48. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 49. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 50. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 51. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 52. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 53. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 54. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 55. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 56. padsConv | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 57. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 58. ppmattingv2_stdc1_human_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 59. prelu_pattern | 9 | 9 | ValidationError: Your model ir_version is higher than the checker's. | :ok:
:heavy_check_mark: | 60. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 61. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 62. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 63. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 64. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 65. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 66. squeezenet1.0-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 67. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 68. swinir-m_64x64_12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 69. text_recognition_CRNN_EN_2021sep | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 70. text_recognition_CRNN_EN_2023feb_fp16 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 71. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 72. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 73. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 74. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 75. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 76. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 77. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 78. yolov8n-seg | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 79. yolov8n | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 80. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 81. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 82. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 83. zero_dce_640_dele | 8 | 9 | :ok: | :ok:

