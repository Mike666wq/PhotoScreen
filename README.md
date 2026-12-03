# PhotoScreen

轻量、离线的双平台截图工具。支持 macOS 15.2+ Apple Silicon 与 Windows 11 x64。截图只在内存中编辑并复制到系统剪贴板，软件不保存截图历史或文件。

[最新正式版](https://github.com/Mike666wq/PhotoScreen/releases/latest) · [安装与校验](#安装和卸载) · [构建与测试](#构建和测试)

## 使用

启动后从菜单栏或系统托盘进入截图或设置。默认快捷键：Windows `Ctrl+Alt+A`；Mac `Control+Command+A`。在设置中可更换快捷键，并选择是否登录时启动。

拖动框选，或点击识别出的窗口；支持跨屏选区。紧凑工具栏会跟随操作所在的实际显示器，在窄屏自动换行。切换工具自动展开适用参数，重复点击当前工具可收起；颜色板提供预设、最近颜色和可展开的色相、饱和度、明度滑块。

画完保持当前工具，连续绘制；新对象保持选中，可直接拖动滑块调整样式。每种工具独立记住颜色、粗细和文字参数，仅选中旧对象不会覆盖默认值。实心渐粗箭头保持原有形状；拖动距离决定长度，粗细滑块范围 1–20，文字字号 10–72，字重 100–900。一次拖动只产生一步撤销。

按 V 切回选择工具并保留对象选择，拖动对象主体移动，拖动控制点缩放；箭头拖动两端，文字拖动左右手柄调整排版宽度。Shift 绘制矩形/椭圆时约束为正方形/圆形，绘制或调整箭头时约束到 45° 方向。画布方向键移动对象或选区 1 逻辑单位，Shift 为 10；Retina 的 1 逻辑单位对应多个设备像素。选区移动只改变裁剪范围，不带动标注。

工具快捷键：V 选择、R 矩形、O 椭圆、A 箭头、P 画笔、T 文字、M 马赛克。文字输入和滑块方向键各自优先，不会切换工具。马赛克按绘制顺序处理原图与此前标注，之后添加的标注保持清晰；预览和复制共用同一合成图层。

双击已有文字进入草稿编辑。Enter 换行，Windows Ctrl+Enter、Mac Command+Enter 结束编辑；文字编辑中的撤销/重做只影响草稿，提交后整次修改可作为一步画布撤销。Esc 优先结束输入法候选、取消未完成拖动或收起颜色板；输入时按 Esc 保留文字并结束编辑、收起参数，再按 Esc 取消截图。全文保留在当前会话内，超出选区时会提示最终裁切。

完成按钮、画布 Enter 或 Ctrl/Command+C 复制图片。复制失败保留编辑界面，可点击内嵌的“重试复制”。右键重新框选，保留已完成标注与撤销历史；尚无选区时右键取消截图。取消、屏幕布局变化或会话结束后释放原图与标注。
复制后的图片由系统剪贴板保留，直到被其他内容替换。系统同步、剪贴板管理器和接收粘贴的应用可能保留各自的副本。右键重新框选时，已画的标注和撤销历史会保留。

Mac 首次截图需要在系统设置中允许屏幕录制；授权后如仍无法截图，退出并重新打开 PhotoScreen。

## 安装和卸载

从同一个 [GitHub Release](https://github.com/Mike666wq/PhotoScreen/releases/latest) 下载对应平台的安装器和 `SHA256SUMS.txt`。

| 平台 | 安装器 | SHA-256 校验命令（在下载目录运行） |
| --- | --- | --- |
| macOS 15.2+ Apple Silicon | `PhotoScreen-<版本>-macos-arm64.dmg` | `shasum -a 256 PhotoScreen-*-macos-arm64.dmg` |
| Windows 11 x64 | `PhotoScreen-<版本>-windows-x64-setup.exe` | `Get-FileHash -Algorithm SHA256 -Path .\PhotoScreen-*-windows-x64-setup.exe`（PowerShell） |

将命令输出与 `SHA256SUMS.txt` 中同名安装器的哈希比较，一致后再安装。

- **macOS**：打开 DMG，将 PhotoScreen 拖入“应用程序”。应用使用 ad-hoc 签名，首次运行可能需要在“隐私与安全性”中允许打开。更新前先从菜单栏退出，删除应用前先在设置中关闭开机启动。
- **Windows**：运行未签名的 EXE 安装器。SmartScreen 或 Smart App Control 可能提示或阻止运行。程序安装到当前用户目录，通过开始菜单启动或卸载。更新和卸载前先退出托盘程序。

## 构建和测试

程序入口是 [`src/main.cpp`](src/main.cpp)，标注和几何逻辑在 [`src/core/`](src/core/)，系统截图实现在 [`src/platform/`](src/platform/)，自动测试在 [`tests/`](tests/)。项目通过 GitHub Actions 构建、测试和打包。

- [`CMakeLists.txt`](CMakeLists.txt) 要求 CMake 3.24+、C++20 和 Qt 6.8+（Core、Gui、Widgets、Test）。CI 使用 Ninja 和 Qt 6.12.0，在 macOS 以 Xcode/SDK 构建 arm64（部署目标 macOS 15.2），在 Windows 以 MSVC 14.44 和 Windows SDK 构建 x64。Windows 安装器由 Inno Setup 6 打包。
- [构建工作流](.github/workflows/build.yml) 用 CMake 配置 Release 并启用 `BUILD_TESTING`，执行 `cmake --build build --parallel 2`。准备好固定版测试字体后，在 `build/` 中运行 `ctest --output-on-failure --output-junit test-results.xml`。两端运行 `photoscreen_core`、`photoscreen_overlay` 和 `photoscreen_visual_report`，macOS 额外运行 `photoscreen_mac_image`。
- 在 [Build and package](https://github.com/Mike666wq/PhotoScreen/actions/workflows/build.yml) 打开对应提交的运行记录，下载 `Regression-macos-arm64` 或 `Regression-windows-x64` 查看测试结果和报告。Windows 上可在运行日志的 **Show QTest logs** 步骤查看逐条 QTest 结果。

## 试用包与正式发布

推送到 `main`、提交 PR，或手动运行工作流并留空 `release_tag`，可获取保留 14 天的双平台试用产物（macOS ZIP／DMG，Windows ZIP／EXE）。推送 `vX.Y.Z` 标签，或在手动运行时将 `release_tag` 填为 `vX.Y.Z`，双平台构建通过后会**直接发布** Release，附 EXE、DMG 和 `SHA256SUMS.txt`。发布后仍需在 macOS 和 Windows 实机按下面的验收清单自测，尚未完成的项目记录为「未验证」，发现问题后修复并发新版本。

验收覆盖：截图权限、窗口识别、不同缩放与多显示器、标注与中文输入、剪贴板粘贴和覆盖、安装升级卸载、开机启动，以及连续截图后的资源占用。Actions 的自动测试不替代真实桌面验收。

每次构建还上传 `Regression-*` 证据包，包含自动测试结果和基于合成图像的视觉报告。报告检查箭头长度、方向和粗细、文字大小和字重，以及马赛克绘制顺序。另含紧凑工具栏、HSV、中文字稿、窄屏与错位多屏的合成界面截图。CI 使用固定版本 Noto Sans SC 测试字体，附来源、Git blob 校验、SHA-256 与许可证；字体不进入安装包。测试还覆盖 macOS 图像方向转换、缩放裁剪、滑块同步、已有文字样式修改、文字输入和剪贴板失败重试；它们不证明真实屏幕捕获、系统权限或各应用间粘贴已经通过。

具体步骤和记录表见 [实机验收说明](docs/acceptance.md)。

## 许可证

bbben 有权授权的自有源码、原创文档和脚本采用 [MIT 许可证](LICENSE)。具体排除项见[授权范围](LICENSE_SCOPE.md)。Qt、MSVC 运行库和回归测试字体的来源与许可见 [第三方组件说明](THIRD_PARTY_NOTICES.md)。
