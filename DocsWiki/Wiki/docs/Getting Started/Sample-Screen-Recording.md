# Sample Screen Recording

This page demonstrates how a saved WebM recording appears inside a wiki document.

**The video below is a synthetic demonstration clip, not a real screen capture.**

![Sample demonstration recording](Sample-Recording.webm)

# Screen Recording Guide

Record browser tabs, application windows, or your desktop directly in Docs Wiki.

## Record your own procedure

1. Click **Open Local Folder** and select the documentation folder.
2. Select a Markdown page where the recording should be embedded.
3. Click **Record Screen**.
4. Choose a destination folder and `.webm` filename.
5. Select audio options: **shared tab/system audio**, **microphone**, both, or neither.
6. Click **Start**, choose the screen/window/tab, and grant permission.
7. Click **Stop**, review the video, and click **Save and embed**.

> **Do not record or publish sensitive information.** Review every recording before saving or uploading it to IIS.

## Audio support

- Microphone audio requires microphone permission.
- Shared audio is available only when the browser and selected sharing source provide it.
- When both are selected, the wiki attempts to mix the available audio streams.

## Troubleshooting

- **Permission denied:** Retry Start and grant sharing permissions.
- **No audio:** Check browser audio-sharing checkbox and microphone permissions.
- **Cannot save:** Select a writable local folder first.
- **Video missing on IIS:** Copy the `.webm` file and updated Markdown document to IIS, and set `.webm` MIME type to `video/webm`.

> **Do not record sensitive information.** Review every recording for credentials, personal information and confidential content before publishing.