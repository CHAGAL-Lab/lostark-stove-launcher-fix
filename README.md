# Lost Ark KR — STOVE launcher crash fix

[한국어](README.md) · [English](docs/README.en.md)

우분투 Wine에서 STOVE 런처(로스트아크 한국 클라이언트)가 업데이트 확인 단계에서 아무 안내 없이 꺼지는 문제 우회

## 설치

.deb 패키지로 설치하면 앱 목록에 "STOVE (수정)" 아이콘이 생기고, 이 아이콘으로 실행하면 크래시를 피해서 STOVE가 뜸.

1. [Releases](../../releases/latest)에서 .deb 파일을 받아 더블클릭
2. 앱 센터가 열리면 Install
3. 앱 목록에서 STOVE (수정) 실행
4. 런처가 뜨면 게임실행 버튼 클릭

크래시를 피하려고 버전 번호를 미리 맞추면 STOVE는 패치 파일을 받지 않음. 그래서 패치가 나오면 이 스크립트가 바뀐 게임 파일을 직접 받아서 교체함. 진행 상황은 알림과 진행 창으로 보임.

## 안 될 때

- STOVE 설치 위치를 못 찾거나 실행 직후 꺼지면 폴더를 고르는 창이 뜸. 한 번 고르면 저장돼서 다음부터는 안 물음
- 실행 기록은 ~/.local/state/stove-launcher/stove-autofix.log에 남음. 문제가 생기면 이 파일부터 확인

## AI 에이전트로 설치

Lutris, Bottles, Flatpak Wine처럼 STOVE를 특이한 방식으로 설치했다면 .deb 설치가 맞지 않을 수 있음. 이럴 때는 AI 코딩 에이전트(Claude Code, Codex, Antigravity 등)에게 설치를 맡길 수 있음.

- 에이전트에 [skills/stove-launcher-fix](skills/stove-launcher-fix) 폴더 링크를 주고 설치해 달라고 하면 됨. 저장소를 미리 받을 필요 없음
- 에이전트가 이 컴퓨터의 실제 설치 상태(Wine 경로, prefix, 아이콘)를 진단해서 거기에 맞춰 연결함
- 크래시 우회 자체는 stove-launcher.sh를 그대로 쓰고, 에이전트는 경로 찾기와 연결만 대신함

## 동작 방식

무엇을 왜 우회하는지, 설치할 때 무엇을 바꾸는지, 설정 값은 [docs/how-it-works.md](docs/how-it-works.md)에 정리해 둠.
