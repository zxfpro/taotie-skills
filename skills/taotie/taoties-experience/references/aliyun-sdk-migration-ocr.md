# 阿里云 OCR SDK 迁移记录

## 问题

旧 SDK `aliyun-python-sdk-ocr` 的 `RecognizeCharacterRequest` 只接受同地域 OSS URL（上海），不支持 base64 / 二进制 / 跨域 URL。

## 尝试过的方案

| 方案 | 结果 |
|------|------|
| 北京 COS URL 直传 | `InvalidImage.URL` — 非上海 OSS |
| base64 数据 URL | `InvalidImage.URL` — 不认 data URL |
| 二进制 `set_content()` | `MissingImageURL` — API 强制要求 ImageURL |
| 裸 base64 到 ImageURL | `InvalidImage.URL` — 不认 base64 串 |

## 最终方案

切换到新 SDK `alibabacloud-ocr20191230`，用 `RecognizeCharacterAdvanceRequest` 的文件流上传。

```bash
uv add alibabacloud-ocr20191230
```

```python
import io
from alibabacloud_ocr20191230 import models
from alibabacloud_ocr20191230.client import Client
from alibabacloud_tea_openapi import models as open_api_models
from alibabacloud_tea_util import models as util_models

config = open_api_models.Config(
    access_key_id="...",
    access_key_secret="...",
    region_id="cn-shanghai",
)
client = Client(config)

# 文件流方式（核心突破）
req = models.RecognizeCharacterAdvanceRequest(
    image_urlobject=io.BytesIO(image_bytes),
    output_probability=True,
    min_height=10,
)
resp = client.recognize_character_advance(req, util_models.RuntimeOptions())

# 结果解析
for r in resp.body.data.results:
    print(r.text, r.probability)
```

## 关键差异

| 维度 | 旧 SDK | 新 SDK |
|------|--------|--------|
| 包名 | `aliyun-python-sdk-ocr` | `alibabacloud-ocr20191230` |
| Client | `AcsClient(ak, sk, region)` | `Client(Config(ak, sk, region))` |
| 图片输入 | 仅 `ImageURL` (OSS URL) | URL 或 `image_urlobject` (文件流) |
| 参数名 | `image_url` | `image_url` / `image_urlobject` |
| 结果路径 | `json["Data"]["Content"]` | `resp.body.data.results[].text` |
| 信赖包 | `aliyun-python-sdk-core` | `alibabacloud-tea-openapi` + `alibabacloud-tea-util` |

## 适用范围

不只 OCR——阿里云其他视觉类 API（imagerecog、visionai 等）的 `*AdvanceRequest` 变体都可能支持文件流上传。遇到 URL-only 限制时优先尝试新 SDK 的 Advance 变体。
