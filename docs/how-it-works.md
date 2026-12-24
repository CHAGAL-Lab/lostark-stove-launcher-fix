# 동작 방식

[한국어](how-it-works.md) · [English](how-it-works.en.md)

stove-launcher.sh가 STOVE 크래시를 어떻게 피하는지, 설치할 때 무엇을 바꾸는지 정리한 문서. 다루는 건 업데이트 확인 단계(InstallStartTask)의 크래시뿐이고, 계정, 로그인, 지역 제한은 건드리지 않음.

## 증상

STOVE 런처를 실행하면 업데이트를 확인하는 단계에서 아무 안내 없이 꺼짐.

- 업데이트 확인(InstallStartTask) 단계에서 종료
- 다시 실행해도 매번 같은 지점에서 크래시
- 일부 Wine 빌드에서만 재현

## 원인

STOVE는 실행할 때 내 컴퓨터에 있는 게임 버전 정보(로컬 매니페스트, GameManifest_45.upf)와 서버의 최신 버전 정보를 비교해서, 무엇을 업데이트할지 정함. 이 비교(diff) 과정이 일부 Wine 빌드에서 죽는 것으로 보임.

네트워크나 파일 접근 문제는 아님. STOVE는 죽기 직전에 서버에서 받은 최신 버전 번호를 AppData/Local/STOVE/GameManifest/45_<버전>.json 파일로 남겨 두는데, 이건 서버와 통신도 파일 쓰기도 정상이라는 뜻. 버전이 서로 다른 두 매니페스트를 비교하는 코드에서만 죽음.

## 우회 방법

로컬 버전을 서버 최신 버전과 미리 똑같이 맞춰 두면, STOVE는 비교할 게 없다고 보고 크래시 나는 코드를 건너뜀.

1. 실행 전에 위 캐시 폴더에서 가장 큰 45_<숫자>.json의 숫자를 찾음
2. 로컬 GameManifest_45.upf의 local_version을 그 숫자로 바꾸고, 파일 안의 45_<숫자>.json 표기도 같이 맞춤
3. STOVE는 이미 최신이라고 판단해서 비교 단계를 건너뛰고 정상으로 시작
4. 대신 STOVE는 패치 파일을 받지 않음. 게임실행 버튼과 검사 버튼도 디스크 파일을 확인하지 않아서, 그대로 두면 패치마다 빠진 파일이 쌓임(문자열 키가 그대로 보이는 창, 투명한 아바타 등). 그래서 STOVE를 띄우기 전에 바뀐 파일을 직접 받음(아래 게임 파일 받기)
5. 실행 중에 서버 버전이 또 올라가서 다시 꺼지면, 한 번 더 맞추고 재실행. 한 번 실행에 최대 2회

매니페스트를 고칠 때 지키는 것:

- 처음 고칠 때 원본을 GameManifest_45.upf.orig로 백업
- 임시 파일에 먼저 쓴 뒤 한 번에 교체해서, 쓰다가 끊겨도 파일이 깨지지 않음
- 버전 번호 두 곳 말고는 바이트 단위로 그대로 둠

게임이나 런처가 크래시 원인이 된 코드를 바꾸면 이 우회가 더 이상 안 들을 수 있음.

## 게임 파일 받기

STOVE가 서버에서 받아 둔 매니페스트(45_<버전>.json)에 게임 파일 목록이 있음. 각 줄은 번호, 종류(F/X), 경로, 그 파일이 마지막으로 바뀐 버전, 조각 번호, 크기, 완성 파일의 md5 순서.

- 파일 전체는 매니페스트의 project_url과 같은 폴더 아래 v<버전>/<조각>.gz에 있음. 일반 gzip
- STOVE는 용량을 줄이려고 이전 버전과의 차이 파일(.xd, xdelta3)을 먼저 쓰고, 실패하면 .gz를 받음. 이 스크립트는 단순하게 항상 .gz를 받음

받는 대상:

- 마지막으로 맞춘 버전 이후에 바뀐 파일
- 디스크에 없는 파일
- 크기가 매니페스트와 다른 파일

