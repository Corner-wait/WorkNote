# WorkNote HarmonyOS 发布说明

「网页版工作笔记」HarmonyOS 7.0（API 26，`com.xulab.worknote.hm`）公开更新清单与安装包分发说明。

- **当前版本**：`v1.1.5`（`versionCode: 1000105`）
- **jsDelivr 镜像下载（应用内默认检查链接）**：[WorkNote-HarmonyOS-1.1.5.hap](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.5.hap)
- **GitHub Release 下载**：[WorkNote-HarmonyOS-1.1.5.hap](https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.5/WorkNote-HarmonyOS-1.1.5.hap)
- **SHA-256**：`6fd6bc9dd3dc6749c3b2e1f87f9ada4bd616c1f2435b30f8f2e63bcb485f7edd`

## 安装提示

- HarmonyOS 应用内点击「检查更新」会读取 `harmony-version.json`，并在发现新版本时提示跳转浏览器下载 `.hap`。
- 纯血鸿蒙 NEXT / 7.0 默认禁止浏览器或普通第三方应用直接侧载安装 `.hap`；下载后可通过电脑端 `hdc install -r WorkNote-HarmonyOS-1.1.5.hap` 或本地侧载工具覆盖安装（不要先卸载，以免清空本地笔记数据）。

## harmony-version.json 结构

```json
{
    "versionCode":  1000105,
    "versionName":  "1.1.5",
    "changelog":  "1. 非正文页面禁用长按选字，仅在笔记正文页支持选字；2. 修复功能菜单排序方式默认展开问题，恢复主项图标，子选项居中无勾并显著提升展示方式切换流畅度；3. 简单列表仅显示标题、修改时间与笔记本；4. 移动端表格保持网页版横向排版与滚动导航条；5. 选中文字长按 100ms 拖动移位，光标与选字拖动统一升级为 1 行×3 字小药丸放大镜。",
    "hapUrl":  "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.5.hap",
    "releaseUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.5/WorkNote-HarmonyOS-1.1.5.hap",
    "hapMirrors":  [
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.5.hap",
                       "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.5/WorkNote-HarmonyOS-1.1.5.hap"
                   ],
    "sha256":  "6fd6bc9dd3dc6749c3b2e1f87f9ada4bd616c1f2435b30f8f2e63bcb485f7edd"
}
```
