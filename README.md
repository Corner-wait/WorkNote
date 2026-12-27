# WorkNote Android 发布仓库

「网页版工作笔记」Android 客户端公开更新与安装包分发仓库。

- **当前版本**：`v1.9.5`（`versionCode: 10905`）
- **GitHub Release 下载**：[WorkNote-1.9.5.apk](https://github.com/Corner-wait/WorkNote/releases/download/v1.9.5/WorkNote-1.9.5.apk)
- **jsDelivr 镜像下载**：[WorkNote-1.9.5.apk](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/apk/WorkNote-1.9.5.apk)
- **SHA-256**：`7a021a15899c4a18ddcd2046b4ee35aeca279e52b616267ad76b02cc067afc3c`

## version.json 结构

```json
{
    "versionCode":  10905,
    "versionName":  "1.9.5",
    "changelog":  "1. 非正文页面禁用长按选字，仅在笔记正文页支持选字；2. 修复功能菜单排序方式默认展开问题，恢复主项图标，子选项居中无勾并显著提升展示方式切换流畅度；3. 简单列表仅显示标题、修改时间与笔记本；4. 移动端表格保持网页版横向排版与滚动导航条；5. 选中文字长按 100ms 拖动移位，光标与选字拖动统一升级为 1 行×3 字小药丸放大镜。",
    "apkUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/v1.9.5/WorkNote-1.9.5.apk",
    "apkMirrors":  [
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/apk/WorkNote-1.9.5.apk"
                   ],
    "sha256":  "7a021a15899c4a18ddcd2046b4ee35aeca279e52b616267ad76b02cc067afc3c"
}
```
