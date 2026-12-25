# 日落球场 · Sundown

一块日落时分的屋顶球场。随意运球、急停、投篮，试试从两侧切入上篮。没有比分压力，可以一直练。

[打开球场](https://hingus7.github.io/sundown-court/) · [下载离线版](https://github.com/Hingus7/sundown-court/raw/refs/heads/main/Sundown-offline.zip) · [下载静态网页包](https://github.com/Hingus7/sundown-court/raw/refs/heads/main/Sundown-site.zip)

## 下载即玩

下载离线版 ZIP，解压后用 Chrome 或 Edge 打开 `Sundown.html` 就能玩。画面、音效与物理引擎已内置，无需安装 Node.js 或联网。

浏览器需要支持 WebGL 2。请在浏览器中打开文件，聊天软件和文件管理器的预览窗口可能无法运行游戏。第一次点击或按键后开启声音。

## 先投一球

按住空格，等光标进入绿区就松手。想轻松投篮，按 M 切换到自动模式，轻点空格即可。

| 操作 | 动作 |
| --- | --- |
| WASD 或方向键 | 移动，默认自动加速 |
| Shift | 切换当前跑动速度，松开恢复 |
| 持续向篮筐加速，约 4 米处按空格 | 顺势收球上篮 |
| 靠近篮筐按住 A 或 D 投篮 | 欧洲步上篮 |
| 后退时投篮 | 后撤步 |
| Q / E / C / R | 体前变向 / 胯下 / 背后 / 假投 |
| V / F | 切换视角 / 全屏 |

右上角可以改键、切换自动加速或静音。手机推荐打开部署后的网页，左半屏拖动，右半屏按住投篮。

## 本地服务与静态部署

解压 `Sundown-site.zip` 即可得到完整的静态网页。将其中全部文件放到静态站点，保留 `assets/` 目录结构，确保服务器为 `.wasm` 返回 `application/wasm`。

如果已安装 Python 3，可以在解压后的项目根目录运行以下命令，然后访问 [本地球场](http://127.0.0.1:8080/)。

```sh
python -m http.server 8080 --bind 127.0.0.1
```

GitHub Pages 可以使用 `main` 分支的根目录作为站点来源。

## 第三方组件

游戏使用 [Three.js](https://github.com/mrdoob/three.js/) 和 [Rapier](https://github.com/dimforge/rapier.js)。静态网页包将 Rapier 的 WebAssembly 二进制单独加载，离线版使用内嵌二进制。

