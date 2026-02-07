# Suggested commands (Windows/PowerShell)
- Build default target: `xmake b -vy crossdesk`
- Configure options: `xmake f --CROSSDESK_VERSION=1.0.0 --USE_CUDA=true`
- Run app: `xmake r crossdesk`
- Debug run: `xmake r -d crossdesk`
- Update submodules: `git submodule init` and `git submodule update`
- Quick file search: `rg --files` / `rg "pattern" src`
- Repo status/diff: `git status`, `git diff -- <path>`