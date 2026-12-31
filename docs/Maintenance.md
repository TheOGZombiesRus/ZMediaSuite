# Upgrade Z Media Suite

Use **Settings → Maintenance → Check for updates** to check GitHub and open the matching download.

## Installed copy · older preview only

Stable 31 is portable. Keep it in a fresh folder separate from installed copies. The following setup instructions apply only to older installers.

1. Close all copies, including browser-mode servers. Back up irreplaceable files.
2. Run the new Setup for the same architecture. Select **Start in full offline mode** if desired. Setup reuses your profiles and saves a separate profile backup under your home folder when installed data exists.
3. Open the app and verify storage paths, history and matches. Setup keeps the previous program beside the installation in a numbered rollback folder. Keep it until you finish checking.

If setup stops, close the app and check disk space. Check the installer details before moving a leftover .new folder aside. Keep backups private.

## Portable copy

Extract the ZIP to a new, empty folder. Close all copies. Run **Upgrade Portable.exe** in the new folder and select the old portable program folder. Confirm the profile copy. Verify your library before retiring the old folder. Browser sessions and saved credentials stay behind.

Never unzip a portable edition over an installed copy. If you mixed them, preserve your profiles and repair Setup separately.

## Set up FFmpeg

Quick scans work without video tools. For scene comparisons and detailed track information in **Stable 31 portable on Windows x64**, use a matching pair of FFmpeg and FFprobe.

1. Close Z Media Suite. Start at [FFmpeg's Windows downloads](https://ffmpeg.org/download.html#build-windows). For example, choose a **static** x64 build from [Gyan](https://www.gyan.dev/ffmpeg/builds/). Check the publisher's SHA-256. Extract the archive into a separate folder with [7-Zip](https://7-zip.org/) if needed.
2. Open the folder containing **ZMediaSuite.exe**. If `runtime\ffmpeg` already exists, move just that subfolder to a safe backup outside the app. Leave **runtime** and its Python files in place.
3. Create `runtime\ffmpeg\bin`. From the extracted build's **bin** folder, copy **ffmpeg.exe** and **ffprobe.exe** together. Check the final layout.

```text
ZMediaSuite.exe
runtime\ffmpeg\bin\ffmpeg.exe
runtime\ffmpeg\bin\ffprobe.exe
```

4. Reopen the app. Run a **Full** scan of the selected videos and try a scene comparison in **Inspector**. If detection fails, check for an extra version folder or a second **bin** folder. To roll back, close the app and restore the saved **ffmpeg** folder.

Already have both tools on Windows PATH? Restart the app and try Inspector before copying anything. The portable pair takes priority for full scans.

## Remove

Use Windows Installed apps to uninstall Setup editions. Profiles remain under your home folder in .zmediasuite. For portable versions use the maintenance menu to retire the old copy while keeping its data.
