# WorkNote HarmonyOS 发布说明

「网页版工作笔记」HarmonyOS 7.0（API 26，`com.xulab.worknote.hm`）公开更新清单与安装包分发说明。

- **当前版本**：`v1.1.9`（`versionCode: 1000109`）
- **GitHub Pages 主下载（国内直连优先）**：[WorkNote-HarmonyOS-1.1.9.hap](https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.9.hap)
- **Fastly jsDelivr 备用镜像**：[WorkNote-HarmonyOS-1.1.9.hap](https://fastly.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.9.hap)
- **jsDelivr 镜像下载**：[WorkNote-HarmonyOS-1.1.9.hap](https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.9.hap)
- **GitHub Release 下载**：[WorkNote-HarmonyOS-1.1.9.hap](https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.9/WorkNote-HarmonyOS-1.1.9.hap)
- **SHA-256**：`7bb1be4b496ea946d839f0014c98ee7557118cc6494c65206c6b0258281c9f16`

## 安装提示

- HarmonyOS 应用内点击「检查更新」会读取 `harmony-version.json`，并在发现新版本时提示可复制到电脑的安装步骤。
- **HarmonyOS NEXT / 7.0 不允许浏览器或普通第三方应用在文件管理中直接侧载安装 `.hap`**；企业微信、飞书等「打开方式」不是系统安装器，选择它们无法完成安装。
- 手机内一键更新需通过华为应用市场等受支持的渠道分发；当前公开 HAP 包需要在电脑上覆盖安装。

## 电脑覆盖安装步骤

1. 在电脑下载上方的 [WorkNote-HarmonyOS-1.1.9.hap](https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.9/WorkNote-HarmonyOS-1.1.9.hap)，并核对 SHA-256：`7bb1be4b496ea946d839f0014c98ee7557118cc6494c65206c6b0258281c9f16`。
2. 在手机的开发者选项中开启 USB 调试，连接电脑；在电脑准备 HarmonyOS SDK 自带的 `hdc` 工具。
3. 在电脑终端进入 HAP 所在目录，执行：`hdc install -r WorkNote-HarmonyOS-1.1.9.hap`。
4. **必须覆盖安装，不要先卸载**；卸载可能清空本地笔记。如果提示签名或设备不受支持，请停止并确认新包与原包签名一致且当前设备已授权，不要通过其他「打开方式」绕过系统限制。

## harmony-version.json 结构

```json
{
    "versionCode":  1000109,
    "versionName":  "1.1.9",
    "changelog":  "优化导出Word排版格式（参考华农学位论文模板）、仓库与令牌收纳进高级操作、新增笔记主页下拉安全同步（液态玻璃提示）与标题左右滑动查看",
    "hapUrl":  "https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.9.hap",
    "releaseUrl":  "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.9/WorkNote-HarmonyOS-1.1.9.hap",
    "hapMirrors":  [
                       "https://corner-wait.github.io/WorkNote/hap/WorkNote-HarmonyOS-1.1.9.hap",
                       "https://fastly.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.9.hap",
                       "https://cdn.jsdelivr.net/gh/Corner-wait/WorkNote@main/hap/WorkNote-HarmonyOS-1.1.9.hap",
                       "https://github.com/Corner-wait/WorkNote/releases/download/harmony-v1.1.9/WorkNote-HarmonyOS-1.1.9.hap"
                   ],
    "sha256":  "7bb1be4b496ea946d839f0014c98ee7557118cc6494c65206c6b0258281c9f16"
}
```
