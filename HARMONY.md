# WorkNote HarmonyOS 发布说明

「网页版工作笔记」HarmonyOS 7.0（API 26，`com.xulab.worknote.hm`）公开更新清单与安装包分发说明。

- **当前版本**：`v1.1.6`（`versionCode: 1000106`）
- **GitHub Pages 主下载（国内直连优先）**：[WorkNote-HarmonyOS-1.1.6.hap](https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.6.hap)
- **Fastly jsDelivr 备用镜像**：[WorkNote-HarmonyOS-1.1.6.hap](https://fastly.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.6.hap)
- **jsDelivr 镜像下载**：[WorkNote-HarmonyOS-1.1.6.hap](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.6.hap)
- **GitHub Release 下载**：[WorkNote-HarmonyOS-1.1.6.hap](https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.6/WorkNote-HarmonyOS-1.1.6.hap)
- **SHA-256**：`848049e7b7d3f0572127c0e1c1f1bc67435cd9f73bf1ee55c1d7e6bc687a9096`

## 安装提示

- HarmonyOS 应用内点击「检查更新」会读取 `harmony-version.json`，并在发现新版本时提示跳转浏览器下载 `.hap`。
- 纯血鸿蒙 NEXT / 7.0 默认禁止浏览器或普通第三方应用直接侧载安装 `.hap`；下载后可通过电脑端 `hdc install -r WorkNote-HarmonyOS-1.1.6.hap` 或本地侧载工具覆盖安装（不要先卸载，以免清空本地笔记数据）。

## harmony-version.json 结构

```json
{
    "versionCode":  1000106,
    "versionName":  "1.1.6",
    "changelog":  "1. 修复鸿蒙客户端检查更新在网络失败时误报「已是最新版本」的问题；2. 升级为 5 源并发更新检查（优先 GitHub Pages 国内直连源 + Fastly/CF/jsDelivr/GitHub 镜像），避免 12 小时 CDN 缓存滞后；3. 更新弹窗新增备用镜像下载链接。",
    "hapUrl":  "https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.6.hap",
    "releaseUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.6/WorkNote-HarmonyOS-1.1.6.hap",
    "hapMirrors":  [
                       "https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.6.hap",
                       "https://fastly.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.6.hap",
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.6.hap",
                       "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.6/WorkNote-HarmonyOS-1.1.6.hap"
                   ],
    "sha256":  "848049e7b7d3f0572127c0e1c1f1bc67435cd9f73bf1ee55c1d7e6bc687a9096"
}
```
