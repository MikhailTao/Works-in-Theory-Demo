# 凑活能用 · Works in Theory

[中文](#中文) · [English](#english)

## 中文

**[下载 Windows 64 位试玩版 0.1.4][download]** · [版本说明和校验值][version] · [所有版本][releases] · [反馈][feedback]

### 安装和启动

1. 下载上面的完整 ZIP。无需注册 GitHub 账号。若从发布页下载，请选 `Works-in-Theory-Demo-0.1.4-win-x64.zip`。其余更新文件和源码归档不能单独安装游戏。
2. 右键点击 ZIP，选择「全部提取」，解压到一个你有写入权限的新文件夹。保留全部内容，包括 `versions` 文件夹。
3. 打开解压后的文件夹，双击 **`WorksInTheoryLauncher.exe`**。请勿在压缩包内运行。若要创建快捷方式，请指向这个启动器。
4. 在主菜单的「设置」里选择语言、窗口模式和分辨率。可以离线玩。若出现「选择存档」，先核对进度再选择。

### 第一次玩

选「开始工作」进入教学，已有进度选「继续工作」。看画布上的端子说明，从电源端子拖线到灯泡端子。固定元件可以接线、测量，不能移动、删除或随意改参数。接好回路后点「试运行」。对照画布上的目标检查读数，达标后点「交付」。遇到困难可以用顶栏的提示和百科。

想看电压和电流怎么变化？等试运行结束，在顶栏打开「仿真参数」，改好时长和步长，用下拉框选单位，点「运行仿真」。波形图会自动打开。也可以从顶栏打开「波形图」。自己选参数试测不会自动通过任务。交付前请按任务要求重新试运行。

想直接设计电路？选「自由实验」，展开分类或搜索元件和模块。自由实验不会推进教学。

在「自由实验」里打开「示例」→「PWM 驱动 NMOS」。双击 P1 修改占空比，点顶栏「波形图」，对比栅源电压 Vgs 和 R1 电流。Q1 导通时会拉低栅极电压。

试用互补 PWM 时，选同一组、同一相的上管和下管输出，分别接探头。调大死区，观察两路同时为低电平的时间如何变化。游戏里的 PWM 输出逻辑信号，不能直接给 NMOS 的栅极提供电压。

### 更新到 0.1.4

1. 保存图纸并退出游戏。首次升级前，按下方说明留一份独立备份。
2. 使用 0.1.3 完整包的玩家可直接通过启动器更新，存档位置不变。从 0.1.0、0.1.1 或 0.1.2 升级时，原启动器可以下载兼容更新。想换用新版启动器，请下载本页的完整 ZIP，解压到新文件夹，更新桌面快捷方式。不要把两版文件混在同一目录。
3. 用以前游玩时的 Windows 账户打开游戏。从 0.1.2 或更早版本首次迁移时，游戏会先将旧档备份到 `%APPDATA%\WorksInTheory\Migration\Demo`，再复制到新位置。打开存档，检查进度、图纸和装配。确认无误前保留原目录和备份。旧目录中的存档不会同步后续更改。

新版启动器支持游戏内更新。开启检查后，下次从启动器进入游戏时会检查新版本。确认下载并等待核验，保存进度后再选「重启游戏并安装」。想离线玩可以选「暂不开启」。旧启动器可能在进入游戏前询问，仍按原有偏好检查更新。要让游戏里的新设置生效，请从新版完整包启动。更新文件由启动器自动选择，无需手动下载或解压。

### 备份和换电脑

退出游戏和启动器，在 Windows 文件资源管理器地址栏输入 `%APPDATA%`。将对应的整个存档文件夹（含隐藏文件）复制到安装目录和存档目录之外。

| 试玩版本 | 存档文件夹 |
| --- | --- |
| 0.1.3–0.1.4 | `WorksInTheory\Demo` |
| 0.1.2 及更早版本 | [查看旧版存档位置](https://github.com/MikhailTao/Works-in-Theory-Demo/blob/fa13b4ab380f8651ce9cf78a207664be88b40f55/INSTALL.md#备份和换电脑) |

换电脑时，在新电脑首次启动游戏前，将备份放回对应版本的相对位置。旧档请放回旧位置，让新版游戏处理迁移。若目标已有存档，先分别备份，不要覆盖或合并。只复制游戏安装文件夹不会带走进度。

### 常见问题

- **启动器找不到文件或提示损坏**　确认已全部解压。核对[发布页][version]上的 SHA-256，必要时重新下载到新文件夹。请勿绕过文件校验或关闭系统防护。
- **进度不见了**　先检查 Windows 账户、存档选择和备份位置。找不到原档时先不要覆盖文件。
- **下载中断**　检查网络和可用空间，稍后重试，或重新下载完整包。

### 怎么反馈

打开 [GitHub 反馈页][feedback]，登录后选择模板。写明游戏版本、出现问题的步骤、预期结果和实际结果。也可以从主菜单右下角的 **?** 打开反馈页，点「预览反馈」，确认后复制到 GitHub 提交。只复制不会发送。

例如，「在 0.1.4 的自由实验里搜索 LED，清空搜索后分类列表没有恢复。」截图请遮住姓名、邮箱和文件路径。反馈公开可见，不要上传存档、日志、令牌或密钥。

## English

**[Download the Windows x64 demo 0.1.4][download]** · [Release notes and checksums][version] · [All releases][releases] · [Feedback][feedback]

### Install and launch

1. Download the full ZIP above. No GitHub account is required. On the release page, choose `Works-in-Theory-Demo-0.1.4-win-x64.zip`. The update files and source archives aren’t standalone installers.
2. Right-click the ZIP, select **Extract All** and choose a new folder you can write to. Keep all the contents together, including the `versions` folder.
3. Open the extracted folder and double-click **`WorksInTheoryLauncher.exe`**. Don’t run it inside the ZIP. Point any shortcuts to this launcher.
4. Open **Settings** in the main menu to choose your language, window mode and resolution. You can play offline. If **Choose a save** appears, check the progress before selecting a save.

### First session

Select **Start work** for the tutorial or **Continue work** to resume. Follow the terminal labels on the canvas and drag a wire from the supply to the lamp. You can wire and measure fixed parts, but you can’t move, delete or freely edit them. Once the circuit is complete, select **Test run**. Compare your readings with the targets on the canvas and select **Deliver** when they match. Hints and reference pages are on the top toolbar.

To see how voltage and current change, wait for the test run to finish, then open **Sim settings** on the top toolbar. Change the duration and time step, choose units from the dropdowns and select **Run**. The waveform viewer opens automatically. You can also select **Waveforms** on the top toolbar. A custom run doesn’t count toward the task. Run the task test again before delivery.

Want to build your own circuit? Choose **Sandbox** and browse the categories or search for parts and modules. Sandbox doesn’t advance the tutorial.

In **Sandbox**, open **Demos** → **PWM to NMOS**. Double-click P1 to change the duty cycle. Select **Waveforms** on the top toolbar to compare gate-to-source voltage (Vgs) with current through R1. When Q1 turns on, it pulls the gate voltage down.

To try complementary PWM, probe the high-side and low-side outputs of the same group and phase separately. Increase the dead time and watch how long both outputs stay low. A PWM logic signal can’t supply gate voltage directly to an NMOS in the game.

### Update to 0.1.4

1. Save your drawings and close the game. Before upgrading for the first time, make a separate backup as described below.
2. If you installed the full 0.1.3 ZIP, update through its launcher. Your save location stays the same. If you’re on 0.1.0, 0.1.1 or 0.1.2, your existing launcher can download a compatible update. To switch to the new launcher, download the full ZIP above, extract it to a fresh folder and update your shortcuts. Keep the two installations separate.
3. Open the game under the same Windows account you used before. When migrating from 0.1.2 or earlier for the first time, the game backs up your previous demo saves in `%APPDATA%\WorksInTheory\Migration\Demo` before copying them to the new location. Check your progress, drawings and assembly. Keep the original folder and backup until you’ve confirmed everything is there. Changes won’t sync back to the old save folder.

The new launcher supports in-game updates. Enable checks to look for new versions the next time you start through the launcher. Confirm the download, wait for verification and save before selecting **Restart game and install**. Choose **Not now** to play offline. Older launchers may prompt before the game opens and still use their original update preferences. To use the new in-game setting, start the launcher from the new full ZIP after extraction. The launcher selects the right update files for you. You don’t need to download or extract them manually.

### Backups and moving to another PC

Close the game and launcher. Enter `%APPDATA%` in the Windows File Explorer address bar. Copy the entire save folder for your version, including hidden files, somewhere outside the installation and save folders.

| Demo version | Save folder |
| --- | --- |
| 0.1.3–0.1.4 | `WorksInTheory\Demo` |
| 0.1.2 and earlier | [Find the previous save folder](https://github.com/MikhailTao/Works-in-Theory-Demo/blob/fa13b4ab380f8651ce9cf78a207664be88b40f55/INSTALL.md#backups-and-moving-to-another-pc) |

On your new PC, restore the backup to the path for its version before starting the game for the first time. Put older saves at the old location so the game can migrate them. If saves already exist, back up both sets separately. Don’t merge or overwrite them. Copying the installation folder alone won’t transfer progress.

### Troubleshooting

- **Missing or damaged files** — Check that you extracted everything. Compare the SHA-256 with the [release page][version] and download a fresh copy to a new folder if needed. Don’t bypass file checks or disable system protection.
- **Missing progress** — Check the Windows account, selected save and backup location. Avoid overwriting files while looking for the original.
- **Interrupted download** — Check your connection and available storage. Retry later or download the full ZIP again.

### How to send feedback

Open [GitHub Issues][feedback], sign in and choose a template. Include the version, steps to reproduce, expected result and actual result. You can also open **?** at the bottom right of the main menu, choose **Preview feedback**, review the text and copy it into GitHub before submitting. Copying alone doesn’t send anything.

For example, “In 0.1.4 Sandbox, I searched for LED and cleared the search, but the categories didn’t return.” Hide names, email addresses and file paths in screenshots. Reports are public. Keep saves, logs, tokens and keys private.

[download]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases/download/v0.1.4/Works-in-Theory-Demo-0.1.4-win-x64.zip
[version]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases/tag/v0.1.4
[releases]: https://github.com/MikhailTao/Works-in-Theory-Demo/releases
[feedback]: https://github.com/MikhailTao/Works-in-Theory-Demo/issues/new/choose
