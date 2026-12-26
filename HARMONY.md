# WorkNote HarmonyOS 发布说明

「网页版工作笔记」HarmonyOS 7.0（API 26，`com.xulab.worknote.hm`）公开更新清单与安装包分发说明。

- **当前版本**：`v1.1.4`（`versionCode: 1000104`）
- **jsDelivr 镜像下载（应用内默认检查链接）**：[WorkNote-HarmonyOS-1.1.4.hap](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.4.hap)
- **GitHub Release 下载**：[WorkNote-HarmonyOS-1.1.4.hap](https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.4/WorkNote-HarmonyOS-1.1.4.hap)
- **SHA-256**：`260098790533cbbf9580c41878f59ea8c2d08e78cb1a5244b0eab4bd2e407022`

## 安装提示

- HarmonyOS 应用内点击「检查更新」会读取 `harmony-version.json`，并在发现新版本时提示跳转浏览器下载 `.hap`。
- 纯血鸿蒙 NEXT / 7.0 默认禁止浏览器或普通第三方应用直接侧载安装 `.hap`；下载后可通过电脑端 `hdc install -r WorkNote-HarmonyOS-1.1.4.hap` 或本地侧载工具覆盖安装（不要先卸载，以免清空本地笔记数据）。

## harmony-version.json 结构

```json
{
    "versionCode":  1000104,
    "versionName":  "1.1.4",
    "changelog":  "首页去色并移除顶部大标题；紧凑化功能菜单与分享页并放大字体图标；取消笔记侧滑仅保留长按菜单；修复待办跨端同步并加快自动上传",
    "hapUrl":  "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.4.hap",
    "releaseUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.4/WorkNote-HarmonyOS-1.1.4.hap",
    "hapMirrors":  [
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.4.hap",
                       "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.4/WorkNote-HarmonyOS-1.1.4.hap"
                   ],
    "sha256":  "260098790533cbbf9580c41878f59ea8c2d08e78cb1a5244b0eab4bd2e407022"
}
```
