# 幕间 · Frame Studio

## 下载与解压

在 GitHub 仓库页面选择「Code → Download ZIP」，将 ZIP 解压到本机。进入解压后能看到 `d16`、`backend/` 和 `README.md` 的那一层，再按下方步骤准备 Python 依赖并启动。若取得本次交付的源文件 ZIP，直接解压该包即可。若解压或网页上传过程未保留启动器执行位，可运行 `sh ./d16 check` 和 `sh ./d16 serve-preview`。

对应源码提交 `fd17c1a35bbb94cffb5cc175c91cb003c037dd61`。

组内人工验收版来自 D16.14.8 提交 `cda8ab1`。首页的案例为全新合成的《纸风向》。首次启动还会创建《退潮之前》等独立合成项目，用于体验白模排练和导演分场调度。

## 本机离线启动

| 依赖 | 用途 |
| --- | --- |
| macOS、POSIX shell、Python 3.12 | 本轮验收环境 |
| `backend/requirements.txt` | Python 运行依赖 |
| 支持 Canvas 和指针事件的浏览器 | 网页工作台和三维编辑 |
| Node.js、FFmpeg、ffprobe | 按需输出及核验本机 MP4 |
| `requirements-dev.txt` | 按需运行开发测试 |

本轮实际使用 Python 3.12.16、Node.js 26.9.0 和 FFmpeg 9.1。Node.js 与 FFmpeg 可在只做网页验收时省略。以下命令在源码根目录运行。已有匹配的虚拟环境时可复用，首次准备 Python 依赖时运行前两行。

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements.txt
./d16 check
./d16 serve-preview
```

打开终端输出的 `127.0.0.1` 地址。启动器从 8783 起选空闲端口，合成数据库位于此目录的 `.d16/db/demo.sqlite3`。首页入口为「看看《纸风向》案例」。验证白模时，在终端打印的本机地址后使用 `/holdout` 路径，例如 `http://127.0.0.1:8783/holdout`。端口以实际输出为准。该入口会打开本次启动生成的《退潮之前》。在「白模预演 → 虚拟片场」选择第二场，调整人物、道具、机位或开拍时点，保存后打开「导演设计 → 分场调度」核对。完成后在启动终端按 Control+C 停止。

`serve-preview` 使用离线合成数据，保留编辑与保存，并关闭独立智能体执行入口。此模式无需配置模型密钥，也不会生成本机执行器凭据。源仓库原有的开发启动方式见 [使用说明](使用说明.md)。许可文件随对应组件保留，整套项目的分发权限须由组内确认。
