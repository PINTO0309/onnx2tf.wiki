*Report generated at 2023-01-29T16:45:53Z via [GitHub Actions](https://github.com/PINTO0309/onnx2tf/actions) ([4037505636](https://github.com/PINTO0309/onnx2tf/actions/runs/4037505636)).*

## Environment
Package | Version
---- | -----
Platform | Linux-5.15.0-1031-azure-x86_64-with-glibc2.2.5
Python | 3.8.16 (default, Jan 11 2023, 00:29:55)  [GCC 9.4.0]
onnx | 1.12.0
onnx2tf | 1.5.35 ([b98eb34](https://github.com/PINTO0309/onnx2tf/commit/b98eb34169af4653ddfb7f88b5c72808608c3c99))
tensorflow | 2.10.0

## Summary
Value | Count
---- | -----
Total | 80
:heavy_check_mark: Passed | 70
:warning: Limitation | 0
:x: Failed | 10
:heavy_minus_sign: Skipped | 0

## Details

### 1. models

Status | Model | IR | Opset | ONNX Checker | onnx2tf Converted
------ | ----- | -- | ----- | ------------ | -----------------
:heavy_check_mark: | 1. age_googlenet | 8 | 11 | :ok: | :ok:
:x: | 2. alike_t_opset11_192x320 | 8 | 11 | :ok: | RuntimeException: [ONNXRuntimeError] : 6 : RUNTIME_EXCEPTION : Non-zero status code returned while running Reshape node. Name:'/dkd/Reshape_16' Status Message: /onnxruntime_src/onnxruntime/core/providers/cpu/tensor/reshape_helper.h:26 onnxruntime::ReshapeHelper::ReshapeHelper(const onnxruntime::TensorShape&, onnxruntime::TensorShapeVector&, bool) i < input_shape.NumDimensions() was false. The dimension with value zero exceeds the dimension size of the input tensor.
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
:heavy_check_mark: | 14. depth_to_spase_17 | 8 | 17 | :ok: | :ok:
:heavy_check_mark: | 15. detr_demo | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 16. digits | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 17. efficientformer_l1 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 18. efficientnet-lite4-11_nchw | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 19. effnet_opset11_dynamic_axis | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 20. emotion-ferplus-8_rename | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 21. face_detection_yunet_2022mar | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 22. face_recognition_sface_2021dec-act_int8-wt_int8-quantized | 8 | 11 | ValidationError: No Op registered for QLinearMul with domain_version of 11 | :ok:
:heavy_check_mark: | 23. face_recognition_sface_2021dec | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 24. faster_rcnn-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 25. fastestdet | 8 | 11 | :ok: | :ok:
:x: | 26. fused_conv_clip | 8 | 16 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("FusedConv_0", FusedConv, "", -1) : ("input": tensor(float),"fc1w": tensor(float),"fc1b": tensor(float),) -> ("fc1_output": tensor(float),) , Error No Op registered for FusedConv with domain_version of 16
:x: | 27. fused_conv_hardsigmoid | 8 | 16 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("FusedConv_0", FusedConv, "", -1) : ("input": tensor(float),"fc1w": tensor(float),"fc1b": tensor(float),) -> ("fc1_output": tensor(float),) , Error No Op registered for FusedConv with domain_version of 16
:x: | 28. fused_conv_leakyrelu | 8 | 16 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("FusedConv_0", FusedConv, "", -1) : ("input": tensor(float),"fc1w": tensor(float),"fc1b": tensor(float),) -> ("fc1_output": tensor(float),) , Error No Op registered for FusedConv with domain_version of 16
:x: | 29. fused_conv_relu | 8 | 16 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("FusedConv_0", FusedConv, "", -1) : ("input": tensor(float),"fc1w": tensor(float),"fc1b": tensor(float),) -> ("fc1_output": tensor(float),) , Error No Op registered for FusedConv with domain_version of 16
:x: | 30. fused_conv_sigmoid | 8 | 16 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("FusedConv_0", FusedConv, "", -1) : ("input": tensor(float),"fc1w": tensor(float),"fc1b": tensor(float),) -> ("fc1_output": tensor(float),) , Error No Op registered for FusedConv with domain_version of 16
:x: | 31. fused_conv_tanh | 8 | 16 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("FusedConv_0", FusedConv, "", -1) : ("input": tensor(float),"fc1w": tensor(float),"fc1b": tensor(float),) -> ("fc1_output": tensor(float),) , Error No Op registered for FusedConv with domain_version of 16
:heavy_check_mark: | 32. gender_googlenet | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 33. handpose_estimation_mediapipe_2022may | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 34. iat_llie_180x320 | 8 | 12 | :ok: | :ok:
:x: | 35. if_p1_11 | 8 | 11 | :ok: | Please fix either the inputs or the model.
:x: | 36. if_p2_11 | 6 | 11 | :ok: | OnnxGraphSurgeonException: Graph input and output tensors must include dtype information. Please set the dtype attribute for: Variable (/SequenceConstruct_output_0): (shape=None, dtype=None)
:heavy_check_mark: | 37. if_p3_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 38. imageclassifier | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 39. inception-v2-9 | 8 | 9 | :ok: | :ok:
:x: | 40. inverse11 | 8 | 11 | :ok: | InvalidGraph: [ONNXRuntimeError] : 10 : INVALID_GRAPH : This is an invalid model. In Node, ("Inverse_0", Inverse, "", -1) : ("resize11_output": tensor(float),) -> ("inverse11_output": tensor(float),) , Error No Op registered for Inverse with domain_version of 11
:heavy_check_mark: | 41. mnist-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 42. mobilenetv2-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 43. mosaic-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 44. mosaic_11 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 45. movenet_multipose_lightning_192x256_p6 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 46. nanodet-plus-m_416 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 47. object_tracking_dasiamrpn_kernel_cls1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 48. object_tracking_dasiamrpn_kernel_r1_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 49. object_tracking_dasiamrpn_model_2021nov | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 50. pidnet_S_cityscapes_192x320 | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 51. ppmattingv2_stdc1_human_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 52. qlinear_conv_tensor_test | 8 | 13 | :ok: | :ok:
:heavy_check_mark: | 53. rcnn-ilsvrc13-9 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 54. regnet_x_400mf | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 55. resnet101-duc-12 | 4 | 12 | :ok: | :ok:
:heavy_check_mark: | 56. resnet18-v1-7 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 57. resnet50-v1-12 | 8 | 12 | :ok: | :ok:
:heavy_check_mark: | 58. resnet50-v2-7 | 4 | 7 | :ok: | :ok:
:heavy_check_mark: | 59. retinanet-9 | 6 | 9 | :ok: | :ok:
:heavy_check_mark: | 60. sinet_320_op | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 61. squeezenet1.0-12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 62. super-resolution-10 | 8 | 10 | :ok: | :ok:
:heavy_check_mark: | 63. swinir-m_64x64_12 | 7 | 12 | :ok: | :ok:
:heavy_check_mark: | 64. tinyyolov2-8 | 8 | 8 | :ok: | :ok:
:heavy_check_mark: | 65. version-RFB-640 | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 66. vit-b-32_textual | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 67. vit-b-32_visual | 8 | 14 | :ok: | :ok:
:heavy_check_mark: | 68. yolact_edge_mobilenetv2_550x550 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 69. yolact_regnetx_600mf_d2s_31classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 70. yolact_regnetx_800mf_20classes_512x512 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 71. yolo_free_nano_crowdhuman_192x320_post | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 72. yolov7_tiny_head_0.768_post_480x640 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 73. yolov8n-seg | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 74. yolov8n | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 75. yolox_nano_192x192 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 76. yolox_nano_416x416 | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 77. yolox_s | 8 | 11 | :ok: | :ok:
:heavy_check_mark: | 78. yolox_x_crowdhuman_mot17_bytetrack | 6 | 11 | :ok: | :ok:
:heavy_check_mark: | 79. zero_dce_640_dele | 8 | 9 | :ok: | :ok:
:heavy_check_mark: | 80. zfnet512-12 | 7 | 12 | :ok: | :ok:

