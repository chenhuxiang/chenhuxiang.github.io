# 在线工具集

个人自用的一些静态小页面，托管在 GitHub Pages：**<https://chenhuxiang.github.io/>**

所有页面都是纯前端单文件，打开即用，数据只在浏览器本地处理，不上传、不保存、无统计。

## 页面目录

| 路径 | 页面 | 说明 |
|---|---|---|
| `/` | 目录页 | 所有工具的总入口 |
| `/apk/` | [背单词 APP 下载](https://chenhuxiang.github.io/apk/) | Android 安装包下载页：版本信息、安装三步、升级提醒、功能一览、分享二维码。APK 本体也在同一目录 |
| `/qr/` | [词库二维码生成器](https://chenhuxiang.github.io/qr/) | 把词库文本压缩生成二维码，供手机 APP「背单词」扫码导入 |

## 发布新版本 APK（手动流程）

1. 在私有仓库 `chenhuxiang/LexiGo` 打 tag 发版，等 Actions 出 `LexiGo_vX.Y.apk`。
2. 把 APK 下载到本仓库 `apk/` 目录，**文件名带版本号**（`LexiGo_vX.Y.apk`），不要覆盖旧文件。
3. 改 `apk/index.html`：下载链接、版本 chip、文件大小、字节数、SHA-256、「只托管当前版本」那句里的版本号。
4. 需要留旧版本时，把页面里「只托管当前版本」改为历史的下载列表；不打算留就删掉旧 APK，避免有人装到旧包。
5. `git add -A && git commit && git push`，约 1 分钟生效。

取 SHA-256 与字节数：

```bash
cd apk && sha256sum LexiGo_vX.Y.apk && stat -c%s LexiGo_vX.Y.apk
```


## 新增页面约定

1. 在仓库根目录建一个语义化的子目录，例如 `/xxx/`，里面放 `index.html`。
2. 根目录 `index.html` 的 `.list` 里加一张卡片，指向该子目录。
3. 上表同步补一行。
4. 页面自包含（CSS/JS 内联或放同目录），不依赖外部 CDN，保证离线可用。

## 相关

- 词库二维码生成器的源码原件在私有仓库 `chenhuxiang/LexiGo` 的 `tools/LexiGo-词库二维码生成器.html`，本仓库 `qr/index.html` 是其副本。
- `apk/` 里的安装包来自私有仓库 `chenhuxiang/LexiGo` 的 Release（GitHub Actions 用固定签名打包）。签名不变，所以覆盖安装不会失败；**不要换 keystore**，否则所有已装用户必须卸载重装（数据全丢）。
- `apk/qr-page.svg` 是 `/apk/` 页面的二维码，由 `qr/index.html` 里内置的 qrcode-generator 离线生成，指向 `https://chenhuxiang.github.io/apk/`；换域名或改路径时要重新生成。

