# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13385 字节，SHA-256 `8240616147b72213c8804d111004e6e1a88b2ad6d7fdcd5f96bd6a2100f82eaf`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 17848 个字符的 base64 串；`base64.b64decode(...)` 后应为 13385 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `1cda088180e7423fa0224358b2098f42573cb844c8e48bfb9dc4403cae1ade20` | 6000 | `fcf98454616affbbadc8b31e20a2d573a53ea57cb5b558099010d269e5bf251e` |
| `part02.txt` | 8000 | `044e13120edbbb12aa385bcf3c7dfe743bd9483644e771388fe9f56d2417046b` | 6000 | `a8ed131d1da3fb07c7e9ec47c7dfbb4b816895c59b803435dfad75c2c9555083` |
| `part03.txt` | 1848 | `7aa62891249ba212b8cb7f25886e267696287468367e0a55334e01fe86e58737` | 1385 | `878f712a4a0b0cd599e12ea99388d51a1f14de052b2a6f0498aba6baae56afa7` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "1cda088180e7423fa0224358b2098f42573cb844c8e48bfb9dc4403cae1ade20", "decoded_bytes": 6000, "decoded_sha256": "fcf98454616affbbadc8b31e20a2d573a53ea57cb5b558099010d269e5bf251e"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "044e13120edbbb12aa385bcf3c7dfe743bd9483644e771388fe9f56d2417046b", "decoded_bytes": 6000, "decoded_sha256": "a8ed131d1da3fb07c7e9ec47c7dfbb4b816895c59b803435dfad75c2c9555083"}, {"part": "part03.txt", "chars": 1848, "text_sha256": "7aa62891249ba212b8cb7f25886e267696287468367e0a55334e01fe86e58737", "decoded_bytes": 1385, "decoded_sha256": "878f712a4a0b0cd599e12ea99388d51a1f14de052b2a6f0498aba6baae56afa7"}]
```

