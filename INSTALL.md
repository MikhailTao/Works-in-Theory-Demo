# 凑活能用 · Works in Theory

[中文](#中文) · [English](#english)

## 中文

**[下载 Windows 64 位试玩版 0.1.2][download]** · [版本说明和校验值][version] · [所有版本][releases] · [反馈][feedback]

### 安装和启动

1. 下载上面的完整 ZIP。无需注册 GitHub 账号。若从发布页下载，请选 `Works-in-Theory-Demo-0.1.2-win-x64.zip`。其余更新文件和源码归档不能单独安装游戏。
2. 右键点击 ZIP，选择「全部提取」，解压到一个你有写入权限的新文件夹。保留全部内容，包括 `versions` 文件夹。
3. 打开解压后的文件夹，双击 **`WorksInTheoryLauncher.exe`**。请勿在压缩包内运行。若要创建快捷方式，请指向这个启动器。
4. 在主菜单的「设置」里选择语言、窗口模式和分辨率。可以离线玩。若出现「选择存档」，先核对进度再选择。

### 第一次玩

选「开始工作」进入教学，已有进度选「继续工作」。从电源端子拖线到灯泡端子，接好回路后点「试运行」。对照画布上的目标检查读数，达标后点「交付」。遇到困难可以用顶栏的提示和百科。

想直接设计电路？选「自由实验」，展开分类或搜索元件和模块。自由实验不会推进教学。

### 更新

- **使用 0.1.2 完整包**　开启更新检查后，下次从启动器进入游戏时会检查新版本。可以在游戏内确认下载、查看进度或稍后再试。下载核验完成后，保存进度再选「重启游戏并安装」。下载完成后选「稍后」，下次需重新下载。
- **使用 0.1.0 或 0.1.1 的启动器**　启用检查后，更新提示可能在游戏启动前出现。旧启动器只更新游戏。想使用游戏内更新界面，请把新版完整包解压到新文件夹，改用其中的启动器。
- **不想联网**　首次询问时选「暂不开启」。也可以日后下载完整包手动升级。升级前先备份，核对进度和图纸后再处理旧目录。

### 备份和换电脑

退出游戏和启动器。在 Windows 文件资源管理器地址栏输入 `%APPDATA%`，打开 `Fogport`，将整个 `BuckLab` 文件夹复制到安装目录和存档目录之外。这是 0.1.2 及更早版本使用的存档位置。只复制游戏文件夹不会带走进度。

换电脑时，在目标 Windows 账户下将备份还原到相同位置。若那里已有存档，先分别备份，不要直接合并或覆盖。打开游戏核对进度、图纸和装配。详见完整包中的 `Guide.md`。

### 常见问题

- **启动器找不到文件或提示损坏**　确认已全部解压。核对[发布页][version]上的 SHA-256，必要时重新下载到新文件夹。请勿绕过文件校验或关闭系统防护。
- **进度不见了**　先检查 Windows 账户、存档选择和备份位置。找不到原档时先不要覆盖文件。
- **下载中断**　检查网络和可用空间，稍后重试，或重新下载完整包。

### 怎么反馈

打开 [GitHub 反馈页][feedback]，登录后选择模板。写明游戏版本、出现问题的步骤、预期结果和实际结果。也可以从主菜单右下角的 **?** 打开反馈页，点「预览反馈」，确认后复制到 GitHub 提交。只复制不会发送。

例如，「在 0.1.2 的自由实验里搜索 LED，清空搜索后分类列表没有恢复。」截图请遮住姓名、邮箱和文件路径。反馈公开可见，不要上传存档、日志、令牌或密钥。

## English

**[Download the Windows x64 demo 0.1.2][download]** · [Release notes and checksums][version] · [All releases][releases] · [Feedback][feedback]

### Install and launch

1. Download the full ZIP above. No GitHub account is required. On the release page, choose `Works-in-Theory-Demo-0.1.2-win-x64.zip`. The update files and source archives aren’t standalone installers.
2. Right-click the ZIP, select **Extract All** and choose a new folder you can write to. Keep all the contents together, including the `versions` folder.
3. Open the extracted folder and double-click **`WorksInTheoryLauncher.exe`**. Don’t run it inside the ZIP. Point any shortcuts to this launcher.
4. Open **Settings** in the main menu to choose your language, window mode and resolution. You can play offline. If **Choose a save** appears, check the progress before selecting a save.

### First session

Select **Start work** for the tutorial or **Continue work** to resume. Drag a wire from a supply terminal to a lamp terminal. Once the circuit is complete, select **Test run**. Compare your readings with the targets on the canvas and select **Deliver** when they match. Hints and reference pages are on the top toolbar.

Want to build your own circuit? Choose **Sandbox** and browse the categories or search for parts and modules. Sandbox doesn’t advance the tutorial.

### Updates

- **Full 0.1.2 ZIP** — Enable update checks to check for new versions the next time you start through the launcher. In the game, you can confirm the download, follow progress or wait until later. After verification, save your progress and select **Restart game and install**. If you choose **Later** after downloading, you’ll need to download again.
- **0.1.0 or 0.1.1 launcher** — If checks are enabled, the prompt may appear before the game opens. Older launchers update only the game. For in-game updates, extract the new full ZIP to a fresh folder and use the included launcher.
- **Offline play** — Choose **Not now** when first asked. You can download the full ZIP later to update manually. Back up first and check your progress and drawings before removing any old folder.

### Backups and moving to another PC

Close the game and launcher. Enter `%APPDATA%` in the Windows File Explorer address bar, open `Fogport` and copy the entire `BuckLab` folder somewhere outside the installation and save folders. This is the save location for 0.1.2 and earlier. Copying the game folder alone won’t transfer progress.

On another PC, restore the backup to the same location under the destination Windows account. If saves already exist, back up both sets separately. Don’t merge or overwrite them. Check progress, drawings and assembly in the game. See `Guide.md` in the full ZIP for details.

### Troubleshooting

- **Missing or damaged files** — Check that you extracted everything. Compare the SHA-256 with the [release page][version] and download a fresh copy to a new folder if needed. Don’t bypass file checks or disable system protection.
- **Missing progress** — Check the Windows account, selected save and backup location. Avoid overwriting files while looking for the original.
- **Interrupted download** — Check your connection and available storage. Retry later or download the full ZIP again.

### How to send feedback

Open [GitHub Issues][feedback], sign in and choose a template. Include the version, steps to reproduce, expected result and actual result. You can also open **?** at the bottom right of the main menu, choose **Preview feedback**, review the text and copy it into GitHub before submitting. Copying alone doesn’t send anything.

For example, “In 0.1.2 Sandbox, I searched for LED and cleared the search, but the categories didn’t return.” Hide names, email addresses and file paths in screenshots. Reports are public. Keep saves, logs, tokens and keys private.

[download]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases/download/v0.1.2/Works-in-Theory-Demo-0.1.2-win-x64.zip
[version]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases/tag/v0.1.2
[releases]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases
[feedback]: https://github.com/MikhailTao/Works-in-Theory-Demo/issues/new/choose
