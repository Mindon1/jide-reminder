# 记得 · Jide

一个简洁的个人待办 App。随手记下一件事，再用锁屏上的云朵标识提醒自己回来看看。

采用浅蓝色界面，支持 iPhone 和 iPad。当前为个人使用版本，尚未上架 App Store，也没有 Android 原生版本。

## 功能

- 快速新增、修改待办，按「今天 / 近日 / 长期」分类。
- 置顶、完成、撤销完成，以及查看已完成事项。
- 锁屏云朵只提示是否有近期待办，不显示事项内容或数量。
- 今天、近日有未完成事项时显示提醒点；长期事项保留在清单中，不点亮提醒点。
- 支持导出 JSON 备份、合并导入备份。
- 支持通过快捷指令打开新增界面。

分类由用户手动选择，不会自动到期或删除。锁屏组件的颜色和刷新时机由 iOS 管理，通常以单色显示。

## 数据与隐私

无需注册 App 账号。待办保存在当前设备，本项目没有待办服务器、广告或统计服务；锁屏组件只读取提醒状态，不读取事项文字。iPhone 与 iPad 目前不会自动同步。

备份文件包含事项内容，请自行妥善保存，不要上传到公开仓库。卸载 App 前先导出备份。

## 安装与更新

原生 App 最低支持 iOS / iPadOS 17。Windows 电脑可借助 GitHub Actions 的 macOS 环境构建，再通过 AltStore Classic 个人签名安装；生成的 IPA 不能直接点击安装。

- 使用包含锁屏扩展的 `Jide` 安装包，安装时保留扩展。
- `JidePersonal` 是不包含锁屏组件的备用构建。
- 免费 Apple 个人签名通常需要每 7 天刷新一次；安装与续签方法见 [AltStore 官方说明](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows)。
- 更新前导出备份，使用同一 Apple 账号覆盖安装，保持 App 标识不变，不要先卸载旧版。

安装包按 `Jide-003-v1.1.ipa` 的形式命名：`003` 为递增构建编号，`v1.1` 为功能版本号。旧包归档，避免误装。

## 本地预览

需要 Node.js，无需安装 npm 依赖。在项目目录运行：

```powershell
.\Start-Preview.ps1
```

浏览器打开 <http://127.0.0.1:4173>。也可以运行 `node preview/server.mjs`。

预览版用于体验界面，记录保存在浏览器中，与原生 App 独立；它不提供 iOS 原生锁屏组件。清除浏览器站点数据前请先备份。

## 项目结构

| 目录 | 内容 |
| --- | --- |
| `ios/App` | SwiftUI 主界面与本地存储 |
| `ios/Shared` | 待办模型、备份格式和组件共享状态 |
| `ios/Widgets` | 锁屏组件与快捷指令 |
| `ios/Tests`、`ios/UITests` | Swift 单元测试与原生界面测试 |
| `preview` | 无框架的浏览器预览 |
| `tests` | JavaScript 逻辑与浏览器检查 |
| `tools` | Xcode 项目生成、资源检查与打包工具 |

## 构建与检查

JavaScript 逻辑检查：

```powershell
node --test tests/core.test.mjs
```

生成 Xcode 项目并检查资源（需要 Python 3）：

```powershell
python tools/generate_project.py
python tools/check_assets.py
```

原生编译需要 macOS 和 Xcode。仓库的 `.github/workflows/build.yml` 会校验指定源码 ZIP、解包、生成项目、运行单元测试、构建 IPA，并执行 iPhone / iPad 模拟器界面测试。

目前 Actions 使用版本化源码 ZIP 快照。修改源码后，需要重新生成 ZIP，并同步工作流中的文件名及 SHA-256；仅修改根目录源码不会自动替换工作流使用的快照。

打包工具只生成供个人重新签名的 IPA，不能代替 Apple 的设备签名。构建产物暂存在 Actions 的 `packages` 中，保留 1 天，应及时下载保存。

## 当前更新

`003 / v1.1`：长期待办不再点亮提醒点；今天、近日继续提醒；保留原有记录格式；安装包使用统一编号。具体构建及测试状态以 [Actions](https://github.com/Mindon1/jide-reminder/actions) 为准。
