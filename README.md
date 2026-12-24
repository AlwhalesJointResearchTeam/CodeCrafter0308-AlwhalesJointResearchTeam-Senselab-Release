# SenseLab v0.7.3

Released on 2026-12-24 for Windows x64.

- [Download the SenseLab v0.7.3 installer](https://github.com/AlwhalesJointResearchTeam/CodeCrafter0308-AlwhalesJointResearchTeam-Senselab-Release/raw/main/SenseLabSetup_v0.7.3.exe)
- [ZJU-BioFlex 使用手册（中文 PDF，6 页）](./ZJU-BioFlex_User_Manual_v0.7.3_zh-CN.pdf) · [下载手册](https://github.com/AlwhalesJointResearchTeam/CodeCrafter0308-AlwhalesJointResearchTeam-Senselab-Release/raw/main/ZJU-BioFlex_User_Manual_v0.7.3_zh-CN.pdf)
- [Installer SHA-256](./SenseLabSetup_v0.7.3.exe.sha256) · [Manual SHA-256](./ZJU-BioFlex_User_Manual_v0.7.3_zh-CN.pdf.sha256) · [Update metadata](./version.json)

Close SenseLab before running the installer. Select the language, installation folder and default project folder. The installer updates the Windows application only. ZJU-BioFlex V1.0 requires compatible firmware that supports CV, IT and independent ECG control.

## BioFlex over Bluetooth Low Energy

1. Open **Connection**, select **BLE - JSON** and click **Scan BLE**. Double-click **ZJU-BioFlex**.
2. Open **Module** and select **BioFlex**. The window reads the board settings. Use **Read settings** to refresh them.
3. Choose CV, IT or ECG. Check the parameters, select **Start** and click **Confirm**. Check the status at the bottom of the window.

| Mode | Operation | X Key | Y Key |
| --- | --- | --- | --- |
| CV | Continuous scans between the lower and upper potentials | `E_MV` | `I_UA` |
| IT | Current at a fixed potential for the specified duration | `T_MS` | `I_UA` |
| ECG | Independent start and stop, with lead status | `timestamp` | `ECG_RAW` |

CV and IT share one measurement channel. Starting either mode ends the other. To stop the measurement before disconnecting, select **Stop** on the CV or IT tab and click **Confirm**. **Disconnecting leaves CV running.** IT runs until its timer expires. Stop ECG separately on its own tab.

Enter channel ID `01` in **Channel Setting**, preserving the leading zero. Select the Y key from the received fields and click **Apply Channel**. For ECG, `timestamp` is a sample index. Each connected BLE report contains at most one recent ECG sample. See page 5 of the manual for CSV export and preserving the order of CV samples.

## Dielectric Excitation

The original sweep and heating controls are now under **Module** in **Dielectric Excitation**. Use **Sweep Mode Setting** or **Heat Setting** as before. For a USB ZigBee receiver, select its actual COM port and 38400 baud, 8N1. Opening the connection queries settings and leaves frequency and PWM unchanged.

## Distribution

Installers use Git LFS. Use the download link above or fetch LFS objects after cloning. SenseLab checks `version.json` on the main branch for updates. Older packages remain available in this repository.
