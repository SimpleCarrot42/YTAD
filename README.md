<div align="center">

# 🎵 YTAD

**A desktop GUI for downloading audio from YouTube videos.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-FF6F00?style=for-the-badge&logo=python&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-downloader-FF0033?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

</div>

YTAD (YouTube Audio Downloading) is a small desktop app that downloads the audio track of a YouTube video and saves it in the format and folder you choose. It uses `yt-dlp` under the hood and checks GitHub for a newer version on startup.

## ✨ Features

- Paste a video URL and pick an output folder with a file browser
- Choose the audio format: **MP3**, **M4A**, **WAV**, or **AAC**
- Downloads the best available audio and converts it with FFmpeg
- Live status indicator with success and error dialogs
- Self-updater that replaces `main.py` when a new version is published

## 📦 Requirements

- Python 3 with Tkinter (on Linux install `python3-tk`)
- [FFmpeg](https://ffmpeg.org/) available on your `PATH`
- Python packages:

```sh
pip install yt-dlp ttkbootstrap requests
```

## 🚀 Run

```sh
python main.py
```

Paste the video URL, choose the format and output folder, and press **Download**.

## 📝 Notes

- Only single videos are downloaded (`noplaylist: True`); playlists are skipped.
- The window icon is loaded from a hardcoded local path near the bottom of `main.py`. Point it at an icon on your machine, or remove the `iconphoto` line if the file does not exist.
- On startup (and periodically while running) the script downloads the latest `main.py` from this repository and restarts itself if the version in `versions.txt` differs. Only run copies you trust.
- The default output folder is your OS music directory, when it exists.

## 📄 License

MIT — see [LICENSE](LICENSE).
