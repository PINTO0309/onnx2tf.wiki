*Report generated at 2024-05-07T07:36:15Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([8980990555](https://github.com/PINTO0309/onnx2tf/actions/runs/8980990555)).*

## Environment
Package | Version
---- | -----
Platform | Linux-6.5.0-1018-azure-x86_64-with-glibc2.35
Python | 3.10.14 (main, Mar 20 2024, 15:15:25) [GCC 11.4.0]
onnx | 1.15.0
onnx2tf | 1.20.10 ([69c3d72](https://github.com/PINTO0309/onnx2tf/commit/69c3d72a340b40db398f9bae3fe8694fef37297b))
tensorflow | 2.16.1

## Summary
Value | Count
---- | -----
Total | 88
:heavy_check_mark: Passed | 88
:warning: Limitation | 0
:x: Failed | 0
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
:heavy_check_mark: | 7. convtranspose_3_1_5_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 8. convtranspose_4_5_2_2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 9. convtranspose_5_5_6_1 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 10. convtranspose_6_5_5_8 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 11. convtranspose_7_1_3_4 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 12. crnn_lite_lstm | 9 | 9 | :ok: | :ok:
:heavy_check_mark: | 13. damoyolo_tinynasL20_T_192x192_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 14. deeplabv3_mobilenet_v3_large | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 15. densenet-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 16. depth_to_spase_17 | 8 | 17 | :ok: | :ok:
:heavy_check_mark: | 17. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 18. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 19. efficientdet_lite2_detection_1 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 20. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 21. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 22. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 23. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 24. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 25. face_landmarks_detector_facemeshv2_1x3x256x256 | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 26. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 27. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 28. faster_rcnn-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 29. fastestdet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 30. fused_conv_clip | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 31. fused_conv_hardsigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 32. fused_conv_leakyrelu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 33. fused_conv_relu | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 34. fused_conv_sigmoid | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 35. fused_conv_tanh | 8 | 16 | :ok: | :ok:
:heavy_check_mark: | 36. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 37. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 38. htnet_1x17x2_without_norm | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 39. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 40. if_p1_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 41. if_p2_11 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 42. if_p3_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 43. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 44. inception-v2-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 45. inverse11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 46. keras_rnn | 9 | 7 | :ok: | :ok:
:heavy_check_mark: | 47. litetrack | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 48. mhformer_NxFxKxXY_1x27x17x2 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 49. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 50. mnist | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 51. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 52. mobilenetv2_1dot0_duke_1x3x256x128 | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 53. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 54. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 55. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 56. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 57. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 58. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 59. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 60. paddlepaddle_26_ocr | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 61. padsConv | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 62. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 63. ppmattingv2_stdc1_human_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 64. prelu_pattern | 9 | 9 | :ok: | :ok:
:heavy_check_mark: | 65. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 66. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 67. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 68. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 69. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 70. scatternd_pattern | 9 | 11 | :ok: | :ok:
:heavy_check_mark: | 71. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 72. squeezenet1.0-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 73. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 74. superpoint | 9 | 16 | :ok: | :ok:
:heavy_check_mark: | 75. swinir-m_64x64_12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 76. text_recognition_CRNN_EN_2021sep | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 77. text_recognition_CRNN_EN_2023feb_fp16 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 78. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 79. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 80. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 81. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 82. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 83. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 84. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 85. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 86. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 87. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 88. zero_dce_640_dele | 8 | 9 | :ok: | :ok:

