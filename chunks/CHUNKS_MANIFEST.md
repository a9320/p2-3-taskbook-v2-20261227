# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，17229 字节，SHA-256 `428d1ad047620d87803e045fef2f2c9010f57645c285265f7d5f0e92aceb7e12`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 22972 个字符的 base64 串；`base64.b64decode(...)` 后应为 17229 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `087294ec3290d899dc5fe18eea029adfc401914b19f7d6fb311727a2f8c850f5` | 6000 | `931cb529bcca8a8c3fe491a20250a384e164af64c96c00d8f050fc2c78eb65ca` |
| `part02.txt` | 8000 | `090c7f10e3fa72f63185a18e29c13bc9b18e4107f7e5cd9bd463b3ad1ad2adc7` | 6000 | `edcc404ba7b0e710210683d956dbd1c4b58d87776f0f29dfd4f06ec7a12bf0f4` |
| `part03.txt` | 6972 | `b11cbadd4ba691f5716b7bfbb62acb830946f96c07ce7a24254d67e29169ef38` | 5229 | `b48109b7295cfeb5fc1fc08326e83e22ee34adb8ed88528887f43954f32ee1c0` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "087294ec3290d899dc5fe18eea029adfc401914b19f7d6fb311727a2f8c850f5", "decoded_bytes": 6000, "decoded_sha256": "931cb529bcca8a8c3fe491a20250a384e164af64c96c00d8f050fc2c78eb65ca"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "090c7f10e3fa72f63185a18e29c13bc9b18e4107f7e5cd9bd463b3ad1ad2adc7", "decoded_bytes": 6000, "decoded_sha256": "edcc404ba7b0e710210683d956dbd1c4b58d87776f0f29dfd4f06ec7a12bf0f4"}, {"part": "part03.txt", "chars": 6972, "text_sha256": "b11cbadd4ba691f5716b7bfbb62acb830946f96c07ce7a24254d67e29169ef38", "decoded_bytes": 5229, "decoded_sha256": "b48109b7295cfeb5fc1fc08326e83e22ee34adb8ed88528887f43954f32ee1c0"}]
```

