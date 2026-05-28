# Nuitka 智能打包

**把 Python 脚本拖进去，让它自己找环境、补依赖、配 Nuitka、追隐藏导入，最后交付一个能发给别人用的 `.exe`。**

Nuitka 智能打包是一个 Windows 图形化打包助手。它不是简单地把 Nuitka 命令包一层界面，而是把打包过程中最容易卡住的环节串成自动流程：先找 Python，没有就尝试用本地安装包部署；再扫描源码和项目配置，识别该装哪些包、该启用哪些 Nuitka 插件；遇到弱网时优先用离线 wheel 和本地工具包；最后生成 Nuitka `--standalone --onefile` 构建命令，并用可视化日志告诉你每一步发生了什么。

它解决的是一个很具体的痛点：**不用先学一堆 Nuitka 参数，也不用反复猜缺哪个依赖。你负责选择脚本，它尽量自动处理环境、依赖、镜像、插件、图标、压缩和隐藏导入，把打包过程从“碰运气试错”变成“按日志推进”。**

![运行界面](运行界面.png)

## 智能在哪里

- 智能找环境：优先使用可用的系统 Python；找不到时，从 `plugins` 目录里的 Python 安装包尝试自动部署。
- 智能备工具：自动准备本地 Nuitka、MinGW、CCache、UPX，能复用离线资源就不强依赖临时下载。
- 智能识依赖：用 AST 分析 `import`，可选递归扫描项目文件，同时读取 `requirements.txt` 和 `pyproject.toml`。
- 智能转包名：把常见导入名映射成真实 pip 包名，例如 `PIL -> Pillow`、`cv2 -> opencv-python`、`win32api -> pywin32`。
- 智能补隐藏项：深度探测模式会短暂试运行目标脚本，收集运行期加载的第三方模块，用来补齐静态扫描漏掉的依赖。
- 智能选安装源：优先查找 `plugins/offline_pkgs` 本地 wheel；缺失时测速并尝试镜像源安装。
- 智能配命令：根据 GUI 框架、UPX、LTO、Anti-Bloat、隐藏控制台、图标、附加文件等选项生成 Nuitka 命令。
- 智能报问题：编译失败后会识别常见错误，给出更接近人话的处理提示，而不是只留下长日志。

## 适合谁

- 需要把 `.py` 或 `.pyw` 脚本交付成 Windows 可执行文件的用户。
- 项目依赖较多，希望自动扫描 `import`、`requirements.txt` 或 `pyproject.toml` 的用户。
- 需要离线或弱网打包环境，希望复用本地 Python、Nuitka、MinGW、UPX 和 wheel 缓存的用户。
- 需要可视化日志、进度提示、错误诊断和常用优化开关的用户。

## 核心能力

- 一键式图形界面：脚本、图标、附加资源、导入模块、排除模块和打包开关都集中在一个窗口里。
- Nuitka 自动构建：默认生成 `--standalone --onefile`，并根据项目情况追加必要参数。
- 离线优先：内置 Python、Nuitka、MinGW、UPX、wheel 包等资源时，优先走本地路径。
- 依赖闭环：静态扫描、配置解析、手动映射、深度探测和错误补救一起处理依赖问题。
- 体积优化：支持 UPX、Anti-Bloat、LTO、字节码优化和 PyQt5 Widgets 瘦身检查。
- 可视化反馈：提供打包日志、进度条、编译时间估算、取消打包和常见错误诊断。

## 下载方式

推荐从 GitHub Release 下载完整压缩包。Release 包内包含：

- `Nuitka智能打包.pyw`
- `plugins/` 离线资源目录
- `LOGO.png`
- `运行界面.png`
- `README.md`
- `requirements.txt`

主分支保留源码、说明和展示图；较大的离线二进制资源通过 Release 分发，避免仓库文件列表过重。

## 从源码运行

环境要求：

- Windows 10/11
- Python 3.10 或更新版本

安装依赖：

```powershell
python -m pip install -r requirements.txt
```

运行：

```powershell
python "Nuitka智能打包.pyw"
```

如果要使用离线打包能力，请把 Release 包里的 `plugins` 目录放在 `Nuitka智能打包.pyw` 同级目录。

## 基本使用

1. 选择或拖入要打包的 Python 脚本。
2. 按需选择图标和外部资源文件。
3. 根据项目情况勾选 UPX、隐控制台、LTO、Anti-Bloat、递归扫描、保留环境等选项。
4. 如有特殊依赖，在“导入模块”里填写模块名或 `模块=安装包名` 映射。
5. 点击“执行”，等待日志显示依赖安装、深度探测和 Nuitka 编译进度。
6. 打包成功后，到日志提示的位置获取生成的 `.exe`。

## 离线资源版本

当前本地包内资源版本：

- Python 3.10.11
- Nuitka 2.8.10
- MinGW GCC 13.2.0
- UPX 5.0.2

## 注意事项

- 生成 `.exe` 可能需要较长时间，LTO、UPX 和大型依赖会明显增加编译耗时。
- UPX 压缩可能降低体积，但也可能增加杀毒软件误报概率。
- Qt 瘦身仅适用于纯 PyQt5 Widgets 程序；如果项目使用 QtNetwork、QtSvg、QtMultimedia、QML 等能力，请不要启用。
- 深度探测会短暂运行目标脚本，请不要在探测窗口出现时操作目标程序。
- 本仓库暂未声明开源许可证，使用和分发前请先确认授权范围。

## 开源赞助

如果这个工具帮你节省了打包、排错和配置环境的时间，可以扫码赞助支持后续维护。

<img src="https://fish1001.github.io/1/%E6%94%AF%E4%BB%98%E6%96%B9%E5%BC%8F.jpg" alt="赞助二维码" width="800" height="518">