처리 방식:

- 받기 전에 디스크 파일의 md5가 매니페스트와 같으면 받지 않음. 버전만 오르고 내용이 같은 파일이 많음
- 받은 파일은 게임 폴더 안 임시 폴더(.stove-launcher-tmp)에 풀고, md5가 맞을 때만 원래 자리로 옮김. 틀리면 기존 파일은 그대로 둠
- 받아서 md5를 확인한 파일은 .stove-launcher-patched.done.<버전>에 기록하고, 다음 실행 때는 기록된 파일을 건너뛰고 이어받음. 연결이 끊기거나 30초 동안 초당 10KB 미만이면 curl이 여러 번 다시 시도함
- 다 받으면 게임 폴더의 .stove-launcher-patched에 버전을 적고 이어받기 기록을 지움. 하나라도 실패하면 적지 않아서 다음 실행 때 실패한 파일부터 다시 시도함
- 게임이 실행 중이면 파일을 건드리지 않음. 디스크 공간이 모자라면 받지 않고 알림만 띄움
- Wine처럼 경로 대소문자를 구분하지 않고 대조함
- STOVE의 설치 기록 DB(combinedata_manifest/cacheii.db)는 고치지 않음. 게임실행은 이 DB를 보지 않고, STOVE의 복구 버튼은 디스크를 다시 계산해서 DB를 새로 씀
- 끄려면 STOVE_SELF_PATCH=0

## 설치할 때 하는 일

stove-launcher.sh 하나가 설치 프로그램과 런처를 겸함. 어디서 실행했는지로 역할이 갈림.

- 설치된 자리가 아닌 곳에서 실행하면 설치 모드, 설치된 자리에서 실행하면 런처 모드
- .deb으로 설치하면 /usr/bin에 놓이고, 시스템 경로에서는 항상 런처로만 동작

설치 모드는 기존 STOVE 아이콘을 찾아서 그 아이콘이 이 스크립트를 실행하도록 바꿈.

