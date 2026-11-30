# WorkNote Android 发布仓库

「网页版工作笔记」Android 客户端公开更新与安装包分发仓库。

- **当前版本**：`v1.7.9`（`versionCode: 10709`）
- **GitHub Release 下载**：[WorkNote-1.7.9.apk](https://github.com/Corner-wait/WorkNote/releases/download/v1.7.9/WorkNote-1.7.9.apk)
- **jsDelivr 镜像下载**：[WorkNote-1.7.9.apk](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/apk/WorkNote-1.7.9.apk)
- **SHA-256**：`591b116f6cce56e2fda466098f9698478042ee8b32611d6dc91e11df090a8139`

## version.json 结构

```json
{
    "versionCode":  10709,
    "versionName":  "1.7.9",
    "changelog":  "优化 GitHub 同步速度：仅本地改动时走 4 请求快速通道；远端变动时按树哈希增量拉取正文与索引；图片按 SHA-1 比对跳过重复下载。",
    "apkUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/v1.7.9/WorkNote-1.7.9.apk",
    "apkMirrors":  [
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/apk/WorkNote-1.7.9.apk"
                   ],
    "sha256":  "591b116f6cce56e2fda466098f9698478042ee8b32611d6dc91e11df090a8139"
}
```
