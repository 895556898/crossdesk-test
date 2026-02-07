# Code style and conventions
- Language: C++17 (configured in `xmake.lua`).
- Naming tendencies from layout: modules/directories and many build targets use snake_case (e.g., `screen_capturer`, `device_controller`, `config_center`).
- Project is cross-platform: platform-specific code lives under OS subfolders (windows/linux/macosx).
- Build settings emphasize warnings as errors on Windows (`/WX`) and static runtime (`MT`).
- Follow existing per-module separation and keep edits localized/surgical.