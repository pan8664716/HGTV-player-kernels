# HGTV 播放内核仓库

这里只存放 HGTV 动态播放内核二进制（`.hgtvk`）与目录 JSON，**不包含应用源码**。

## 目录

- `player-kernels.json`：应用拉取的内核目录。
- `ijk-0.0.17.hgtvk`：IJKPlayer，Android 4.4+。
- `media3-1.4.1.hgtvk`：AndroidX Media3，Android 5.0+。
- `mpv-0.4.2.hgtvk`：libmpv，Android 8.0+。
- `SHA256SUMS`：内核包校验和。

## 应用内地址

```text
https://gh-proxy.org/https://github.com/pan8664716/HGTV-player-kernels/releases/latest/download/player-kernels.json
```

每次内核更新由 `tools/player-kernels/publish.sh` 打一个 Release（tag `kernels-<时间>`），
目录 JSON 与 `.hgtvk` 一起作为资产上传；应用只认最新 Release，不再读 `main` 分支。

应用设置「播放内核」会列出可下载项；下载后先校验 SHA-256 与大小，再安装到应用私有目录。

## 说明

- 这些是播放引擎二进制封装，不是 HGTV APK，也不是 Release 附件。
- 内核只通过 HGTV 的 `player-api` SPI 与宿主交互。
- 原生库仅包含 `armeabi-v7a` / `arm64-v8a`。
