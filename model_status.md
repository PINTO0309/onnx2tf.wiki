# Model Convert Status

## tf_converter

*Report generated at 2026-03-05T05:38:57Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([22703439904](https://github.com/PINTO0309/onnx2tf/actions/runs/22703439904)).*

## Environment
Package | Version
---- | -----
Platform | Linux-6.14.0-1017-azure-x86_64-with-glibc2.39
Python | 3.12.13 (main, Mar  4 2026, 02:26:36) [GCC 13.3.0]
onnx | 1.20.1
onnx2tf | 2.2.0 ([bf8ed51](https://github.com/PINTO0309/onnx2tf/commit/bf8ed519dfb1b9d5b33ce361305c639ff1fdb172))
tensorflow | 2.19.0
tflite_backend | tf_converter

## Summary
Value | Count
---- | -----
Total | 89
:heavy_check_mark: Passed | 88
:warning: Limitation | 0
:x: Failed | 1
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:heavy_check_mark: | 1. CNN_AUTOENCODER | 9 | 12 | :ok: | :ok:
:heavy_check_mark: | 2. age_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 3. arcfaceresnet100-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 4. baseline_simplified | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 5. big_slice_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 6. caffenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 7. convnext-det | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 8. convtranspose_3_1_5_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 9. convtranspose_4_5_2_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 10. convtranspose_5_5_6_1 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. convtranspose_6_5_5_8 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. convtranspose_7_1_3_4 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 13. crnn_lite_lstm | 9 | 9 | :ok: | :ok:
:heavy_check_mark: | 14. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 15. deeplabv3_mobilenet_v3_large | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 16. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 17. depth_to_spase_17 | 8 | 17 | :ok: | :ok:
:heavy_check_mark: | 18. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 19. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 20. efficientdet_lite2_detection_1 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 21. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 22. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 23. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 24. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 25. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 26. face_landmarks_detector_facemeshv2_1x3x256x256 | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 27. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 28. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 29. faster_rcnn-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 30. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 31. fused_conv_clip | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 32. fused_conv_hardsigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 33. fused_conv_leakyrelu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 34. fused_conv_relu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 35. fused_conv_sigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 36. fused_conv_tanh | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 37. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 38. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 39. htnet_1x17x2_without_norm | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 40. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 41. if_p1_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 42. if_p2_11 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 43. if_p3_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 44. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 45. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 46. inverse11 | 8 | 11 | :ok: | :ok:
:x: | 47. keras_rnn | 9 | 7 | :ok: | ValueError: An `initial_state` was passed that is not compatible with `cell.state_size`. Received `state_spec`=ListWrapper([]); however `cell.state_size` is [128]
:heavy_check_mark: | 48. litetrack | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 49. mhformer_NxFxKxXY_1x27x17x2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 50. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 51. mnist | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 52. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 53. mobilenetv2_1dot0_duke_1x3x256x128 | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 54. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 55. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 56. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 57. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 58. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 59. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 60. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 61. paddlepaddle_26_ocr | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 62. padsConv | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 63. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 64. ppmattingv2_stdc1_human_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 65. prelu_pattern | 9 | 9 | :ok: | :ok:
:heavy_check_mark: | 66. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 67. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 68. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 69. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 70. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 71. scatternd_pattern | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 72. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 73. squeezenet1.0-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 74. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 75. superpoint | 9 | 16 | :ok: | :ok:
:heavy_check_mark: | 76. swinir-m_64x64_12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 77. text_recognition_CRNN_EN_2021sep | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 78. text_recognition_CRNN_EN_2023feb_fp16 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 79. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 80. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 81. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 82. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 83. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 84. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 85. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 86. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 87. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 88. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 89. zero_dce_640_dele | 8 | 9 | :ok: | :ok:



## flatbuffer_direct

*Report generated at 2026-03-05T05:40:31Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([22703439904](https://github.com/PINTO0309/onnx2tf/actions/runs/22703439904)).*

## Environment
Package | Version
---- | -----
Platform | Linux-6.14.0-1017-azure-x86_64-with-glibc2.39
Python | 3.12.13 (main, Mar  4 2026, 02:26:36) [GCC 13.3.0]
onnx | 1.20.1
onnx2tf | 2.2.0 ([bf8ed51](https://github.com/PINTO0309/onnx2tf/commit/bf8ed519dfb1b9d5b33ce361305c639ff1fdb172))
tensorflow | 2.19.0
tflite_backend | flatbuffer_direct

## Summary
Value | Count
---- | -----
Total | 89
:heavy_check_mark: Passed | 87
:warning: Limitation | 0
:x: Failed | 2
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:heavy_check_mark: | 1. CNN_AUTOENCODER | 9 | 12 | :ok: | :ok:
:heavy_check_mark: | 2. age_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 3. arcfaceresnet100-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 4. baseline_simplified | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 5. big_slice_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 6. caffenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 7. convnext-det | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 8. convtranspose_3_1_5_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 9. convtranspose_4_5_2_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 10. convtranspose_5_5_6_1 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. convtranspose_6_5_5_8 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. convtranspose_7_1_3_4 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 13. crnn_lite_lstm | 9 | 9 | :ok: | :ok:
:heavy_check_mark: | 14. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 15. deeplabv3_mobilenet_v3_large | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 16. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 17. depth_to_spase_17 | 8 | 17 | :ok: | :ok:
:heavy_check_mark: | 18. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 19. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 20. efficientdet_lite2_detection_1 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 21. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 22. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 23. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 24. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 25. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 26. face_landmarks_detector_facemeshv2_1x3x256x256 | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 27. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 28. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 29. faster_rcnn-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 30. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 31. fused_conv_clip | 8 | 16 | ValidationError: No Op registered for FusedConv with domain_version of 16 | :ok:
:heavy_check_mark: | 32. fused_conv_hardsigmoid | 8 | 16 | ValidationError: No Op registered for FusedConv with domain_version of 16 | :ok:
:heavy_check_mark: | 33. fused_conv_leakyrelu | 8 | 16 | ValidationError: No Op registered for FusedConv with domain_version of 16 | :ok:
:heavy_check_mark: | 34. fused_conv_relu | 8 | 16 | ValidationError: No Op registered for FusedConv with domain_version of 16 | :ok:
:heavy_check_mark: | 35. fused_conv_sigmoid | 8 | 16 | ValidationError: No Op registered for FusedConv with domain_version of 16 | :ok:
:heavy_check_mark: | 36. fused_conv_tanh | 8 | 16 | ValidationError: No Op registered for FusedConv with domain_version of 16 | :ok:
:heavy_check_mark: | 37. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 38. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 39. htnet_1x17x2_without_norm | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 40. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 41. if_p1_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 42. if_p2_11 | 6 | 11 | ValidationError: Field 'shape' of 'type' is required but missing. | :ok:
:heavy_check_mark: | 43. if_p3_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 44. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 45. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 46. inverse11 | 8 | 11 | ValidationError: No Op registered for Inverse with domain_version of 11 | :ok:
:heavy_check_mark: | 47. keras_rnn | 9 | 7 | :ok: | :ok:
:heavy_check_mark: | 48. litetrack | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 49. mhformer_NxFxKxXY_1x27x17x2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 50. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 51. mnist | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 52. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 53. mobilenetv2_1dot0_duke_1x3x256x128 | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 54. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 55. mosaic_11 | 8 | 11 | :ok: | :ok:
:x: | 56. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | NotImplementedError: Binary op input dtypes must be compatible in flatbuffer_direct. op=StatefulPartitionedCall/LogicalAnd_1 op_type=LOGICAL_AND input_dtypes=['BOOL', 'FLOAT32'] output_dtype=BOOL
:heavy_check_mark: | 57. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 58. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 59. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 60. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 61. paddlepaddle_26_ocr | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 62. padsConv | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 63. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 64. ppmattingv2_stdc1_human_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 65. prelu_pattern | 9 | 9 | :ok: | :ok:
:heavy_check_mark: | 66. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 67. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 68. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 69. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 70. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 71. scatternd_pattern | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 72. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 73. squeezenet1.0-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 74. super-resolution-10 | 8 | 10 | :ok: | :ok:
:x: | 75. superpoint | 9 | 16 | :ok: | NotImplementedError: Binary op input dtypes must be compatible in flatbuffer_direct. op=/And op_type=LOGICAL_AND input_dtypes=['FLOAT32', 'BOOL'] output_dtype=BOOL
:heavy_check_mark: | 76. swinir-m_64x64_12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 77. text_recognition_CRNN_EN_2021sep | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 78. text_recognition_CRNN_EN_2023feb_fp16 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 79. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 80. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 81. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 82. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 83. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 84. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 85. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 86. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 87. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 88. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 89. zero_dce_640_dele | 8 | 9 | :ok: | :ok:


