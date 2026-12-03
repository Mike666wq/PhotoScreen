# PhotoScreen 授权范围

根目录的 [MIT 许可证](LICENSE) 仅覆盖本仓库中 bbben 有权授权的自有源码、原创文档和脚本。第三方内容的原许可、版权与授权声明继续按原条款有效，组件信息见[第三方组件说明](THIRD_PARTY_NOTICES.md)。

## 排除项

- `third_party/`（含 `third_party/qt/` 的 Qt 许可文本）。随包部署的 Qt 库及插件、MSVC 运行库、Inno Setup 安装引擎，以及 CI 下载的 Noto Sans SC 字体和 OFL 文本，均适用各自条款。
- 构建与测试引用的外部 GitHub Actions、aqtinstall、平台 SDK，以及验收文档引用的外部样例，均依各自原条款处理。
- `resources/Info.plist.in` 和 `packaging/windows.iss` 的模板来源待核，这两个文件整体排除。
- 其他来源或贡献授权待核实的内容，以及任何适用其他许可的内容，也排除在本次 MIT 授权之外。

本次授权声明适用于当前源码树。历史标签、发布包和已分发的二进制沿用各自适用的条款。
