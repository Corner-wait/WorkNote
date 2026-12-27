# WorkNote HarmonyOS 发布说明

「网页版工作笔记」HarmonyOS 7.0（API 26，`com.xulab.worknote.hm`）公开更新清单与安装包分发说明。

- **当前版本**：`v1.1.7`（`versionCode: 1000107`）
- **GitHub Pages 主下载（国内直连优先）**：[WorkNote-HarmonyOS-1.1.7.hap](https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.7.hap)
- **Fastly jsDelivr 备用镜像**：[WorkNote-HarmonyOS-1.1.7.hap](https://fastly.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.7.hap)
- **jsDelivr 镜像下载**：[WorkNote-HarmonyOS-1.1.7.hap](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.7.hap)
- **GitHub Release 下载**：[WorkNote-HarmonyOS-1.1.7.hap](https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.7/WorkNote-HarmonyOS-1.1.7.hap)
- **SHA-256**：`2cbef7303451bb633bcb134a563753d6d58572636e9d0a5214bbe2f56ad93350`

## 安装提示

- HarmonyOS 应用内点击「检查更新」会读取 `harmony-version.json`，并在发现新版本时提示跳转浏览器下载 `.hap`。
- 纯血鸿蒙 NEXT / 7.0 默认禁止浏览器或普通第三方应用直接侧载安装 `.hap`；下载后可通过电脑端 `hdc install -r WorkNote-HarmonyOS-1.1.7.hap` 或本地侧载工具覆盖安装（不要先卸载，以免清空本地笔记数据）。

## harmony-version.json 结构

```json
{
    "versionCode":  1000107,
    "versionName":  "1.1.7",
    "changelog":  "修复表格边框长按调宽误选文字、退出笔记光标残留以及优化笔记打开与侧滑返回无缝衔接。",
    "hapUrl":  "https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.7.hap",
    "releaseUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.7/WorkNote-HarmonyOS-1.1.7.hap",
    "hapMirrors":  [
                       "https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.7.hap",
                       "https://fastly.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.7.hap",
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.7.hap",
                       "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.7/WorkNote-HarmonyOS-1.1.7.hap"
                   ],
    "sha256":  "2cbef7303451bb633bcb134a563753d6d58572636e9d0a5214bbe2f56ad93350"
}
```
