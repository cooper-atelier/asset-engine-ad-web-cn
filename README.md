# asset-engine-ad-web-cn

《asset-engine — 给 agent 的素材加速层》100 秒视觉广告的 **CN 网页版**。

- 在线地址：https://cooper-atelier.github.io/asset-engine-ad-web-cn/
- 视频与网页源码：https://github.com/cooper-atelier/asset-engine-ad-source-cn
- 引擎项目：https://github.com/cooper-atelier/asset-engine

## 形态

- 桌面端：实时影片（`ad.html`，Three.js / Canvas / CSS），`index.html` 外层播放器用 `postMessage` 驱动 `seek(t)`，并以 100 秒配乐为母钟。
- 手机 / 无 WebGL2 / 省流量：自动切换站内 720p MP4 fallback（`?mode=video` 强制视频版，`?mode=live` 强制实时版）。
- 控制：播放/暂停、进度拖动、静音、全屏、播完重播；`Space/K` 播放暂停，`M` 静音，`F` 全屏，`←/→` ±5s。

## 文件

本仓库是视频源码仓库 `asset-engine-ad-source-cn` 中 `tools/build_site.py` 生成的 `site/` 静态产物（50 个文件，约 18.6 MB，含 720p fallback、子集字体与压缩图片）。`.nojekyll` 用于 GitHub Pages。

不要直接手改本仓库的构建文件；改源码后重新生成并同步：

```sh
# 在 video source 仓库内
.venv/bin/python tools/build_site.py
DEPLOY="$(mktemp -d)/asset-engine-ad-web-cn"
git clone https://github.com/cooper-atelier/asset-engine-ad-web-cn.git "$DEPLOY"
rsync -a --delete --exclude=.git --exclude=README.md site/ "$DEPLOY"/
git -C "$DEPLOY" add -A
git -C "$DEPLOY" commit -m "Update asset-engine web ad (live + 720p fallback)"
git -C "$DEPLOY" push
```

## 署名与许可

见本仓库 `CREDITS.md`、`assets/library/CREDITS.md`、`assets/fonts/OFL.txt`。
