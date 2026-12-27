**[한국어](#한국어) | [English](#english)**

# 한국어

**던전 키퍼 2 현세대화·한글 패치**는 1999년 게임 던전 키퍼 2(스팀판·GOG판)를 요즘 컴퓨터에 맞게 고치고 한글화하는 설치 프로그램입니다. 그래픽과 입력을 직접 처리하므로 DDrawCompat이나 dgVoodoo 같은 외부 프로그램은 필요 없습니다.

게임 자체는 들어 있지 않습니다. **스팀이나 GOG로 설치한 게임이 있어야 합니다.**

![한글 메인 메뉴](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/main-menu.png)

## 필요한 것
- 스팀 또는 GOG의 던전 키퍼 2 (영문판)
- 윈도우 10 또는 11, DirectX 11을 지원하는 그래픽 카드

## 설치
1. 게임을 끄고 `Dungeon_Keeper_2_Modern_Patch_v0.9.zip`을 푼 뒤 `Dungeon_Keeper_2_Modern_Patch_Setup_v0.9.exe`를 실행해 언어를 고릅니다.
2. 스팀판과 GOG판 폴더는 자동으로 찾습니다. 둘 다 있으면 단추로 고르고, 못 찾으면 «찾기…»로 고릅니다. 맞는 게임이면 ✔ 표시가 나옵니다.
3. «설치»를 누르고, 평소처럼 게임을 실행합니다.

이미 설치된 게임 폴더에 바로 넣습니다. 바꾸는 파일의 원본은 게임 폴더의 `dk2kr_backup`에 보관합니다. 다른 한글 패치나 모드가 깔려 있으면 먼저 원래대로 되돌려 주십시오.

서명이 없는 파일이라 «Windows의 PC 보호» 창이 나올 수 있습니다. «추가 정보» → «실행»을 누르시면 됩니다.

## 달라진 점

### 화면
![21:9 화면을 가득 채운 게임 화면](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/in-game.png)

![해상도, 주사율, 창 모드를 고르는 그래픽 설정](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/graphics-settings.png)

- 모니터 해상도와 와이드 화면을 지원하고, 글자도 해상도에 맞춰 커집니다.
- 게임의 «그래픽 설정»에서 해상도, 주사율, 창 모드를 고를 수 있습니다.
- DirectX 11로 직접 그립니다. 주기적으로 끊기던 문제도 줄었습니다.

### 요즘 윈도우에서 생기던 문제
- 게임을 끝낼 때 화면이 멈추고 꺼지지 않던 문제를 고쳤습니다.
- `Alt` + `Tab`으로 다른 창에 다녀와도 화면이 검어지지 않습니다.

### 한글화
![한글 자막이 나오는 임무 설명](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/briefing-subtitles.png)

- 메뉴, 도움말, 임무 글을 한글화했습니다.
- 원래 소리만 나오던 임무 브리핑과 결과 해설에 한글 자막을 넣었습니다.
- 설치할 때 English를 고르면 게임 글은 영문 그대로입니다.

## 사용법

| 조작 | 하는 일 |
|---|---|
| `Alt` + `Enter` | 창 모드와 전체 화면 바꾸기 |
| `Alt` + `Tab` | 다른 창으로 나가기 |

다른 창으로 나가도 게임은 계속 진행됩니다. 자리를 비울 때는 일시 정지해 주십시오.

## 알아 두실 점
- 음성, 제작진 명단, 글자가 그려진 그림은 영어 그대로입니다.
- 21:9 같은 넓은 화면에서 게임 안은 화면 전체를 쓰지만, 메인 메뉴와 임무 설명은 가운데에 4:3으로 나오고 양옆은 검게 비어 있습니다.
- 멀티플레이는 확인하지 못했습니다.

## 되돌리기
설치 프로그램을 다시 실행해 «원래대로 되돌리기»를 누르시면 됩니다. 저장한 게임은 그대로 둡니다.

## 글꼴과 참고
한글 글꼴은 송명체(SIL 오픈 폰트 라이선스)입니다. 일부 고침은 Cedric Mössner의 [dk2hires](https://github.com/TheMorpheus407/dk2hires)(MIT) 조사 결과를 따랐습니다.

---

# English

**Dungeon Keeper 2 Modern Patch** is a setup program that updates the 1999 game Dungeon Keeper 2 (Steam and GOG) for modern PCs and adds an optional Korean translation. It handles graphics and input itself, so no external wrapper such as DDrawCompat or dgVoodoo is needed.

The game itself is not included. **You need the game installed from Steam or GOG.**

![Main menu with the Korean translation](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/main-menu.png)

## What you need
- Dungeon Keeper 2 from Steam or GOG
- Windows 10 or 11, and a graphics card that supports DirectX 11

## Installing
1. Close the game, unzip `Dungeon_Keeper_2_Modern_Patch_v0.9.zip`, run `Dungeon_Keeper_2_Modern_Patch_Setup_v0.9.exe` and choose your language. Choose English to play in English.
2. The Steam and GOG folders are found automatically. If you have both, pick one with the buttons. If neither is found, use "Browse…". A ✔ appears when the folder is the right one.
3. Click "Install", then start the game as usual.

The patch goes straight into your existing game folder. The original files are kept in `dk2kr_backup` there. If you use other graphics wrappers or mods, restore the original game first.

The files are not signed, so Windows may show "Windows protected your PC". Click "More info", then "Run anyway".

## What is new

### Display
![The game filling a 21:9 screen](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/in-game.png)

![Graphics settings with resolution, refresh rate and window mode](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/graphics-settings.png)

- Your monitor's resolution and widescreen, with text that scales to match.
- Choose the resolution, refresh rate and window mode in the game's graphics options.
- Draws directly with DirectX 11, which also reduces the regular stutter.

### Problems on modern Windows
- The game no longer freezes when you quit.
- The screen no longer turns black when you switch windows with `Alt` + `Tab`.

### Korean translation (optional)
![Mission briefing with Korean subtitles](https://raw.githubusercontent.com/hospi0/Dungeon-Keeper-2-Modern-Patch/main/images/briefing-subtitles.png)

- Menus, help and mission text are translated.
- The spoken mission briefings and debriefings, which had no text in the original, have Korean subtitles.

## How to use it

| Control | What it does |
|---|---|
| `Alt` + `Enter` | Switch between window and full screen |
| `Alt` + `Tab` | Switch to another window |

The game keeps running while you are in another window. Pause it before you step away.

## Good to know
- On wide screens, the game itself fills the screen, but the main menus and briefings stay 4:3 with black bars at the sides.
- Multiplayer has not been checked.
- With the Korean translation, voices, credits and text inside pictures stay in English.

## Uninstalling
Run the setup program again and click "Restore original". Your saved games are kept.

## Credits
The Korean font is Song Myung (SIL Open Font License). Some fixes follow the findings of [dk2hires](https://github.com/TheMorpheus407/dk2hires) by Cedric Mössner (MIT).