- ~/.local/share/applications, 바탕화면 폴더(xdg-user-dir), ~/Desktop에서 이름에 stove가 들어간 .desktop 파일을 찾고, 그 Exec= 줄이 실행하는 대상을 읽음
- 그중 바꿔도 안전한 첫 대상(홈 폴더 아래에 있고, 쓰기 가능하고, #!로 시작하는 스크립트)을 <경로>.bak.<시각>으로 백업한 뒤 그 자리에 자신을 복사

경우별 동작:

- 바꿀 대상도 STOVE 아이콘도 없음: ~/.local/bin/stove-launcher.sh에 설치하고 .desktop을 새로 만듦
- 아이콘이 Flatpak, Lutris 래퍼처럼 스크립트가 아닌 것을 실행함: 덮어쓰지 않음. zenity로 물어본 뒤 STOVE (수정) 아이콘을 새로 만들고, zenity가 없거나 거절하면 알림만 띄움. 이때는 기존 아이콘의 Exec=를 직접 바꿔야 함
- 같은 내용이 이미 설치돼 있음: 아무것도 안 함

기존 설정과 아이콘 처리:

- 교체하기 직전, 옛 스크립트에서 Wine 경로(.../bin/wineserver)와 WINEPREFIX= 값을 찾아 ~/.config/stove-launcher/env로 옮김. 그래서 교체 후에도 같은 Wine과 prefix를 씀
- 변수로 조립된 경로는 옮기지 않음. 정의되지 않은 변수가 섞이면 스크립트가 죽을 수 있어서. 설정 파일이 이미 있으면 덮어쓰지 않음
- 새 아이콘은 기존 STOVE 아이콘의 Icon= 값을 물려받음
- .deb에는 STOVE 로고를 넣을 수 없어서 기본 아이콘으로 시작함. 처음 실행할 때 이 컴퓨터의 STOVE 아이콘을 찾아서 사용자용 .desktop(~/.local/share/applications/)을 만들고, 시스템 항목보다 우선 보이게 함

## 설정 값

경로가 기본값과 다르면 아래 변수로 지정함. 셸에서 export한 값이 가장 우선이고, 그다음 ~/.config/stove-launcher/env, 마지막이 스크립트 기본값. 설정 파일은 처음에는 없으니 필요할 때 만들면 됨.

| 변수 | 기본값 | 설명 |
| --- | --- | --- |
| WINEPREFIX | ~/.wine-stove-staging | STOVE를 설치한 Wine prefix |
| STOVE_WINE_DIR | (PATH의 wine) | 쓸 Wine 빌드 폴더. 그 아래에 bin/wine, bin/wineserver가 있어야 함 |
| STOVE_DIR | <prefix>/drive_c/ProgramData/Smilegate/STOVE | STOVE.exe가 있는 폴더 |
| STOVE_GAME_MANIFEST | <prefix>/drive_c/ProgramData/Smilegate/Games/LOSTARK/combinedata_manifest/GameManifest_45.upf | 로컬 매니페스트 |
| STOVE_GM_CACHE_DIR | <prefix>/drive_c/users/<사용자>/AppData/Local/STOVE/GameManifest | 서버 최신 버전 캐시 폴더 |
| STOVE_NVIDIA_PRIME | 자동 감지 | NVIDIA PRIME 오프로드. NVIDIA 드라이버가 있으면 1, 없으면 0 |
| STOVE_SELF_PATCH | 1 | 게임 파일 직접 받기. 0이면 끔 |
| STOVE_GAME_DIR | 매니페스트 폴더의 상위(…/Games/LOSTARK) | 게임 설치 폴더 |
| STOVE_PATCH_CDN | 매니페스트 project_url의 폴더 | 패치 파일 주소 |
| STOVE_LOG_FILE | ~/.local/state/stove-launcher/stove-autofix.log | 로그 파일 |
| STOVE_LAUNCHER_CONFIG | ~/.config/stove-launcher/env | 설정 파일 위치 |

stove-launcher.sh를 직접 고치면 다음 설치 때 덮어써지니, 바꿀 게 있으면 이 변수들로 조정.

## 부가 기능

- 중복 실행 방지: 아이콘을 여러 번 눌러도 첫 실행만 통과하고, 나머지는 "이미 실행 중입니다" 알림을 띄우고 끝남. 아무것도 안 떠 있는데 이 알림이 나오면 flock(util-linux 패키지)이 없을 가능성이 큼
- STOVE 위치 찾기: 기본 prefix에 STOVE가 없으면 ~/.wine*, ~/Games/*, Lutris, Bottles, Flatpak Wine 경로에서 STOVE.exe를 찾음. 그래도 못 찾으면 zenity로 폴더를 묻고 설정 파일에 저장
- Wine 빌드 고르기: STOVE_WINE_DIR이 비어 있는데 STOVE가 8초 안에 꺼지면, 지금 Wine이 안 맞는다고 보고 다른 Wine 빌드를 고르는 창을 띄움. 고른 값은 저장
- 추가 설치 필요 없음: 매니페스트는 sed와 awk로 다루고 파일은 curl, gzip, md5sum으로 받아서 Python이나 jq가 없어도 됨

## Windows 사용자 폴더 찾기

서버 최신 버전 캐시는 Wine prefix 안의 Windows 사용자 폴더(drive_c/users/<이름>) 아래에 있음. 이 폴더 이름은 리눅스 로그인 계정명과 다를 수 있어서, Public, Default User, All Users를 뺀 첫 폴더를 이름순으로 고름.

- 한 prefix에 사용자 폴더가 여러 개면 엉뚱한 폴더를 고를 수 있음
- 이 경우 로그에 synced local_version 줄이 안 나오고 크래시가 다시 남
- 맞는 폴더는 AppData/Local/STOVE/GameManifest가 들어 있는 폴더
- ~/.config/stove-launcher/env에 그 GameManifest 폴더 경로를 직접 적어서 지정

```sh
: "${STOVE_GM_CACHE_DIR:=/home/you/.wine-stove-staging/drive_c/users/you/AppData/Local/STOVE/GameManifest}"
```
