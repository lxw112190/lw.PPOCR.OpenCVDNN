# PP-OCRv6 ONNX 模型

项目随附 PaddlePaddle 发布的 PP-OCRv6 FP32 ONNX 检测和识别模型。每档包含
`det.onnx`、`rec.onnx`、`cls.onnx`、UTF-8 字典 `ppocr_keys.txt` 和 `model.json`，
可在 OpenCV 5.1.0 中离线运行。

| 档位 | 项目模型清单 | 官方检测模型 | 官方识别模型 | CTC 类别数 |
| --- | --- | --- | --- | ---: |
| Tiny（默认） | [model.json](ppocrv6-tiny/model.json) | [Tiny DET](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_det_onnx) | [Tiny REC](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_rec_onnx) | 6906 |
| Small | [model.json](ppocrv6-small/model.json) | [Small DET](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_det_onnx) | [Small REC](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx) | 18710 |
| Medium | [model.json](ppocrv6-medium/model.json) | [Medium DET](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_det_onnx) | [Medium REC](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_rec_onnx) | 18710 |

三档共用 [PP-LCNet_x0_25_textline_ori ONNX](https://huggingface.co/PaddlePaddle/PP-LCNet_x0_25_textline_ori_onnx)
作为文本行方向分类模型。官方模型文件名为 `inference.onnx`，项目按用途命名。
Small 和 Medium 使用相同字典，Tiny 使用自己的字典。字典条目来自对应识别模型
发布时的字符表，运行时补入 CTC blank 和空格。

仓库保存固定快照。Small 和 Medium 从同一工作区的 lw.PPOCR.Vulkan ONNX 模型库
复制，文件 SHA-256 记录在各档的 `model.json`，目录指纹记录在
[`dependencies.lock.json`](../dependencies.lock.json)。上游模型和字典的使用遵循
[Apache-2.0](../licenses/PaddleOCR-models-APACHE-2.0.txt)。

HTTP 服务通过 `http-service.json` 的 `model_manifest` 选择模型，修改后重启。
例如启用 Small 时将该字段设为 `models/ppocrv6-small/model.json`。
C ABI 调用方通过 `lw_ppocr_config.model_manifest_utf8` 传入相应清单。
