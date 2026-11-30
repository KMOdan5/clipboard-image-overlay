<div align="center">

# Clipboard Image Overlay

**English** | [日本語](README.ja.md)

An OBS plugin that shows a copied image on your stream with a single hotkey.<br>
The image is hidden automatically after a few seconds.<br>
Made for just-chatting streams, so you can say "look at this" without saving the file first.

Author: Kemoyama (Kemodan5)

<!-- Image: demo GIF (docs/images/demo.gif). After adding the image, remove the comment markers around the next line -->
<!-- <img src="docs/images/demo.gif" width="720" alt="Showing a copied image with a hotkey and hiding it automatically"> -->

### **[Download the latest version](https://github.com/KMOdan5/clipboard-image-overlay/releases/latest)**

For Windows: `clipboard-image-overlay-(version)-windows-x64-installer.exe` (installer)

</div>

## Features

| 📋 Copy and show instantly | ⏱️ Hidden automatically after a while | 🗂️ Show again from the history |
|---|---|---|
| Just copy an image and press the hotkey to show it on your stream. | Images fade out and are hidden after a while, so you never have to worry about forgetting to hide them. | Choose an image from the list of images you have shown to show it again. |

<details open>
<summary>Details</summary>

- Large images are scaled down automatically so they do not go off the screen
- Examples of images you can show
  - Images copied from a browser or chat app
  - Screenshots taken with `Win + Shift + S`
  - Selections copied from paint tools (with transparency)
  - Image files copied in File Explorer (GIF animations are played)
- Press the pause hotkey to keep the image on screen
- You can add images and show several images at the same time
- In the history dock, you can show, pause, and hide images while looking at the thumbnails
- You can switch to another image even before the display time is up
- The transition effect (fade, etc.) can be changed with OBS's built-in Show/Hide Transition

</details>

## Roadmap to 1.0

<!-- Image: roadmap illustration (docs/images/roadmap.png), shared with the Japanese README. After adding the image, remove the comment markers around the next line -->
<!-- <p align="center"><img src="docs/images/roadmap.png" width="720" alt="Roadmap to 1.0"></p> -->

| Release | Version | What's included |
|---|---|---|
| October 2026 | 0.1 (beta) | Beta test (closed test with acquaintances): checking the core features on different environments |
| November 2026 | 0.2 (beta) | Public beta test: adding the history dock and an installer |
| November 2026 | 0.3 (beta) | Public beta improvements: showing why an image could not be shown, Studio Mode support, and an OBS version check in the installer |
| Late November 2026 | 1.0 | Official release: showing multiple images at once, controls in the history dock, support for other canvases (vertical streaming), and a list of image sources with removal |

## Requirements

- Windows 10 / 11
- OBS Studio 31.1.1 or later
- Not supported: operating systems other than Windows, such as macOS and Linux

## Installation and usage

Download the latest version from [Releases](https://github.com/KMOdan5/clipboard-image-overlay/releases/latest). This is the only official place to get the plugin. For installation and usage, see the [manual (Japanese)](docs/manual/ja.md). An English manual will be added after version 1.0.

## Terms of Use

- Free to use for both individuals and companies, including monetized streams.
- No credit is required. If you like it, I would be happy if you mention it on your stream or social media.
- If you would like to support development, please consider supporting me via [GitHub Sponsors](https://github.com/sponsors/KMOdan5) or [BOOTH](https://gelazy.booth.pm/).
  - Your support will be used to develop streaming tools.
- Please make sure you have the rights (such as copyright) to the images you show.
- Modifications and redistribution must follow GPL-2.0.

## Privacy Policy

- This plugin does not connect to the internet and never sends images anywhere.
- Displayed images are saved only in the plugin's folder on your computer.
- AI is used as an aid in developing the system, but this plugin has no AI features and never uses images to train AI.

## Bug reports and requests

Please use the [bug report and request form](https://docs.google.com/forms/d/e/1FAIpQLSeOoU9HNzkLZx70GtSAoAbp-y8T491vJsohMwMT1NJjwKI_xA/viewform?usp=pp_url&entry.11414643=Clipboard+Image+Overlay) (in Japanese). If you use GitHub, you can also use [Issues](https://github.com/KMOdan5/clipboard-image-overlay/issues/new/choose). For security issues, follow the instructions in [SECURITY.md](SECURITY.md).

## Code signing policy

We plan to apply to SignPath Foundation for code signing of the Windows files once the plugin is more widely used.

<details>
<summary>Signing policy and team</summary>

Until signing starts, the distributed files are not signed.

- Only files built by GitHub Actions from the source code in this repository are signed.
- Each release is signed only after the author has checked and approved its contents.
- Every source change is merged through a pull request. The author's account is protected with multi-factor authentication, and release tags are protected so that only the author can create them.

**Team roles**

- Author, reviewer and approver: [KMOdan5](https://github.com/KMOdan5)
  - Defines the requirements and design, and reviews every change, including security checks and refactoring.
- Parts of the code are written with the help of AI (Claude). The author reviews AI-written code before it is merged, too.

For privacy, see the [Privacy Policy](#privacy-policy). To report a security issue, see [SECURITY.md](SECURITY.md).

</details>

## Acknowledgments

Thank you to everyone who helped with the test!

音無ユウト, [かったん](https://www.youtube.com/channel/UC7JkaWTpr8dekND5vdNyuPw), [cuezaku](https://www.twitch.tv/cuezaku), [コーラサワー](https://youtube.com/@colasour-halars), [爽葉ことと](https://x.com/sayahakototo_vt), [成乃リツ](https://www.youtube.com/@seino_ritsu), [ちゃんたけ](https://x.com/chantakegame), [月尾](https://www.youtube.com/@TsukioProductions), [諸越 狐](https://x.com/morokoshi_kon), りっつん (in no particular order)<br>
Everyone who spread the word on social media and by word of mouth<br>
All anonymous users who have used this plugin

## License

GPL-2.0
