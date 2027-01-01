# 凑活能用 · Works in Theory

## 中文

**[直接下载 Windows 64 位完整包（0.1.2）][download]** · [所有版本][releases] · [提交反馈][feedback] · [English](#english)

### 第一次玩

1. 点上面的下载链接。无需 GitHub 账号。等下载完成，按 **Ctrl + J**，找到 `Works-in-Theory-Demo-0.1.2-win-x64.zip`，点文件夹图标。
2. 右键点击 ZIP，选「全部解压缩」或「全部提取」。选择一个新的可写文件夹，例如桌面上的 `WorksInTheory-012`，点「提取」。请保留所有文件，包括 `versions` 文件夹。
3. 打开解压后的文件夹，双击 **`WorksInTheoryLauncher.exe`**。如果看不见扩展名，找类型为「应用程序」的 **WorksInTheoryLauncher**。不要在 ZIP 里直接运行。
4. 如果游戏里问是否检查更新，开启后从下次用启动器启动时开始检查 GitHub，下载前会再问你。选「暂不开启」可以离线玩。按 **Esc** 只跳过这一次。已经选过的玩家可能看不到这一步。
5. 如果出现「选择存档」，先预览并核对进度。点「开始工作」去见小夏，或点「继续工作」接着玩。「自由实验」可以直接搭电路。语言、分辨率和窗口模式都在「设置」里。

想从桌面打开？右键启动器，选「显示更多选项」→「发送到」→「桌面快捷方式」。保留原文件的位置。

### 试试 LED

从主菜单进入「自由实验」，在「搜索元件与模块」里输入 `LED`。在游戏中，把 5 V 直流电源、330 Ω 电阻和 LED 串联，LED 的 A 端朝电源正极，K 端朝负极。上电观察，再断电、对调 LED 两端并重新上电。灯泡可以反接，LED 为什么不亮了？

### 在游戏内更新

使用 0.1.2 完整包里的启动器并开启更新检查后，在主菜单查看更新。发现新版本时，核对版本号，点「下载更新」。等游戏显示「下载已核验」，保存好进度后点「重启游戏并安装」。启动器会再次验证更新，安装后重新打开游戏。

想先玩？点「稍后」或「取消下载」。已下载但选择稍后安装的更新，下次需要重新下载。网络中断时可以点「重试检查」，也可以先离线玩。

### 已有 0.1.0 或 0.1.1

1. 先保存图纸和装配，退出游戏和启动器。按 **Win + R**，输入 `%APPDATA%\Fogport`，回车。把整个 `BuckLab` 文件夹复制到游戏和存档目录之外备份。找不到旧进度时先别覆盖任何文件。
2. 已开启更新检查的玩家可以打开原来的启动器。如果提示有新版本，确认下载，完成后仍从启动器进入。直接打开旧目录里的游戏程序会跳过更新和启动器校验。
3. 想在游戏内检查和下载后续更新，或没看到更新提示？请按上面的步骤把 **0.1.2 完整包** 解压到新文件夹，把快捷方式指向新启动器。旧启动器只更新游戏，仍可能在游戏打开前弹窗。不要单独替换 EXE。
4. 在同一个 Windows 账户下打开游戏，核对进度和图纸后再处理旧目录。保留备份。不同版本各自保存的改动不会自动合并。换电脑或恢复备份前请读随包的 `Guide.md`，不要把备份直接合并进已有存档。

**打不开？** 首次安装选完整包。`Works-in-Theory-Windows.zip`、`release.json`、`release.sig` 供启动器使用，GitHub 的 Source code 归档不能启动游戏。若提示损坏，请保留安全防护，核对[发布页][version]的 SHA-256，重新下载可信完整包并解压到新文件夹。不要绕过启动器直接运行。

### 怎么反馈

在主菜单点右下角的 **?** 进入反馈。写下版本、操作步骤、预期和实际结果。点「预览反馈」，检查后点「复制预览」。打开 [GitHub 反馈页][feedback]，登录、选择模板、粘贴并提交。只复制不会发给我们。进不了游戏也能直接用这个链接。没有 GitHub 账号可以把文字发给邀请你试玩的人。

例如，「0.1.2，我在灯板接好线后点了试运行，灯亮了，但没找到下一步。」也欢迎告诉我们哪条提示让你困惑。

**反馈公开可见。** 请遮住姓名、邮箱和文件路径。不要上传存档、日志、令牌或密钥。

## English

**[Download the full Windows x64 demo (0.1.2)][download]** · [All releases][releases] · [Send feedback][feedback] · [中文](#中文)

### First launch

1. Use the download link above. You don’t need a GitHub account. Once the download finishes, press **Ctrl + J**, find `Works-in-Theory-Demo-0.1.2-win-x64.zip` and click the folder icon.
2. Right-click the ZIP, choose **Extract All**, select a new writable folder such as `WorksInTheory-012` on your desktop and click **Extract**. Keep all the files together, including the `versions` folder.
3. Open the extracted folder and double-click **`WorksInTheoryLauncher.exe`**. If Windows hides extensions, look for **WorksInTheoryLauncher** with the type **Application**. Don’t run it inside the ZIP.
4. If the game asks about updates, enabling checks lets the launcher contact GitHub from the next launch. It asks before downloading. Choose **Not now** to play offline or press **Esc** to skip this time. You may skip this screen if you’ve chosen before.
5. If **Choose a save** appears, preview your progress before choosing. Select **Start work** to meet Jess or **Continue work** to pick up where you left off. **Sandbox** takes you straight to the circuit editor. Language, resolution and window mode are in **Settings**.

Want a desktop shortcut? Right-click the launcher and choose **Show more options** → **Send to** → **Desktop (create shortcut)**. Leave the original file where it is.

### Try an LED

Open **Sandbox** from the main menu and type `LED` in **Search library**. In the simulator, connect a 5 V DC supply, a 330 Ω resistor and the LED in series. Face A toward the positive terminal and K toward the negative terminal. Turn the power on and observe. Turn it off, reverse the LED and turn it back on. A bulb works both ways. Why does the LED go dark?

### Updating in the game

Use the launcher from the full 0.1.2 ZIP and enable update checks. Check the main menu for updates. When a new version appears, check the version number and select **Download update**. Once you see **Download verified**, make sure your progress is saved, then select **Restart game and install**. The launcher verifies the update again, installs it and reopens the game.

Want to keep playing? Choose **Later** or **Cancel download**. If you choose **Later** after the download finishes, you’ll need to download it again. If the connection fails, choose **Retry check** or play offline.

### Upgrading from 0.1.0 or 0.1.1

1. Save your drawings and assembly, then close the game and launcher. Press **Win + R**, enter `%APPDATA%\Fogport` and press Enter. Back up the entire `BuckLab` folder somewhere outside the game and save folders. If your progress is missing, don’t overwrite anything.
2. If update checks are on, open your existing launcher. If it offers an update, confirm the download and keep using the launcher. Opening the old game executable directly skips updates and launcher checks.
3. Want to check for and download future updates in the game, or didn’t see a prompt? Extract the **full 0.1.2 ZIP** into a fresh folder as described above and point your shortcut to the new launcher. The old launcher updates only the game and may still ask before the game opens. Don’t replace the EXE on its own.
4. Use the same Windows account and check your progress and drawings before removing the old folder. Keep your backup. Edits made in different versions won’t merge automatically. Read the bundled `Guide.md` before moving to another PC or restoring a backup. Don’t merge a backup into existing saves.

**Having trouble?** Use the full ZIP for a first install. The launcher uses `Works-in-Theory-Windows.zip`, `release.json` and `release.sig`. GitHub’s Source code archives don’t contain a playable build. If files appear damaged, keep security protection on, check the SHA-256 on the [release page][version] and extract a fresh trusted full ZIP into a new folder. Don’t bypass the launcher.

### How to send feedback

Select **?** at the bottom right of the main menu to open feedback. Tell us your version, what you tried, what you expected and what happened. Select **Preview feedback**, review it and choose **Copy preview**. Open [GitHub Issues][feedback], sign in, pick a template, paste the text and submit. Copying alone doesn’t send it to us. You can use the link even if the game won’t start. Without a GitHub account, send your notes to whoever invited you to play.

For example, “In 0.1.2 I wired the lamp and clicked Test run. It lit up, but I couldn’t find the next step.” We’d also love to know which hints were confusing.

**Reports are public.** Hide names, email addresses and file paths. Leave out saves, logs, tokens and keys.

[download]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases/download/v0.1.2/Works-in-Theory-Demo-0.1.2-win-x64.zip
[releases]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases
[version]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases/tag/v0.1.2
[feedback]: https://github.com/MikhailTao/Works-in-Theory-Demo/issues/new/choose
