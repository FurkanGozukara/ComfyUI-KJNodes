<!-- SECOURSES:START -->
<div align="center">

# KJNodes for ComfyUI: Resize, Masks, Set and Get Nodes

**Kijai's utility nodes for ComfyUI: image resize, batch and mask tools, Set and Get nodes for tidy graphs, and model optimization helpers.**

<a href="https://www.patreon.com/posts/105023709"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ComfyUI Auto Installer: 1-Click Windows, Linux &amp; Cloud With Presets"></a>
<a href="https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=SkXrYezeEDc"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [kijai/ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)

ComfyUI-KJNodes is a large utility pack by kijai. People install it for Image Resize, the Set and Get nodes that replace long wires, mask and image batch tools, and nodes that switch attention or compile a model.

The SECourses presets for LTX 2.3, LTX 2.5 and FLUX 2 use these nodes. The ComfyUI installer from Patreon adds the pack straight from the original repository, and this fork is a copy of it.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=SkXrYezeEDc"><img src="https://img.youtube.com/vi/SkXrYezeEDc/maxresdefault.jpg" width="100%" alt="Audio to Video With LTX 2: Make One Image Sing Any Song in ComfyUI (45-Second Demo)"></a><br><a href="https://www.youtube.com/watch?v=SkXrYezeEDc"><b>Audio to Video With LTX 2: Make One Image Sing Any Song in ComfyUI (45-Second Demo)</b></a><br><a href="https://furkangozukara.com/videos/make-any-image-sing-or-talk-45-second-lip-sync-videos-with-ltx-2/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=nxsCBTcCVp4"><img src="https://img.youtube.com/vi/nxsCBTcCVp4/maxresdefault.jpg" width="100%" alt="Open a Preset, Press Run: Your First FLUX 3 Klein Image in ComfyUI on Windows"></a><br><a href="https://www.youtube.com/watch?v=nxsCBTcCVp4"><b>Open a Preset, Press Run: Your First FLUX 3 Klein Image in ComfyUI on Windows</b></a><br><a href="https://furkangozukara.com/videos/comfyui-for-beginners-install-it-then-create-and-edit-ai-images-with/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/): ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models.
- [LTX-2.5 in ComfyUI: Setup, VRAM, Speed, Audio and Low-VRAM Runs](https://furkangozukara.com/guides/ltx-2-5-comfyui-local-video-guide/): LTX-2.5 in ComfyUI: files, setup, enhancer trap, audio to video. RTX 5090: 5 s 1280x704 clip in 40 to 56 s, 23 to 24 s with a new seed; low-VRAM runs.
- [ComfyUI: 1-Click Installer, Presets and Tutorials](https://furkangozukara.com/topics/comfyui/): Our maintained ComfyUI auto installer (Windows, Linux, RunPod, Massed Compute, SimplePod) with Sage Attention, Triton and ready presets, plus every ComfyUI tutorial, update log and preset release.

## 🧩 Related SECourses apps and posts

- **[ComfyUI Latest Updates: New Models, Presets and Improvements](https://www.patreon.com/posts/173170104)**: ComfyUI update log with the latest four releases; V144 adds ten presets for Fibo 2.0, MOSS Image Edit and FastH3 Omni, for 106 ready presets in total. ([guide](https://furkangozukara.com/apps/comfyui-latest-updates-new-models-presets-and-improvements/))
- **[ComfyUI Install & FLUX 3 Klein: The Complete Beginner Tutorial](https://www.patreon.com/posts/172760666)**: ComfyUI beginner tutorial: install on Windows and learn FLUX 3 Klein with 16 core examples, precise image edits, RTX 5090 tests and launcher tuning. ([guide](https://furkangozukara.com/apps/comfyui-install-flux-3-klein-the-complete-beginner-tutorial/))

## ❓ Questions and answers

**How do I install KJNodes?**

The [SECourses ComfyUI installer](https://www.patreon.com/posts/105023709) sets it up with the other nodes its presets need.

**What are the Set and Get nodes for?**

A Set node stores a value under a name and a Get node reads it somewhere else in the graph, so you need fewer wires.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->


# KJNodes for ComfyUI

At this point pretty random collection of utility, model optimization and QoL nodes, while keeping dependencies at minimum.

Documentation is mostly in the node descriptions and tooltips.

# Installation
1. Clone this repo into `custom_nodes` folder.
2. Install dependencies: `pip install -r requirements.txt`
   or if you use the portable install, run this in ComfyUI_windows_portable -folder:

  `python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\ComfyUI-KJNodes\requirements.txt`

# JS extensions:

Node insert (default hotkey D, configurable) and shake to disconnect (default disabled, found in settings to enable):

https://github.com/user-attachments/assets/e81f02e6-9cb0-4cb3-bcdd-67e7bd5bf6fb

Node swap (default hotkey S, configurable):

https://github.com/user-attachments/assets/735d973e-1b8b-4936-a1fb-29736b9c063a


### Set/Get

# UPDATE March 19th 2026

Complete (backwards compatible as far as I'm aware currently) rewrite of Set/Get nodes.

# Changelog March 19th 2026

## New Features

- **Nodes 2.0 support** - Works with nodes 2.0 as well as legacy.

- **Subgraph support** — Set/Get now works across subgraph boundaries. A Set in a parent graph is visible to all child subgraphs, and Get nodes search upward through ancestors. Cross-graph connections are resolved during prompt execution.

- **Convert link to Set/Get** — Right-click any link midpoint to convert it into a Set/Get pair.

- **Convert to links** — Right-click a Set or Get node to convert the pair back to direct links.

- **Convert outputs to Set/Get** — Batch operation to convert all outputs of selected nodes into Set/Get pairs at once.

- **Canvas right-click menu** — "Convert outputs on all selected nodes to Set/Get" and "Convert selected Set/Get to links".

- **Keyboard shortcuts** — Ctrl+Shift+S (add Set to selected / at cursor), Ctrl+Shift+G (add Get at cursor), Ctrl+Shift+L (force-show all connections toggle).

- **"Convert ALL Set/Get to links" setting** — One-click button in settings to replace every Set/Get pair with direct links, including across subgraph boundaries.

- **Show links setting** — Combo setting (never / selected / always) to control when virtual links between Set/Get pairs are drawn. "Selected" mode shows links only for currently selected Set/Get nodes. Ctrl+Shift+L temporarily forces all links visible.

- **Add Set/Get from connection menu** — When dragging from a slot, "Add SetNode" and "Add GetNode" entries appear next to "Add Reroute" in the connection menu.

- **Shift+middle-click creates Set/Get** — Shift+middle-click on an output slot creates a connected SetNode; on an input slot creates a connected GetNode. Optional setting to override normal middle-click to also create Set/Get instead of Reroute.

- **Add paired GetNode** — Right-click a SetNode to add a paired GetNode pre-configured with the same name.

- **Double-click Get to jump to Set** — Double-click a GetNode to center and select its paired SetNode.

- **Default widget value setting** — Controls the initial Constant value when a Set node is first connected: empty (default), slot name, slot name (lowercase), or slot name (UPPERCASE).

- **Type inference from output** — If a SetNode's input is unconnected but its output is connected to a typed input, the Set adopts that type and recolors accordingly.

- **Getters submenu navigates into subgraphs** — SetNode's getter list now includes cross-subgraph GetNodes and can navigate into subgraphs to focus them.

## Fixes

- **Paste rename coordination** — When pasting Set+Get pairs, GetNodes now correctly follow their SetNode's rename (e.g., `MODEL` -> `MODEL_0`).

- **Type/color reset on disconnect** — Disconnecting input or output now correctly resets type and color, but only when neither side is still connected.

- **Suffix stripping only on paste** — `validateName` no longer strips intentional `_N` suffixes from user-typed names. Only strips during paste to avoid `FOO_0_1_2` accumulation.

- **Connection drawing moved to canvas level** — Visualization links remain visible even when nodes are off-screen or collapsed.

## Settings

- Settings are now organized under **KJNodes > Set & Get** and **KJNodes > General** categories in the settings panel.


---

