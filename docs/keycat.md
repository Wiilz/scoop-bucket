# KeyCat

[返回软件清单](../README.md)

住在系统托盘里的桌面宠物黑猫：你打字它跟着按键，你晃鼠标它扭头盯着看。免费但不开源（v1.2.0 起闭源，条款见上游 [LICENSE](https://github.com/ElloboDK/KeyCat/blob/main/LICENSE)）；官方 Windows 包只有 x64。

## 安装与更新

```powershell
scoop install lz-bucket/keycat
scoop update keycat
scoop uninstall keycat
```

- 直接解压官方 NSIS 安装包，保留 `KeyCat.exe` 和 `THIRD_PARTY_NOTICES.txt`，只删除安装器插件和卸载程序。不运行官方安装器，不写入系统的卸载项。
- Scoop 会创建 `keycat` 命令和 **KeyCat** 开始菜单快捷方式。依赖 Microsoft Edge WebView2 Runtime，Windows 11 通常已内置。
- **用 `scoop update keycat` 更新，不要点托盘菜单里的「重启并更新」。** KeyCat 用 Tauri 自带的更新器，会下载并运行官方安装器；Scoop 副本没有安装器留下的安装记录，结果可能是在 Scoop 之外另装一份。本包不修改程序，也不禁用它的更新检查，所以菜单里仍可能出现更新提示，忽略即可。
- 更新、卸载前从托盘菜单完整退出 KeyCat；关掉设置窗口不等于退出。KeyCat 仍在运行时，Scoop 会拒绝卸载。
- 上游只为装在 `C:\Program Files` 下的副本创建免 UAC 的管理员登录任务。Scoop 副本（包括 `-g` 全局安装）开启「以管理员身份运行」后，每次启动都会弹 UAC。

## 数据与卸载

KeyCat 的应用标识是 `com.ellobok.keycat`。以下位置依据上游闭源前的 Windows 源码确认：

| 位置 | 内容 | `scoop uninstall keycat` |
|------|------|------|
| `%APPDATA%\com.ellobok.keycat` | 设置、外观和猫的记忆（`settings.json`）、`log.txt` 等 | 删除 |
| `%LOCALAPPDATA%\com.ellobok.keycat` | WebView2 数据（`EBWebView`） | 删除 |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 的 `KeyCat` 值 | 开机自启 | 指向本 Scoop 安装时删除 |
| `图片\KeyCat` | 「拍一张」、今日小结卡片等导出的图片 | 保留 |

- **安装、更新（包括强制更新）保留数据**，不搬迁或覆盖上述目录。本包不声明 `persist`，也不提供自动备份。
- **`scoop uninstall keycat` 会删除当前用户的两个数据目录，无需 `-p`**。设置、外观、猫的记忆（关系等级、统计等）和日志都会丢失，需要保留的请在退出 KeyCat 后先复制这两个目录。`-p` 不改变这一行为。删除的目录与官方卸载程序勾选「删除应用数据」时相同。
- 清理放在 `post_uninstall`，且仅在 Scoop 命令为 `uninstall` 时执行；更新过程中同样会调用这个 hook，但不会删除。程序文件移除失败（例如 KeyCat 仍在运行）时不会清理。
- 仅清理运行卸载命令的用户，全局卸载也不遍历其他用户目录。AppData 环境变量为空或不是绝对路径时跳过；`com.ellobok.keycat` 本身是用户创建的链接/联接目录时警告并跳过，需手动处理。
- 官方卸载程序同样会删除开机自启的 `KeyCat` 值。本包只在它指向 Scoop 中的 keycat 应用目录时删除，指向官方安装版等其他位置时保留。
- 文件占用或权限不足会报错，不会强杀进程或静默宣称清理成功。请完整退出 KeyCat 后手动处理残留；此时程序文件可能已被移除。

**这不是便携模式**：运行期间仍使用 AppData，只是卸载时清理已知的数据目录。若与官方安装版并存或先后使用，二者共用这些目录，Scoop 卸载也会删除它们。

如果之前用官方安装器装过 KeyCat：先退出原版，再到 Windows「设置 → 应用」卸载原版，**不要勾选删除应用数据**，然后用 Scoop 安装。设置会沿用；官方卸载程序会删掉开机自启，需要的话在 Scoop 版里重新打开。

## 验证

在仓库根目录运行（需要已安装 Scoop 和 7-Zip）：

```powershell
pwsh -NoProfile -File ./tests/keycat.Tests.ps1
```

如已下载与清单版本匹配的官方安装包，可同时验证 SHA256 和真实 Scoop 解包：

```powershell
pwsh -NoProfile -File ./tests/keycat.Tests.ps1 -Archive ./KeyCat-Windows-Setup.exe
```

测试覆盖以下内容：

- schema、入口、autoupdate URL 和生命周期 hook 白名单。
- 安装、更新及其他命令保留数据和启动项。
- 普通卸载只删除两个 KeyCat 数据目录和指向本安装的启动项；相似名称目录、其他应用数据、`图片\KeyCat` 和指向其他副本的启动项都保留。
- 目录不存在时重复清理、无效环境变量及联接目录保护。
- 提供安装包时，还验证 SHA256、真实 Scoop 解包和清理后的文件布局。

注册表读写在测试中替换为模拟函数，不改动真实注册表；文件操作只用临时目录。测试不执行安装器、不启动 KeyCat，不能代替完整的安装/卸载和实际运行验证。也可用 `powershell -NoProfile -File` 运行。
