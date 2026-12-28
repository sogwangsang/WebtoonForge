# WebtoonForge

Turn individual panels or a long strip into a vertical comic on Windows. Arrange panels, letter dialogue, retouch artwork and export the finished episode.

**[Download WebtoonForge for Windows x64](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.5/WebtoonForge-v0.5-preview.5-win-x64-portable-singlefile.zip)** · [Release notes](https://github.com/sogwangsang/WebtoonForge/releases/tag/v0.5-preview.5) · [User guide](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.5/USER_GUIDE_EN.md) · [SHA-256](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.5/SHA256SUMS.txt)

![Editing the Rainy Library sample in WebtoonForge with the English bubble controls open](editor.png)

## Get started

1. Extract the entire portable ZIP into a new folder where you can save files. Run **WebtoonForge.exe**. The .NET runtime is included.
2. Try **Help → Open sample comic** to explore the editor, or choose **Start with images** and arrange your panels in reading order.
3. Choose **Create project**. Each new project gets its own folder under `output` by default.
4. Double-click a bubble to edit its dialogue. Press **Ctrl+S** to save the project and use **Export** to create images.

## Choose a language

The portable edition opens in English on first launch. Under **Options → Language**, choose English, Korean, Japanese, Simplified Chinese or Spanish. The interface changes immediately and remembers your choice. Your dialogue, artwork and project names stay as you wrote them.

## Work on a comic

| Task | Where to start |
| --- | --- |
| Insert a scene into a long strip | Use **Split panel**, then **Edit → Insert image below selection**. |
| Letter a conversation | In **Bubble**, choose the shape and tail. Adjust the position, size, rotation and color of individual characters. |
| Add emphasis | Drag a sound effect, sticker, focus line or halftone from **Effects** onto the page. |
| Retouch a panel | Use **Eyedropper** and **Cover text** on flat colors. Use **Clone** to copy a nearby texture. |
| Find overlapping objects | Turn on **View → Show bubble & effect numbers** and match the numbers in **Layers**. |
| Export a strip | Choose **High quality archive** for PNG, JPG or WebP. Turn off **Smart split** for one image within the format's size limits. |

## Before you update

Back up your project folders and keep your previous copy of the app. Versions before v0.5-preview.4 cannot reopen projects saved with Clone edits.

This repository distributes Windows previews through [Releases](https://github.com/sogwangsang/WebtoonForge/releases). Choose the asset ending in `win-x64-portable-singlefile.zip`. The preview is unsigned. On first launch, the runtime extracts to the Windows temporary folder. Testing on a separate clean Windows installation is still pending.

The package includes [Gamja Flower](https://github.com/google/fonts/blob/main/ofl/gamjaflower/OFL.txt) and [Nanum Pen Script](https://github.com/google/fonts/blob/main/ofl/nanumpenscript/OFL.txt). Find their copyright notices and full SIL Open Font License 1.1 texts under `licenses/HandFonts` in the ZIP.
