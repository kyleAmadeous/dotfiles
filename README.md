# dotfiles

> 멀티 머신 개발 환경 설정 및 dotfiles 관리

## 머신 목록

| ID | 머신 | OS | 용도 |
|----|------|----|------|
| `rog-g14` | ASUS ROG Zephyrus G14 | Windows 11 (WSL Ubuntu 24.04) | 메인 개발 |
| `mbp-m2-14` | MacBook Pro M2 14" | macOS | 모바일 개발 |
| `mac-mini-m2` | Mac mini M2 | macOS | 서브 워크스테이션 |
| `server-15004` | Server 15004 | Linux | 서버 |
| `server-15006` | Server 15006 | Linux | 서버 |
| `mac-pro-m5` | Mac Pro M5 | macOS | 워크스테이션 |

## 구조

```
dotfiles/
├── machines/          # 머신별 설정
│   ├── rog-g14/       # .zshrc, etc.
│   ├── mbp-m2-14/
│   ├── mac-mini-m2/
│   ├── server-15004/
│   ├── server-15006/
│   └── mac-pro-m5/
├── shared/            # 공통 설정
│   ├── zsh/           # aliases.zsh
│   ├── git/           # .gitconfig, .gitignore_global
│   ├── ai/            # AGENTS.md (Codex·Claude 공통 지침), CLAUDE.md (Claude Code 전역 지침)
│   ├── bin/           # 공통 스크립트 (tmux-sessionizer.sh, teams-send)
│   └── vim/           # init.vim
└── docs/              # 설정 가이드
    ├── windows-dev-setup-guide.md
    └── mac-dev-setup-guide.md
```

## 공통 스택

- **Terminal**: Zsh + Oh My Zsh + Powerlevel10k
- **CLI**: fzf, fd, bat, eza, ripgrep, jq, btop
- **AI**: Claude Code, Codex
- **Editor**: Neovim, VS Code
- **Runtime**: Node.js (nvm), Python (pyenv)
- **Infra**: Docker, AWS CLI, Azure CLI, gcloud CLI
- **VCS**: Git (SSH)

## 공통 스크립트

### `teams-send` — Teams 채팅에 메시지 보내기

Teams Workflows webhook으로 Adaptive Card 메시지를 보낸다. `bash`, `curl`, `jq`가 필요하다.

```bash
teams-send -c ai-dev "배포 완료"          # ~/.config/teams/ai-dev 의 webhook으로 전송
echo "본문" | teams-send -c ai-dev -t "제목"
teams-send -n "본문"                      # dry run: payload만 출력
teams-send -l                             # 설정된 채팅 목록
```

머신에 설치하는 순서:

1. 명령을 PATH에 연결한다. `~/.local/bin`은 `shared/zsh/path.zsh`가 PATH에 넣는다.
   ```bash
   mkdir -p ~/.local/bin && ln -sfn "$DOTFILES/shared/bin/teams-send" ~/.local/bin/teams-send
   ```
2. 채팅마다 webhook URL 파일을 만든다. 파일 이름이 `-c`에 쓰는 채팅 이름이다. URL은 클립보드에서 바로 넣는다.
   ```bash
   mkdir -p ~/.config/teams && chmod 700 ~/.config/teams
   pbpaste | tr -d '[:space:]' > ~/.config/teams/ai-dev && chmod 600 ~/.config/teams/ai-dev
   ```
3. 그 머신의 Claude가 이 도구를 쓰게 하려면 `~/.claude/local.md`에 사용법을 적는다.

webhook URL은 secret이다. URL을 아는 사람은 누구나 그 채팅에 글을 쓸 수 있다. 이 저장소에 commit하지 않는다.

## 업데이트 이력

- 2026-11-30: 공통 스크립트 `shared/bin/teams-send` 추가 — Teams 채팅 webhook 전송, URL은 `~/.config/teams/`에만 보관
- 2026-11-30: 기계별 Claude 지침 `~/.claude/local.md` import 추가 — git 추적 대상 아님, 없으면 무시
- 2026-09-26: AI 에이전트 전역 지침(`shared/ai/`) 추가 — `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md` symlink
- 2026-04-05: dotfiles 구조 개편 (machines/shared 분리)
- 2026-04-04: 초기 생성
