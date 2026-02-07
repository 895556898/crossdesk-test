# CrossDesk project overview
- Purpose: Cross-platform remote desktop system based on MiniRTC. Supports PC client and web client, with remote control over network.
- Current repo focus: Native C++ desktop client (Windows/Linux/macOS) built with xmake.
- Main modules in `src/`: app, gui, screen_capturer, speaker_capturer, device_controller, config_center, common, tools, version_checker, thumbnail, autostart.
- Build system: `xmake.lua` at repo root, C++17.
- Key dependency families: SDL3/imgui UI stack, minirtc submodule, audio/video capture and codec related libs.
- Docs: `README.md`, `README_EN.md`, `docs/FAQ.md`, and thesis context in `docs/开题报告.extracted.txt`.