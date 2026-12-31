# SPT 4.1.6 설치본과 공식 5.0.1 비교

**2026-12-30 KST · SPT 4.1.6 실사용본 유지 · 5.0.1 전환·시험·패치 제작 보류**

[33개 변경분과 기존판 4개](audit/2026-12-29-spt-5.0.1-mods.md#live33) · [317개 상세표](audit/2026-12-29-spt-5.0.1-mods.md) · [필터용 CSV](audit/2026-12-29-spt-5.0.1-mods.csv) · [설치 목록](INSTALLED-MODS.md) · [문서 색인](README.md)

**현재 구성 전체를 5.0.1로 이전하기에는 이르다.** [12월 30일 05:43에 33개 업데이트를 반영한 실사용본](audit/2026-12-30-live.md) 기준으로 외부 모드 317개 중 102개가 같은 Forge ID의 5용 파일 검증을 통과했다. 전날보다 1개 늘었다. 업데이트한 33개만 보면 19개가 해당한다. 나머지 14개 중 ORBIT는 제작자의 5용 시험판이 있다. 자체 프로젝트 24종은 별도 집계다.

[공식 최신 릴리스](https://github.com/SP-Tushonka/build/releases/latest)는 5.0.1이다. [공식 호환 범위](https://github.com/SP-Tushonka/build/releases/tag/5.0.1)에 5.0.0용 모드도 포함되지만 4.1용 파일은 제외된다. 이 문서는 공개 배포 정보, 의존성 선언과 설치 기록을 비교한 결과다. 실사용 조합과 5용 조합 모두 이번에 실행하지 않았다.

> [변경 요약](#live33) · [의존성 104건](#dependencies) · [대체·제작 판단 215건](#options) · [자체 24종](#local-port) · [대체 모드 선정](#selection5) · [자체 패치 우선순위](#patch-priority)
>
> [4.1.6 유지용 보고서](UPDATE-CHECK-4.1.6-2026-12-29.md)와 [최신 인계](HANDOVER-2026-12-30.md)는 실사용 변경 이력과 기존 시험 결과를 다룬다.

## 1. 공식 버전과 전환 조건

| 구분 | 현재 설치본 | 4.1 계열 최신판 | 공식 최신판 |
|---|---|---|---|
| SPT | [4.1.6](https://github.com/SP-Tushonka/build/releases/tag/4.1.6) | [4.1.7](https://github.com/SP-Tushonka/build/releases/tag/4.1.7) | [5.0.1](https://github.com/SP-Tushonka/build/releases/tag/5.0.1) |
| EFT 기준 빌드 | 0.16.9.5.40743 | 0.16.9.5.40743 | 1.3.5.1.48982 |
| 모드 기준 | 설치된 4.1용 파일 | 4.1 계열 일부 예외 | 5.0.1 및 5.0.0용 |
| 확인 근거 | 실행 파일 정보 및 11월 22일 로그 | 12월 18일 공식 릴리스 | 12월 27일 23시 59분 UTC 공개, 한국 시각 12월 28일 08시 59분 |

- **설치 방식** · [5.0.1 릴리스 안내](https://github.com/SP-Tushonka/build/releases/tag/5.0.1)는 4.1 설치 폴더에 덮어쓰지 않고 새로 설치하도록 명시한다. 4.1 이하용 모드는 호환 대상에서 제외된다. 5.0.1은 퀘스트·상인 가격·은신처 관련 오류 등을 수정한 패치다.
- **런타임** · 공식 안내에 적힌 .NET Desktop 및 ASP.NET Core 런타임은 10.0.9다. 이 PC의 `dotnet --list-runtimes`에는 두 런타임 모두 10.0.16이 보인다. 5.0.1을 직접 실행해 확인하지는 않았다.
- **프로필** · 공식적으로 4.1.x 프로필은 백업 후 새 설치본에 복사해 사용할 수 있다. 기존 프로필의 스토리는 초기화 또는 프레스티지 전까지 잠긴다. 모드가 만든 아이템·상인·퀘스트·팀원 데이터의 보존 여부는 별개다. 특히 이 설치본에는 프레스티지 전송을 바꾸는 모드가 있어 기존 프로필로 확인하면 손실 위험이 있다.
- **코드** · [5.0.0 변경 내역](https://github.com/SP-Tushonka/build/releases/tag/5.0.0)에 따르면 게임이 Mono에서 IL2CPP로, BepInEx가 5에서 6으로 바뀌었다. 클라이언트 플러그인은 포팅이 필요하고 서버 모드도 수정·재빌드해야 한다. 현재 게임 로그의 BepInEx는 5.4.23.5다.
- **4.1.7도 주의** · [공식 예외 사항](https://github.com/SP-Tushonka/build/releases/tag/4.1.7)에 상인·퀘스트·서버 웹 페이지 변경이 있다. 마지막 서버 로그에서 AllWeaponsFlea와 RippersCasino는 요구 버전을 `=4.1.6`으로 고정했다. 4.1.7로도 변경하지 않았다.

## 2. 설치된 외부 모드 317개

12월 30일 Forge의 두 버전 필터와 개별 빌드를 대조했다. 아래 317개는 [설치 목록](INSTALLED-MODS.md)의 고유 ID 수다. 별도 GitHub 포크·시험판은 같은 ID의 검증 통과 수에 더하지 않았다.

| 5.0.1 기준 상태 | 수 | 근거와 판단 |
|---|---:|---|
| [5.0.1 명시](audit/2026-12-29-spt-5.0.1-mods.md#direct) | **94** | Forge 5.0.1 필터에 포함되고 5용 빌드 검증 통과 |
| [5.0.0만 표시, 검증 통과](audit/2026-12-29-spt-5.0.1-mods.md#base) | **8** | SPT의 하위 패치 호환 안내에 따른 후보 |
| [5.0.0만 표시, 검증 실패](audit/2026-12-29-spt-5.0.1-mods.md#failed) | **2** | [Gunwright 2.0.1](https://sp-mod.com/mod/3128/gunwright)과 [Full Automatic Guns 5.0.0](https://sp-mod.com/mod/1972/full-automatic-guns). 두 건 모두 프로필 결속 표시 |
| [5용 미등록](audit/2026-12-29-spt-5.0.1-mods.md#missing) | **201** | 기존 모드 페이지는 있으나 5.0.1·5.0.0 양쪽 필터에서 찾지 못함 |
| [기존 모드 ID 조회 불가](audit/2026-12-29-spt-5.0.1-mods.md#unknown) | **4** | Show Me The Money, Trader Level Requirements Editor, Ref Rework, T Override의 상세 API가 404 반환 |
| [Satellite 지도 애드온](audit/2026-12-29-spt-5.0.1-mods.md#addons) | **4** | 기존 애드온 200~203의 버전 API가 404 반환. 본체에 포함된 지도와 구분 |
| [Forge 외부 배포](audit/2026-12-29-spt-5.0.1-mods.md#external) | **4** | GitHub 2개, Nexus 1개, 한국어 포팅본 1개 |
| **합계** | **317** | Forge 일반 모드 309개 + 지도 애드온 4개 + 외부 배포 4개 |

**빌드 검증을 통과한 후보는 94 + 8 = 102개**다. Forge의 `verification_status`는 배포 파일에 대한 표시다. 이 조합으로 서버를 시작하거나 레이드에서 정상 동작하는지 확인한 수치로 해석할 수 없다. 검증 실패의 원인도 API 표시만으로는 특정할 수 없다.

**프로필 결속** 표시가 있는 일반 모드는 현재 87개다. 이 중 16개는 5용 검증 통과, 2개는 검증 실패, 69개는 5용 미등록이다. [Painter](https://sp-mod.com/mod/1025/painter)와 [Tactical Gear Component](https://sp-mod.com/mod/1125)는 기존 설치 목록에 없던 결속 표시가 생겼다. 확인할 수 없는 ID는 무결속으로 간주하지 않았다.

### 현재 구성을 그대로 재현하기 어려운 이유

| 영역 | 확인한 배포 상태 | 현재 구성에 미치는 영향 |
|---|---|---|
| AI와 팀원 | [BigBrain 2.0.0](https://sp-mod.com/mod/902/bigbrain)은 5용이 있다. [SAIN](https://sp-mod.com/mod/791)·[Waypoints](https://sp-mod.com/mod/827/waypoints-expanded-navmesh)·[ORBIT](https://sp-mod.com/mod/2706/orbit)·[MoreBotsAPI](https://sp-mod.com/mod/2426/morebotsapi)는 기존 ID에 5용이 없다. | [5용 SAIN·ORBIT 시험판](#dependencies)은 따로 있다. 자체 STM은 양쪽 모두 포팅 대상이다. [비공식 SAIN 묶음](https://github.com/larbeartv-spt/Claude-SPT-5.0-Mods#readme)은 전용 BigBrain 1.5.0·Waypoints 1.9.0을 요구하며 공식 BigBrain 2.0과 함께 로드되지 않는다고 명시한다. |
| 아이템·상인 | [WTT CommonLib 4.0.0](https://sp-mod.com/mod/2310/wtt-commonlib)은 5용이 있다. WTT Armory·Artem·Pack ’n’ Strap·[Content Backport](https://sp-mod.com/mod/2512/wtt-content-backport)는 미등록이다. | 선행 라이브러리만 준비돼 있다. 프로필에 남는 품목과 상인 ID를 포함해 검토해야 한다. |
| 서버 설정·경제 | [SVM 2.2.3 → 2.3.0](https://sp-mod.com/mod/236/server-value-modifier-svm), [Ultimate Flea 1.3.3 → 2.1.1](https://sp-mod.com/mod/2844/ultimate-flea) | SVM 제작자가 **새 프리셋을 필수**로 안내한다. 현재 선택된 `Noname`은 비교 자료로 보존한다. Ultimate Flea는 기존 거래 설정 파일 7개를 보존했고 레벨·구매·판매 잠금은 꺼져 있다. |
| 화면·개조 | [UI Fixes 7.0.2](https://sp-mod.com/mod/1342/ui-fixes), [Dynamic Maps 1.4.1](https://sp-mod.com/mod/1431/dynamic-maps), [Better BepInEx 2.0.1](https://sp-mod.com/mod/3207/better-bepinex) | UI Fixes의 패치 범위가 달라졌다. 자체 F12 한글화와 세력 마커는 새 UI를 대상으로 다시 확인해야 한다. [Trader Modding 3.0.0](https://sp-mod.com/mod/1283/trader-modding-and-improved-weapon-building)은 [Modding Stats Helper](https://sp-mod.com/mod/1300/modding-stats-helper-by-wara)를 내장해 두 모드를 함께 두면 후자가 동작하지 않는다. |
| 맵·이벤트 | [Satellite 2.0.2](https://sp-mod.com/mod/3373/satellite)는 5용이 있다. 기존 Manimal 백포트 4개, [PPES](https://sp-mod.com/mod/3232/zezinhos-past-present-event-selector-ppes), ISB 2종은 5용 미등록이다. | Satellite 5용은 Icebreaker 등 기본 지도 19개를 포함한다. 기존 Backport 애드온 파일의 호환을 뜻하지 않는다. 자체 ZombieMapInfection은 세관·인터체인지 각각 50으로 설정돼 있다. |
| 프레스티지 | [Prestige Perks 0.1.11](https://sp-mod.com/mod/3332/prestige-perks)·Content Backport - Prestiges는 미등록이다. [SPT 5.0](https://github.com/SP-Tushonka/build/releases/tag/5.0.0)에 프레스티지 5·6이 추가됐다. | 현재 PrestigeStashRelax는 적용 중이고 PrestigeTransferKeep도 켜져 있다. [전송품이 코인으로 바뀐 과거 사례](fixes/2026-11-16-prestige-perks-eats-transfer.md)가 있어 데이터 보존과 중복 지급을 함께 확인해야 한다. |

**버전 번호만으로 판단하면 놓치는 사례**도 있다. 5용이 있는 104개 중 12개는 같은 모드 버전에 세대별 빌드가 여럿이다. [Transparent Sights](https://sp-mod.com/mod/2774/transparent-sights)는 설치판과 5용 모두 0.2.3이다. [Healing Autocancel](https://sp-mod.com/mod/1274/healing-autocancel)은 설치 기록 5.0.1, 플러그인 로그 1.1.0, 5용 배포판 1.6.0으로 세 번호가 다르다.

<a id="live33"></a>
### 실사용 업데이트 33개와 5용 배포의 변화

| 범위 | 5.0.1 명시 | 5.0.0만 표시·통과 | 5용 검증 실패 | 미등록 | 404·애드온·외부 | 합계 |
|---|---:|---:|---:|---:|---:|---:|
| 업데이트 반영 | 17 | 2 | 0 | 14 | 0 | 33 |
| 기존판 유지 B02·B04·B08·C13 | 2 | 0 | 0 | 2 | 0 | 4 |
| 그 외 | 75 | 6 | 2 | 185 | 12 | 280 |
| **합계** | **94** | **8** | **2** | **201** | **12** | **317** |

- **추가 확인** · [#2554 Change Helmet Visor 4.0.0](https://sp-mod.com/mod/2554/change-helmet-visor)은 5.0.1 빌드 34180이 검증을 통과했다. 33개 변경분 밖의 신규 지원이다. 설치된 3.0.0의 `AllFaceShields=true`와 `NoMask`를 새 서버 설정과 대조하고, 배율은 F12에서 따로 확인하는 안이다. #1811과 자체 바이저 패치는 후순위다.
- **기존 후보 갱신** · [UI Fixes 7.0.2](https://sp-mod.com/mod/1342/ui-fixes) 34173, [Weapon Customizer 5.0.1](https://sp-mod.com/mod/1950/weapon-customizer) 34069, [Lacy’s PvE Tweaks 1.4.2](https://sp-mod.com/mod/2395/lacys-pve-tweaks) 34174, [Magazine Check Interrupt 2.0.1](https://sp-mod.com/mod/2643/magazine-check-interrupt) 34129로 바뀌었다. [Foldables 2.0.1](https://sp-mod.com/mod/2422/foldables) 34060은 전날 추가 조사 결과를 본표에도 반영했다.
- **같은 번호, 다른 파일** · 업데이트한 7개의 4.1.6 → 5용 빌드는 WebOverlay 33652 → 33651, Foldables 34061 → 34060, Satellite 33889 → 33888, Lots of Loot 33071 → 33072, Trader Modding 33312 → 33311, Skills Extended 33892 → 33891, ECOTI 33739 → 33738이다. 기존 Transparent Sights까지 합하면 8개다. ECOTI와 GF2 Skin Pack은 33개 중 5.0.0만 표시된 두 건이다.
- **5용 미등록 14개** · [모드별 대조표](audit/2026-12-29-spt-5.0.1-mods.md#live33)에서 ORBIT 시험판 1개, 기본 맵 대조 1개, 부분 대체 5개, 자체 기능 검토 3개, 선행 조사·보류 4개로 나뉜다. 프로필 전송 조건과 기존 DB·배치 보존을 먼저 검토한다.
- **결속 표시** · 반영판 중 C03·C04·C05·C09·C10·C18의 6개와 기존판 C13에 표시가 있다. 표시가 없는 C06·C08·C16·C19도 배분 기록·배치·외형·전송품을 보존 대상으로 분류했다.

### 4.1.6 안에서의 비교

[기존 후보 48개](UPDATE-CHECK-4.1.6-2026-12-29.md#order416) 중 33개를 적용했다. [기존판 4개](UPDATE-CHECK-4.1.6-2026-12-29.md#held416)와 조건부·중복·검증 실패 11개는 남아 있다. 5용 CSV의 **4.1.6 번호 비교**는 당시 대상 버전과 현재 설치판을 비교한 값이다. 상향 15개, 동일 279개, 하위 7개, 필터 밖 4개, 기존 ID 404가 4개다. 4.1.6·4.1.7 필터에 포함된 일반 모드는 각각 301개·280개다. [4.1.6 CSV](audit/2026-12-29-spt-4.1.6-mods.csv)의 설치 전 비교와 시험 이력은 유지했다.

## 3. 로컬 구성과 파일 대조

기준은 [12월 30일 인계](HANDOVER-2026-12-30.md), [적용 매니페스트](download/manifest-update-2026-12-30.json), [설치 기록](install-records/)과 `E:\Spt`의 설정·DLL 선언이다. 설치 목록 317개는 게임 142개, 서버 86개, 양쪽 85개, 설치 루트·게임 데이터까지 포함한 혼합형 4개다.

| 항목 | 이번 비교 기준 |
|---|---|
| 기록 경로 | 기존 16,283개에 [새 경로 231개](install-records/installed-update-2026-12-30.txt)가 더해져 **16,514개**다. 파일 15,845개와 폴더 669개로 나뉜다. 수정한 경로와 새 경로를 합친 설치 당시 반영 수는 408개다. |
| 설정·번역 | [설정 차이 30개](#local-diffs)와 배포판에 대응 경로가 없는 81개를 분리했다. 업데이트 33개는 보관한 새 배포 파일 목록과 비교했다. 다른 284개는 이전 대조 결과를 이어 썼다. |
| 기존 확인 범위 | 33개 중 시험본 통과 3개, 부분 확인 13개, 미기동 17개다. 설치 당시 프로필 13개·DB 26개 보존을 확인했다. [과거 결과](audit/2026-12-30-live.md)는 실사용 조합이나 5용 호환성의 시험 결과로 쓰지 않았다. |
| 복귀점 | 12월 31일 [Drive로 백업](PROCEDURE.md#drive-backup)하고 로컬 사본을 정리했다. [복원한](PROCEDURE.md#drive-restore) `backup/416-1229/`의 `base/`와 `before-live-1230/`은 33개 **적용 전**이다. 추후 전환을 검토할 때는 적용 후 설정·기록·프로필을 한 시점에 보존해야 한다. |

### 한국어와 화면 설정

F12 사전 12개에 33개 항목을 보완한 상태다. Foldables 별도 한국어 18개와 Satellite 1,861키, C06 메뉴 10개, C11·C12의 내부 설정 버전은 5용에서 각각 대조해야 한다. [적용 내역](audit/2026-12-30-live.md)을 기준으로 하며 5용 사전이나 코드는 만들지 않았다.

### 11월 22일 실행 로그와 업데이트 전 검사 기록

- **2026-11-22 실사용 기록** · `SPT_Runtime/user/logs/spt/spt20261122.log`의 마지막 기동에서 서버 모드 185개, `BepInEx/LogOutput.log`에서 플러그인 256개를 확인했다. 서버와 클라이언트를 함께 쓰는 모드가 있어 두 수를 더하지 않는다.
- 클라이언트는 로더 시작 완료, Error 4줄, Fatal 0줄이었다. Direct Reload의 Fika 관련 패치, Show Me The Money, ECOTI, Battle Ambience에서 한 줄씩 나왔다. 서버에는 아이템 캐시 등록 오류 180줄(고유 ID 53개), 번들 1줄, 내구도 27줄, Health Per Level 1줄이 있었다. 이 수치는 4.1.6의 과거 로그다.
- `check-stm-installed`의 STM 양쪽과 SlotCategoryRelax·HelmetSlotUnion은 보관 빌드와 일치했다. `check-plugin-locales`는 5개 사전 일치, `check-web-locale`은 영어·한국어 각 230개다. 게임 로케일의 11월 22일 적용 보고서는 9,352개 적용, 3개 기존 값 일치, 누락 0개다.
- `check-lang-coverage`에서 F12 사전 영역은 5,475/5,475개였다. 사전 밖 7개 중 6개는 한글 키를 쓴다. TraderListView의 `ViewMode`·`Sort`는 영어 키에 한글 설명이 붙어 있다. 화면은 다시 확인하지 않았다.

<a id="own-current"></a>
## 4. 자체 제작 모드와 번역

[기존 집계 방식](README.md)에 따라 앱·플러그인·서버가 나뉜 한 프로젝트는 하나로 센다. **24종 중 20종은 전용 설치 폴더가 있고 2종은 번역 파일 형태이며 2종은 미설치**다. 전용 폴더가 있는 20종은 클라이언트 9종과 서버 14종 중 양쪽 공통 3종을 한 번씩 센 결과다. 이 항목들은 외부 모드 317개에 포함하지 않았다.

**현재 자체 DLL 중 5.0.1용으로 확인된 것은 없다.** 11월 22일 서버 로그에서 STM은 `~4.1.0`, 나머지 13종은 `~4.1.6`을 대상으로 선언한다. 향후 전환 시 영향을 받을 부분을 아래에 정리했다.

| 프로젝트 | 설치 버전·위치 | 5.0 검토 항목 |
|---|---|---|
| [SptTeamManager](STM-HANDOVER.md) | 1.0.0 · 양쪽 | 팀원 장비·스태시·사망 정산과 BigBrain 연동. PIT Fireteam 원본과 동시 설치 금지 |
| AirdropCaller | 0.1.0 · 양쪽과 앱 | 호출 API, 좌표, 투하 처리. 앱은 서버와 연결 확인 필요 |
| [PrestigeStashRelax](specs/2026-11-15-prestige-stash-relax-design.md) | 0.1.0 · 양쪽 | 적용 중인 창고 규칙과 드래그·클릭 패치 |
| [SptKoreanConfig](../src/SptKoreanConfig/README.md) | 0.3.0 · 게임 | BepInEx 6, Better BepInEx, 기존 메뉴 문자열 패치 |
| DynamicMapsFactionMarkers | 0.1.0 · 게임 | Dynamic Maps 1.4.1의 내부 구조와 ISB 역할 |
| GogglesWheel | 0.1.0 · 게임 | 헬멧·야시경 전환과 UI Fixes·ECOTI 중복 |
| [GridWindowScroll](../src/GridWindowScroll/README.md) | 0.1.0 · 게임 | 아이템 격자 창 및 저장된 크기 |
| IcebreakerOffMapGuard | 0.1.0 · 게임 | 기존 백포트 전용 패치의 필요성 |
| [TraderListView](../src/TraderListView/README.md) | 0.1.0 · 게임 | 상인 UI·구매·정렬과 설정 키 |
| ProfilePorter | 0.1.0 · 서버와 앱 | 새 프로필 데이터 형식과 아이템 복사·우편 처리 |
| HelmetSlotUnion | 0.2.0 · 서버 | 헬멧 부착 칸과 충돌 목록 |
| SlotCategoryRelax | 0.2.0 · 서버 | 부품 분류·약실·STM 편집기 연동 |
| SlotFilterSweep | 0.1.0 · 서버 | 현재 `Apply`가 켜져 있어 새 아이템 표에서 참조 재검사 필요 |
| [StackUnify](../src/StackUnify/README.md) | 0.1.0 · 서버 | 스택 크기와 새 SVM 프리셋 간 우선순위 |
| ScavRaidWaves | 0.1.0 · 서버 | 새 봇·웨이브 데이터 |
| [ZombieMapInfection](../src/ZombieMapInfection/README.md) | 0.1.0 · 서버 | PPES 연동과 감염률 적용 순서 |
| PrestigeTransferKeep | 0.1.0 · 서버 | Prestige Perks의 전송품 변환과 지급 중복 방지 |
| [SptKoreanLocale](../src/SptKoreanLocale/README.md) | 0.1.0 · 서버 | 새 퀘스트·아이템 키와 사전 22개의 대응 관계 |
| ModCardKorean | 0.1.0 · 서버 | ServerWebUiKorean 포함. 웹 페이지 구조와 번역 삽입 지점 |
| WebConfigBridge | 0.1.0 · 서버 | 웹 인증·경로와 이미 제거한 연동 모드의 잔여 기능 |
| [PluginLocales](../src/PluginLocales/README.md) | 번역 파일 5종 | 대상 모드별 키와 파일 위치 |
| [ServerWebKorean](SERVER-WEB-KOREAN.md) | 웹 번역 230개 키 | 새 서버의 웹 언어 키 |
| AirdropProbe | 0.3.1 · 제거 | 실측용 도구. 전환 대상에서 제외 |
| CompatToggle | 0.1.0 · 미설치 | 철회한 기능. 전환 대상에서 제외 |

<a id="local-diffs"></a>
## 5. 원본과 다른 설정·데이터 경로

아래 **23개 모드 30개 파일**은 같은 경로가 있는 원본과 다른 설정·데이터·번역이다. `S/`는 `SPT_Runtime/user/mods/`, `B/`는 `BepInEx/`다. 이전 33개 중 #2844 7개와 #2930 1개는 새 배포판에 같은 경로가 없어 아래 별도 보존 표로 옮겼다. #954 병합 설정 4개와 #3373 한국어 1개가 추가됐다. 기존 시험과 설치 과정에서 생성된 모든 파일을 합친 수가 아니다.

[SVM](mod-patches/svm-currency-off.md) · [ISB](mod-patches/isb-2h-spawn-plan-2026-11-18.md) · [상인 마커](mod-patches/2736-trademarker-aiotrader-flea-exception.md) · [서버 설정](mod-patches/mod-pages-tuning-2026-11-18.md)

| ID | 모드 | 파일 수 | 경로 |
|---:|---|---:|---|
| 236 | Server Value Modifier \[SVM\] | 1 | `S/[SVM] Server Value Modifier/Loader/loader.json` |
| 374 | bluehead's AIO Trader | 1 | `S/BlueheadsAIOTrader/data/assort_aio_trader.json` |
| 505 | Olympus | 1 | `S/MountOlympus/Modifiers/firearmMags.json` |
| 755 | The Blacklist - flea market enhancements | 1 | `S/platinum-theblacklist/Config/config.jsonc` |
| 954 | Borkel’s Realistic NVG | 4 | `B/plugins/BorkelRNVG/Assets/NVG/{dtnvs_green,dtnvs_white,pvs14}/config.json`<br>`B/plugins/BorkelRNVG/Assets/Thermal/t7/config.json` |
| 1025 | Painter | 1 | `S/Painter-4.0/db/assort.json` |
| 1619 | Lots of Loot Redux | 2 | `S/archangelwtf-lotsoflootredux/config.json`<br>`S/archangelwtf-lotsoflootredux/Presets/default.json` |
| 1706 | Health Per Level | 1 | `S/fryciarz7-HealthPerLevel-cs/config/config.json` |
| 2416 | Enable Labyrinth | 1 | `S/acidphantasm-enablelabyrinth/config.json` |
| 2430 | ODT's Item Info - SPT 4.0 | 1 | `S/ODT-ItemInfo-4.0/config/config.json` |
| 2485 | ISB Special Forces | 3 | `B/config/com.samc137.isbsofextras.cfg`<br>`S/ISB-SpecialForces/config.jsonc`<br>`S/ISB-SpecialForces/containment_breach_config.jsonc` |
| 2554 | Change Helmet Visor | 1 | `S/ChangeHelmetVisor/config.json` |
| 2556 | Repair Skill Extension | 1 | `S/RepairSkillExtension/buffs.jsonc` |
| 2650 | Holster Everything | 1 | `S/HolsterEverything/config.json` |
| 2657 | Cultist Circle Improvements | 2 | `S/acidphantasm-cultistcircleimprovements/config.json`<br>`S/acidphantasm-cultistcircleimprovements/Data/Crafts.json` |
| 2667 | Picture in Picture Disabler | 1 | `B/plugins/PiP-Disabler/custom_mesh_surgery_settings.json` |
| 2736 | Moe-TradeMarker | 1 | `S/Moe-TradeMarker/config.json` |
| 2949 | Realistic Insurance | 1 | `S/RealisticInsurance/config/config.json` |
| 2982 | Hideout Overhaul | 1 | `S/Arisu-sensei-HideoutOverhaul/Gamemodes/Areas/hideout-overhaul.jsonc` |
| 3024 | CaseTrader — Buy any case | 1 | `S/CaseTrader/config.json` |
| 3025 | Manimal's 1.0 Interchange Expansion Backport | 1 | `B/config/com.manimal.interchange.cfg` |
| 3232 | zezinho's Past & Present Event Selector (PPES) | 1 | `S/PastPresentEventSelector/config.json` |
| 3373 | Satellite | 1 | `S/Satellite/web/lang/ko.js` |

### 새 배포판에 같은 경로가 없는 보존 자료

변경한 33개에서 52개, 나머지에서 29개로 총 81개다. 다음 52개는 새 패키지와 같은 경로로 직접 대조할 수 없다. 기존 자료가 사라졌다는 뜻은 아니다. #2422의 추가 번역 `kr.json`은 외부 모드 기록 밖에서 별도로 관리한다.

| ID | 모드 | 수 | 자료 |
|---:|---|---:|---|
| 1479 | Raid Review | 8 | 설정, SQLite DB·WAL·SHM 및 legacy DLL 4개 |
| 2144 | Skill Distribution | 1 | `S/SkillDistribution/config/config.jsonc` |
| 2706 | ORBIT | 17 | 설정, 프리셋 목록, 구역 파일 15개 |
| 2844 | Ultimate Flea | 7 | `S/UltimateFlea/config/economy.json`<br>`S/UltimateFlea/config/events.json`<br>`S/UltimateFlea/config/levels.json`<br>`S/UltimateFlea/config/mod.json`<br>`S/UltimateFlea/config/pool.json`<br>`S/UltimateFlea/config/pricing.json`<br>`S/UltimateFlea/config/trends.json` |
| 2930 | ECOTI | 3 | `S/LennoxP90-COTI/config/`의 `config.json`, `riser-sights.json`, `scope-rings.json` |
| 3373 | Satellite | 16 | 문서 2개, 이전 지도 타일 13개, `config.jsonc` |

## 6. 조회 근거와 한계

- **5용 정보** · 12월 30일 07:27~07:30 KST [Forge API](https://sp-mod.com/developers)에서 [5.0.1](https://sp-mod.com/api/v0/mods?filter%5Bspt_version%5D=5.0.1&include=versions) 384개와 [5.0.0](https://sp-mod.com/api/v0/mods?filter%5Bspt_version%5D=5.0.0&include=versions) 409개를 전 페이지 조회했다. 합집합 451개와 설치 ID의 교집합 104개에서 개별 빌드 범위와 검증 상태를 대조했다.
- **의존성** · [버전별 요청 예시](https://sp-mod.com/api/v0/mods/dependencies?mods=3158:2.0.0,1745:6.0.0&spt_version=5.0.1)와 같이 모드 번호를 지정했다. 104개와 추가 대체 후보 29개, 4.1.6 적용판 33개의 응답을 확인했다. [상세표](audit/2026-12-29-spt-5.0.1-mods.md#deps5)와 CSV의 조회일을 참고한다.
- **제한** · 4.1.6·4.1.7 필터와 기존 404 네 건·지도 애드온 네 건을 다시 확인했다. 이후 Forge의 보충 조회와 4.1.6 전체 의존성 재조회에 HTTP 429가 발생했다. 5용 미등록 모드의 공개 최신판과 변경하지 않은 4.1.6 일반 모드 276개의 의존성은 12월 29일 자료를 유지했다. Nexus와 한국어 포팅 원 게시물의 최신판은 확인하지 못했다.
- **범위** · 공개 메타데이터·릴리스·소스와 로컬 기록을 읽었다. 새 패키지 다운로드·설치, 실사용 파일·설정 변경, 프로필 복사·이전, 서버·게임 실행, 시험, 패치 제작·빌드는 모두 보류했다.

<a id="dependencies"></a>
## 7. 5.0.1 의존성 재조회 결과

[5용 버전별 의존성 104건](audit/2026-12-29-spt-5.0.1-mods.md#deps5)에서 **Briefing은 선행 버전이 확인됐고, Discarder는 버전 미결정, 102건은 등록 없음**이다. 나머지 213건에는 동일 ID의 5용 기준판이 없다.

| 5용 빌드 상태 | 의존 버전 확인 | 의존 버전 미결정 | Forge 등록 없음 | 합계 |
|---|---:|---:|---:|---:|
| 검증 통과 | 1 | 1 | 100 | 102 |
| 검증 실패 | 0 | 0 | 2 | 2 |
| 합계 | 1 | 1 | 102 | 104 |

5.0.0만 표시된 10건은 5.0.0으로 재조회해도 모두 빈 배열이었다. **등록 없음**에도 패키지의 필수 파일, 선택 연동, 비호환이 있을 수 있다. 4.1.6용 파일로 5용 의존성을 채우지 않는다.

### 33개 업데이트에서 달라지는 의존성

4.1.6 적용판 33개 중 Forge가 선행 모드를 반환한 항목은 아래 6개다. 업데이트 전 누락됐던 #3022는 1.0.8로 조회하니 세 모드가 확인됐다. 나머지 27개는 등록 없음이다. 선행 버전은 API가 제시한 후보이며 설치본의 최소 요구 버전은 별도다.

| 코드 · 설치판 | 4.1.6 직접 연결 | 5.0.1에서의 차이 |
|---|---|---|
| A03 Briefing 1.2.1 | #3054 Quest Codex 1.12.0 | 2.0.0은 #3054 2.0.1 필수 |
| C01 ORBIT 3.6.0 | #791 SAIN 4.5.1 · #827 Waypoints 1.9.0 · #902 BigBrain 1.5.0 | [제작자 RC2](https://github.com/Chazut/ORBIT/releases/tag/4.0.0-rc2)는 BigBrain 2.0.0과 Pathing Fixes 필수, SAIN 선택 |
| C16 GF2 Skin Pack 1.2.5 | #1277 Head and Voice Selector · #2310 CommonLib | [1.4.0](https://sp-mod.com/mod/3156/gf2-skin-pack)은 둘 다 불필요. 머리·의상 ID 대조는 남음 |
| C17 Lighthouse 1.0.8 | #1426 UnityToolkit · #2310 · #2512 Content Backport | 5 기본 지도를 우선 대조. 백포트와 프리패처 자동 이식 보류 |
| C18 CS Gas 2.1.0 | #2310 · #2512 | CommonLib 4.0.0만으로 가스·방독면·투사체가 복원되지 않음 |
| C19 Prestige Perks 0.1.11 | #2540 Content Backport - Prestiges → 간접 #2310·#2512 | 기존 게임 DLL은 세 모드를 모두 필수로 선언. 5 기본 프레스티지 5·6과 전송 보존을 먼저 대조 |

### 5용 배포판에서 별도로 볼 조합

| 확인한 조합 | 5.0.1에서의 판단 |
|---|---|
| [Briefing 2.0.0](https://sp-mod.com/mod/3158/briefing) → [Quest Codex 2.0.1](https://sp-mod.com/mod/3054/quest-codex) | Forge가 반환한 버전과 [제작자 설명](https://sp-mod.com/api/v0/mod/3158/versions?filter%5Bversion%5D=2.0.0&include=dependencies)이 일치한다. Quest Codex 2.0.0으로는 레이드 중 스토리 목표 갱신과 Lightkeeper 배지 표시에 제한이 있다. |
| [Discarder 6.0.0](https://sp-mod.com/mod/1745/discarder) → [UI Fixes](https://sp-mod.com/mod/1342/ui-fixes) | [소스](https://github.com/tyfon7/Discarder/blob/v6.0.0/src/Plugin.cs)의 로드 선언은 선택이다. **기능에는 UI Fixes의 다중 선택이 필수**다. [Forge 연결 버전](https://sp-mod.com/api/v0/mod/1745/versions?filter%5Bversion%5D=6.0.0&include=dependencies)은 4.1용 6.0.0~6.0.5뿐이어서 5.0.1에서 후보가 반환되지 않았다. [7.0.2](https://sp-mod.com/mod/1342/ui-fixes)와의 실제 연동은 미확인이다. 폐기 연동은 보류한다. |
| [GF2 Skin Pack 1.4.0](https://sp-mod.com/mod/3156/gf2-skin-pack) | 제작자 설명에서 #1277 Head and Voice Selector와 #2310 CommonLib 요구를 모두 제거했다. GF2SkinPhysics는 선택이다. |
| [ShrapnelFix 5.0.0](https://sp-mod.com/mod/3118/shrapnelfix) | Forge 목록은 비어 있어도 `ManagedJson.dll`이 필요하다. 서버 모듈은 선택이며 함께 쓸 때 서버 설정 우선순위가 달라진다. |
| [Foldables 2.0.1](https://sp-mod.com/api/v0/mod/2422/versions?filter%5Bversion%5D=2.0.1) | [릴리스](https://sp-mod.com/mod/2422/foldables)는 UI Fixes 7.0.0 연동을 변경했고 [Kaan’s QoL](https://sp-mod.com/mod/3322)과의 비호환을 명시했다. 7.0.2와의 조합은 미확인이다. |
| [Better BepInEx](https://sp-mod.com/mod/3207)와 [Integrated Configuration Manager](https://sp-mod.com/mod/3095) | 제작자 설명상 공존할 수 있다. F12 화면과 게임의 Plugins 탭은 같은 설정을 다룬다. 자체 한글화가 두 화면에 모두 적용되는지는 별도다. |
| [FogSix](https://sp-mod.com/mod/3110)와 [CloudSix](https://sp-mod.com/mod/2567) | 두 제작 설명 모두 Amands Graphics와의 비호환을 명시한다. 설치된 #2521 Amands’ Sense는 다른 모드다. |
| [Magazine Check Interrupt 2.0.1](https://sp-mod.com/mod/2643/magazine-check-interrupt) | #1342의 제자리 재장전과 호환되도록 수정됐다. A07의 탄창 보존·취소 시 반환은 따로 판단한다. |
| [Bring Back Concussion 2.0.1](https://sp-mod.com/mod/2550/bring-back-concussion) | #3123 Effects Manager Framework는 권장이다. 구판 1.2.2의 아드레날린 10초 보존과 1.4.0 시험에서 발생한 음향 경로 문제를 분리해 본다. |

### AI와 봇 관련 대안

- **우선 검토할 조합**은 [BigBrain 2.0.0](https://sp-mod.com/mod/902/bigbrain)과 [Chazut의 SAIN 5.0.0-rc4](https://github.com/Chazut/SAIN/releases/tag/v5.0.0-rc4)다. 5.0.x용 파일은 BigBrain 2.0.0 이상을 요구하며 Waypoints는 불필요하고 COMET은 내장돼 있다. **정식 빌드 집계에는 넣지 않았다.**
- [ORBIT 4.0.0-rc2](https://github.com/Chazut/ORBIT/releases/tag/4.0.0-rc2)의 5.0.x용 파일에는 BigBrain 2.0.0과 [Pathing Fixes 1.0.0](https://github.com/MrFums/PathingFixes-SPT5/releases/tag/v1.0.0-spt5)이 필요하다. SAIN은 선택이다. 둘을 함께 쓸 때는 제작자가 SAIN의 탈출 동작을 끄도록 안내한다. **설정은 변경하지 않았다.** Pathing Fixes가 다른 모드의 Waypoints API를 제공하는지는 확인되지 않았다.
- [이전 비공식 묶음](https://github.com/larbeartv-spt/Claude-SPT-5.0-Mods#readme)의 SAIN 4.5.1-local은 전용 BigBrain 1.5.0·Waypoints 1.9.0을 요구한다. 위와 혼용할 수 없다. 자체 STM도 아직 4.1용이다.
- [ISB Special Forces의 4.1 소스](https://github.com/Sam-C-137/ISB-Special-Forces/blob/e108bd0083dd4528ecc6c2f4cd81907ba3ff47e9/Plugin/Plugin.cs)는 Aishi 2.0.7 이상·MoreBotsAPI·BigBrain을 필수로 선언한다. SAIN은 선택이다. SAIN 시험판으로 Aishi와 MoreBotsAPI의 공백이 해결되지는 않는다. PPES도 기존에 MoreBotsAPI와 연결돼 있다.

<a id="options"></a>
## 8. 기존 ID의 검증 통과판을 확보하지 못한 215건

[모드별 판단 근거](audit/2026-12-29-spt-5.0.1-mods.md#options)에는 5용 미등록 201건, 검증 실패 2건, 404 응답 4건, 지도 애드온 4건, 외부 배포 4건을 한 번씩 분류했다. **대체 가능성은 기능 단위**다. 모드 GUID, 프로필에 저장된 아이템·상인·과제 ID, 지도 좌표와 다른 모드가 호출하는 API는 별도다.

| 검토 방향 | 건수 | 판단 기준 |
| --- | --- | --- |
| [제작자 시험판](audit/2026-12-29-spt-5.0.1-mods.md#option-0) | 2 | SPT 5.0.x 파일과 요구 모드를 제작자 릴리스에서 확인했다. 기존 ID의 정식 검증 통과 건수에는 더하지 않았다. |
| [외부 포팅판](audit/2026-12-29-spt-5.0.1-mods.md#option-1) | 5 | 다른 저장소의 5용 파일이다. 릴리스 설명과 태그 소스가 일치하지 않거나 5.0.1 단독 검증이 부족하다. |
| [기본 기능·지도 중복 확인](audit/2026-12-29-spt-5.0.1-mods.md#option-2) | 13 | 5 기본 콘텐츠 또는 새 Satellite와 겹칠 가능성이 있다. 기존 설정·좌표·과제까지 동일하다는 뜻은 아니다. |
| [일부 기능 대체](audit/2026-12-29-spt-5.0.1-mods.md#option-3) | 51 | 목적이 비슷한 도구를 제시했다. 기존 모드 ID나 API를 요구하는 다른 모드의 의존성까지 해결하지 않는다. |
| [직접 확인한 원본으로 이식 검토](audit/2026-12-29-spt-5.0.1-mods.md#option-4) | 20 | 동봉 C# 파일이나 공개 프로젝트의 코드·선언을 직접 확인했다. 코드·자산 이용 조건과 새 API 적합성은 별도 검토가 필요하다. |
| [필요한 기능 자체 제작 검토](audit/2026-12-29-spt-5.0.1-mods.md#option-5) | 78 | 필요 동작을 좁혀 새로 구현할 수 있어 보인다. 원본 공개 여부는 별도 열로 구분했다. |
| [현 단계 보류](audit/2026-12-29-spt-5.0.1-mods.md#option-6) | 46 | 의존 모드·게임 API·원본 리소스·배포 근거 중 해소할 조건이 있다. 향후 가능성을 배제하지 않는다. |

### 자체 작업 시 우선 검토할 대상

1. **서버 규칙 이식**부터 검토할 수 있다. [Limitless](https://github.com/AlmightyTank/Limitless/blob/adf64e4b53ea6cbc3f2c2ac33c0a05920ec01592/src/Limitless.cs)의 구매 한도·재고 배율, [Slimmer Magazines](https://github.com/bushtail/slimmermagazines)의 2×2 탄창 크기, #1878의 방어판 필터처럼 변경 범위를 좁혀 결과를 대조할 수 있다. 기존 거래 한도 재적용, 컨테이너 수납, 봇 장비까지 확인해야 한다.
2. **정렬과 기록은 공개 후보 우선**이다. [StashSort](https://sp-mod.com/mod/3756/stashsort)는 고정·잠금과 분류 수납, [Inventory Auto Sorter](https://sp-mod.com/mod/3821/inventory-auto-sorter)는 태그와 필터가 강점이다. 후자는 착용 중인 리그와 가방을 비울 수 있어 기존 장비 보존이 우선이면 제외한다. [Satellite](https://sp-mod.com/mod/3373/satellite)는 웹 기록, [Raid Replay](https://github.com/euphoriaSPT/Raid-Replay/releases/tag/1.1.0)는 새 녹화의 3D 피격 분석을 맡을 수 있다. 이전 Raid Review DB 가져오기는 확인되지 않았다.
3. **자체 구현과 포팅의 경계**는 소스와 원본 자산으로 나눴다. 215건 중 205건에 원본 소스 링크 또는 동봉 코드 근거가 있다. 30건은 코드나 버전 선언을 직접 읽었고 6건은 저장소의 C# 파일 경로까지, 169건은 Forge 링크 표기까지 확인했다. 나머지 10건은 원본 소스 미확인이다. 포크와 대체 모드의 소스는 원본 집계에서 제외했다. 라이선스명만으로 수정·재배포 범위나 원본 자산 확보 여부를 단정할 수 없다.
4. **대규모 콘텐츠와 공용 API는 보류**한다. #2512 WTT Content Backport는 설치 기록상 번들 1,418개, #2478 ISB Aishi는 1,439개다. CommonLib 4.0.0이 있어도 원본 프로젝트, 새 아이템 ID와 소비 모드가 확보돼야 한다. #1426 UnityToolkit과 #2426 MoreBotsAPI는 구형 로더·패처와 사용처까지 함께 검토해야 한다.

자체 작업 규모는 **소 24건·중 94건·대 97건**이다. 대체판이 있는 항목도 직접 기능을 복원할 때의 범위로 평가했다. 개발 기간이나 성공 확률은 산정하지 않았다. [Forge 후보 51개](audit/2026-12-29-spt-5.0.1-mods.md#alternatives)와 [GitHub 후보·제외 근거](audit/2026-12-29-spt-5.0.1-mods.md#other-sources)를 따로 정리했다.

<a id="local-port"></a>
## 9. 자체 프로젝트 24종의 전환 가능성

[클라이언트 포팅 지침](https://github.com/SP-Tushonka/wiki/blob/main/modding/SPT_50_Modding/Porting_Client_Mods_41_to_50.md)과 [서버 포팅 지침](https://github.com/SP-Tushonka/wiki/blob/main/modding/SPT_50_Modding/Porting_Server_Mods_41_to_50.md)에 따라 소스와 설치 DLL의 선언을 대조했다. 아래는 **작업 전 기술 검토**다. 4절의 설치 상태는 그대로다.

- **서버**는 .NET 10 참조와 SPT 대상 범위, 서비스 등록, 바뀐 아이템·위치·퀘스트 형식을 함께 검토해야 한다. 이전 버전 선언을 둔 모드 하나가 전체 로드를 막을 수 있다. 버전 문자열만 바꿔서는 호환을 판정할 수 없다.
- **클라이언트**는 BepInEx 6와 IL2CPP의 `BasePlugin`, 새 게임 메서드와 패치 지점을 기준으로 재작성해야 한다. 게임 메서드의 기존 IL을 직접 고치는 방식은 재설계 대상이다. 다른 관리형 플러그인을 패치하는 부분은 대상 DLL별로 검토한다. 번들은 Unity 6000.5.7f1에서 원본 프로젝트로 재빌드 가능한지 확인해야 한다.
- **구분**에서 ‘필수·선택’은 현행 플러그인의 의존성 선언이다. ‘연동·비교’는 기능이 맞물리는 지점이다. 외부 모드 이름이 없으면 SPT·EFT 자체 API 위주로 조사했다. 앱과 공용 모듈은 해당 프로젝트에 포함했다.

| 프로젝트 | [단계·우선순위](#workflow5) | 4.1 의존성 또는 연동 | 5.0.1 자체 작업 판단과 확인 기준 |
|---|---|---|---|
| [SptTeamManager](../src/SptTeamManager/AGENTS.md) | 4A P1 → 4B 연동 | 본체 필수 #902 BigBrain, 선택 #791 SAIN·#1775 Menu Overhaul. [별도 애드온](../src/SptTeamManager/addon/SAINAddonPlugin.cs)은 본체·SAIN·BigBrain 필수 | 대규모 이식. 2.0 뇌 등록과 팀원 고용·장비·사망 정산부터 검증. 본체 단독 동작 이후 SAIN RC4 연결을 따로 검증. 애드온은 별도 설치 수에 포함하지 않음 |
| AirdropCaller | 5A P2 | 자체 앱 ↔ 서버 ↔ 게임 플러그인 | 양쪽 이식. 호출 서명·좌표·물품 ID·투하 완료를 한 요청에서 확인 |
| [PrestigeStashRelax](../src/PrestigeStashRelax.Plugin/Plugin.cs) | 7A P0 | 서버 창고 규칙과 게임의 드래그 검사 | 게임의 `IsEmpty` 호출을 바꾸는 패치 재설계. 이동·클릭·프레스티지 후 잔존품 대조 |
| [SptKoreanConfig](../src/SptKoreanConfig/DllStringPatch.cs) | 2A P1 | 필수 ConfigurationManager. 선택 #791·#3207·#2735·#3125·#1265·#3317·#3326 | A01의 단축키와 사전 12개에 보완한 33개 항목을 포함해 기본 F12 메뉴부터 이식. UI·[SAIN](../src/SptKoreanConfig/SainPatch.cs)·외부 DLL 문자열 패치는 모드별 재검토. 없는 모드의 번역은 건너뛰기 |
| [DynamicMapsFactionMarkers](../src/DynamicMapsFactionMarkers/Plugin.cs) | 2B P1 | 필수 #1431 Dynamic Maps. ISB 역할과 연동 | 1.4.1의 마커 생성·역할 33개와 한국어 토글을 대조. ISB가 없어도 기본 진영 표식을 표시하는 범위부터 이식 |
| GogglesWheel | 5A P2 | 장비 입력. #1342 UI Fixes·#2930 ECOTI와 비교 | 휠 입력과 착용 슬롯 접근 재작성. 야시경·열상 동시 토글 방지 |
| GridWindowScroll | 2B P2 | 게임 격자 창·Harmony | 창 이벤트와 저장 크기 복구 이식. 해상도 전환·창 재개방 확인 |
| [IcebreakerOffMapGuard](../src/IcebreakerOffMapGuard/IcebreakerOffMapGuardPlugin.cs) | 6B P3 · 재현 시 | 선택 #2866 백포트 | 보류. 5 기본 맵에서 경계 이탈 문제가 재현될 때만 새 좌표로 제작 |
| [TraderListView](../src/TraderListView/Plugin.cs) | 3B P2 | 선택 #2824 Trader Search·#2834 Ultimate Trader Assort Editor | 5용 Trader Search와 검색 중복을 분리하고 #2834의 가격 저장은 제외. 목록·구매·정렬을 새 UI로 이식 |
| ProfilePorter | 0 P0 조사 → 7A 판정 | 자체 앱 ↔ 서버, 프로필·우편 | 대규모 이식. 새 아이템 ID·위치·부모 관계·첨부품 중복 검증 필요. 기존 프로필 직접 이전은 보류 |
| HelmetSlotUnion | 3B P1 | 서버 아이템 슬롯·충돌 목록 | 제한적 이식 가능. 새 헬멧과 부착물 양방향 호환표 검증 |
| SlotCategoryRelax | 3B P1 | 슬롯·약실·STM 편집기 연동 | 서버 규칙 이식 가능. 편집기와 실제 장착 결과 일치 확인 |
| SlotFilterSweep | 3B P1 · 검사 우선 | 아이템 참조, 위 두 모드 적용 순서 | 검사 전용 기능 먼저 이식. 원본 대비 허용·금지 항목이 맞을 때만 변경 기능 검토 |
| StackUnify | 1B P0 | #236 SVM 프리셋과 비교 | 서버 규칙 이식 가능. 우선순위를 하나로 정하고 분할·재접속 검증 |
| ScavRaidWaves | 4C P2 | 서버 맵·봇 웨이브 | 신규 맵 키와 PMC 역할명, 시간대·최대 수를 새 형식에 맞춰 이식 |
| ZombieMapInfection | 4C P2 | #3232 PPES 연동, 감염률 데이터 | PPES가 없는 기본 이벤트 경로부터 검토. 지도가 바뀌어도 감염률 누적이 없는지 확인 |
| PrestigeTransferKeep | 7A P0 · 조건부 | #3332 Prestige Perks 전송 처리, #2540 백포트 연계 | 보류. 기본 프레스티지 보상과 중복 지급 여부, 전송 기능의 잔존 여부부터 확인 |
| SptKoreanLocale | 2A P1 → 6B 보완 | 외부 모드별 번역 사전 22개 | 텍스트 재사용 가능. 퀘스트별 `Localization`이 전역 키보다 우선하는 경우와 새 아이템 키 대조 |
| ModCardKorean | 2B P2 | 서버 웹 UI·ServerWebUiKorean | 화면 구조·문구 삽입 위치 변경 확인. 기본 언어 파일로 표현 가능한 항목 우선 |
| WebConfigBridge | 6B P3 · 사용처 한정 | 서버 웹 경로·설정 모델 | 남아 있는 연동 대상 선별 후 경로·인증·저장 방식 재검토 |
| [PluginLocales](../src/PluginLocales/manifest.json) | 5A P2 → 6B 보완 | #2485·#2924·#3029·#2698·#2500의 파일 | #3029 ImpactCue 5용부터 번역 키·경로 대조 가능. 다른 네 모드의 원본 파일은 대응판 확인까지 보류 |
| ServerWebKorean | 2A P2 | 서버 웹 언어 리소스 | 기존 230개 키에서 동일 키만 재사용하고 누락·서식 변수 검증 |
| AirdropProbe | 제외 · 제거됨 | 계측용 게임 플러그인, 제거됨 | 전환 제외. 별도 계측 수요가 생길 때만 재작성 검토 |
| CompatToggle | 제외 · 미설치 | 패치 토글, 미설치 | 철회 상태 유지. 우선 이식 대상에서 제외 |

향후 별도 지시가 있으면 **기본 5.0.1의 중복 기능 확인 → 서버 규칙·번역 → 공유 라이브러리와 UI → STM 본체 → AI 시험판과 추가 콘텐츠** 순서로 검증하는 편이 적절하다. 검증 기준은 깨끗한 별도 환경에서의 서버 로드, 클라이언트 오류, 레이드 진입·종료, 재접속 후 장비 및 보상 보존이다. 이 절차는 실행하지 않았다.

<a id="selection5"></a>
## 10. 5.0.1에서 현재 구성을 최대한 유지하는 선정안

**권장 기준은 4.1.6 실사용본 보존이다.** 5.0.1은 별도 환경에서 새 프로필로 기능을 맞춰 볼 대상으로 잡았다. 4.1.6 안에서의 갱신은 [별도 보고서](UPDATE-CHECK-4.1.6-2026-12-29.md)에서만 다룬다. 두 계획은 독립적이다. 미반영 15개까지 먼저 올릴 필요는 없다.

제작자 배포판, 이미 쓰는 다른 모드의 기능, 추가 대체판, 필요한 부분의 자체 이식 순으로 검토했다. **기존 장비·과제·상인·팀원 데이터 보존을 우선**했다. 아래 우선순위는 사용자가 지정한 순서가 없는 부분에 대한 제안이다. 설치·제작과 실행 시험은 계속 보류한다.

| 대상 | 우선 결정 | 남은 확인 |
|---|---|---|
| 기존 ID 검증 통과 102건 | 100건은 같은 ID의 5용 파일부터 확인. #1300은 #1283의 내장 기능으로 대체. #1745는 다중 선택 연동 확인까지 조건부 | 100건도 조합별 동작은 미확인이다. 102건의 일괄 설치는 보류한다. |
| 그 외 215건 | [모드별 선정안](audit/2026-12-29-spt-5.0.1-mods.md#options)과 [317행 CSV](audit/2026-12-29-spt-5.0.1-mods.csv)에 각 ID의 단계·선택·보존 조건을 기록 | 8절은 기술적 가능성 분류다. 실제 우선안에서는 예를 들어 #3011의 외부 포크보다 #3228을 먼저 검토한다. |
| Forge 대체 후보 51개 | 현재 구성에 이미 있는 22개를 재사용하고 목록 밖 18개를 기능별로 선정했다. 11개는 후순위 | 18개에는 오프라인 도구와 선택 시험 항목이 포함된다. [버전·빌드·의존성](audit/2026-12-29-spt-5.0.1-mods.md#alternatives) 확인 후 필요한 것만 비교한다. |
| 자체 프로젝트 24종 | 9절의 단계별 순서대로 설치 20종과 번역 2종을 검토. 제거·미설치 2종 제외 | 기존 코드를 읽은 결과에 따른 작업안이다. 호환 빌드나 신규 구현을 만든 상태는 아니다. |

### 기존 구성 안에서 먼저 해결할 기능

| 기능 | 우선 선정 | 대체 범위와 남는 문제 |
|---|---|---|
| F12·설정 | #3207 Better BepInEx → #3095 Integrated Configuration Manager → 자체 SptKoreanConfig | F12와 Plugins 탭을 나눠 검증한다. #2931의 배율 조절과 한국어 검색을 따로 확인한다. |
| 무기 제작 | #1283 Trader Modding 중심. #2648 AllGoodsTrader는 조달 보조 | #1300은 내장 기능, #2646·#2966·#3128은 부분 대체다. 기존 프리셋·전용 상인 ID를 자동으로 바꾸지 않는다. |
| 상인·거래소 | #2844 Ultimate Flea → #2207 Fast Sell → #1089 상인 목록 스크롤과 자체 TraderListView | #755·#3200·#2407·#2694의 편의 기능부터 확인한다. #2648은 #374·#1554·#3024의 품목 공급만 보완한다. 기존 판매 제한 예외는 아래 기준을 따른다. |
| 지도·기록 | #1431 Dynamic Maps → 자체 세력 마커. #3373 Satellite와 #3787 Raid Replay는 기록 방식별로 분리 | #3097·#1265·#1479와 지도 애드온 4개의 공백을 일부 채운다. 기존 SQLite 기록, 물리적 은닉처 효과, 백포트 좌표는 별도 보존한다. |
| 과제·정보 | #3054 Quest Codex → #3158 Briefing, #1140 Quest Tracker. 탄약 #3006·방어구 #3106 | #2909·#3155·#167·#2586·#1262·#2934를 부분 대체한다. 고정 순서와 맞춤 표시 양식은 남는다. |
| 장비·전투 | #2554 Change Helmet Visor, #2930 ECOTI → 자체 GogglesWheel. #1274 치료 취소·#3103 수납장·#2383 스킬 | #2531·#954·#2969·#2069·#2144의 일부 기능만 충족한다. 광학·모든 소모 동작·검색 시간·스킬 배분은 따로 비교한다. |
| 기타 편의 | #1873 봇 이름, #236 SVM의 아이템 규칙, #2567 구름·#3110 안개, #1617 지급 UI | #3064·#2906·#2734·#3317의 범위를 제한한다. 야간 텍스처와 훈련 메뉴는 남으며 지급 기능은 분리 시험한다. |

### 추가 Forge 후보 29개의 채택 기준

숫자 단계가 있는 18개는 해당 기능에 한해 먼저 비교할 대상이다. 같은 대상을 여러 행에서 참조해도 한 번만 센다. 후순위 11개는 현행 기능의 공백이 확인될 때만 다시 검토한다.

| 단계 | 추가 후보 · 버전 | 대응할 설치 ID | 선정 이유 또는 뒤로 미룬 이유 |
| --- | --- | --- | --- |
| 1A | [#3568 SPT Data Diff 0.7.1](https://sp-mod.com/mod/3568/spt-data-diff) | #3009 | 게임 외부의 데이터 비교 도구. 실시간 탐색·레이드 보조는 별도 |
| 2B | [#3384 Stat Index 1.1.0](https://sp-mod.com/mod/3384/stat-index) | #1888 · #2430 | 열쇠·품목 정보 위주. #3006 탄약·#3106 방어구와 중복 표시 해소 |
| 2B | [#3756 StashSort 0.3.0](https://sp-mod.com/mod/3756/stashsort) | #2924 | 고정·잠금 유지와 자동 수납 우선. #1342 빠른 이동과 StackUnify의 병합 결과 확인 |
| 2B | [#3593 Lightweight Quest Checkmarks 2.0.0](https://sp-mod.com/mod/3593/lightweight-quest-checkmarks) | #2430 · #3071 · #3082 | 과제·은신처 아이템 표지 담당. #3007과 표식 중첩·제출 상태 확인 |
| 2B | [#3821 Inventory Auto Sorter 0.4.0](https://sp-mod.com/mod/3821/inventory-auto-sorter) | #2960 | @ 태그가 필요할 때 #3756과 택일. 착용 가방·리그 비우기와 잠금 예외 주의 |
| 3A | [#3228 Price Index 1.4.0](https://sp-mod.com/mod/3228/price-index) | #3011 | 가격 열람. #3177 없이 #2844의 실거래가·수수료와 대조 |
| 3B | [#1537 sgtlaggy's Quest Tweaks 4.11.1](https://sp-mod.com/mod/1537/sgtlaggys-quest-tweaks) | #1538 | Ref의 일반 과제 조건만 비교. 전용 Arena 과제와 보상은 추가 설계 |
| 3B | [#2088 Geko's Better Progression 3.1.1](https://sp-mod.com/mod/2088/gekos-better-progression) | #2652 | 기존 XP·과제 보상을 비교한 뒤 차이가 작을 때만 채택 |
| 3B | [#2915 Hideout Craft Modifier - HCM 2.0.0](https://sp-mod.com/mod/2915/hideout-craft-modifier-hcm) | #2982 | 제작식 조정만 이관. 기존 은신처 확장 전체는 별도 |
| 3B | [#3713 Goob's Gunsmith Guide 1.1.5](https://sp-mod.com/mod/3713/goobs-gunsmith-guide) | #3124 | 서버 필수·클라이언트 선택. 교환 부품 안내 우편과 삭제한 빌드의 자동 복원 주의. 상인·보상은 별도 |
| 5A | [#3787 Raid Replay 1.1.0](https://sp-mod.com/mod/3787/raid-replay) | #1479 · #3072 | 신규 녹화의 3D 피격 분석. 기존 SQLite와 보관 한도 30은 따로 보존 |
| 5A | [#2196 Better Arm Stamina 2.0.0](https://sp-mod.com/mod/2196/better-arm-stamina) | #2608 | 팔 피로만 대체. 이동·무게 회복 수치는 보존 여부 확인 |
| 5A | [#3543 Live Gear Preview 1.5.0](https://sp-mod.com/mod/3543/live-gear-preview) | #2206 | 장비 화면의 3D 미리보기만 대체. 아이템별 촬영 조작은 남음 |
| 5A | [#3561 Loadout Check 2.1.1](https://sp-mod.com/mod/3561/loadout-check) | #3160 | 의약품 표식과 F7 토글. 기존 F7 메뉴 중복과 출격 장비 누락 검사는 별도 |
| 5A | [#3604 After Raid Bullet Stats 2.0.0](https://sp-mod.com/mod/3604/after-raid-bullet-stats) | #3072 | 사격 결과를 #3373 기록과 함께 대조. 실시간 전투 로그는 남음 |
| 5B | [#2053 Unlock All Hideout Customization 2.2.0](https://sp-mod.com/mod/2053/unlock-all-hideout-customization) | #3326 | 꾸미기 개방만 비교. 실내 배치와 #3353 의존 API는 남음 |
| 5B | [#3633 Dad Gamer Mode 5.0.21](https://sp-mod.com/mod/3633/dad-gamer-mode) | #1117 · #3108 | 피해·자원 설정을 각각 비교. 추가된 무한 의료품 기능은 기존 소비 규칙과 분리 |
| 5B | [#3657 UI Cleanup 1.1.1](https://sp-mod.com/mod/3657/ui-cleanup) | #1775 | 버튼·워터마크 정리 위주. 메뉴와 배경 전체 복원은 별도 |
| 후순위 | [#1811 Clean Face Shields 2.0.0](https://sp-mod.com/mod/1811/clean-face-shields) | #2554 | 같은 ID에서 NoMask를 제공한다. 바이저 흐림 완화만 필요할 때 재검토 |
| 후순위 | [#3492 CaseFlow 2.0.0](https://sp-mod.com/mod/3492/caseflow-quick-stack-to-cases) | #2960 | 케이스 빠른 이동 전용. 분류 도구와 중복 적용 보류 |
| 후순위 | [#3682 Smart Sort 1.3.0](https://sp-mod.com/mod/3682/smart-sort) | #2924 | 자동 수납 없이 단순 정렬만 필요할 때 비교 |
| 후순위 | [#3632 Vitalis HUD 2.1.0](https://sp-mod.com/mod/3632/vitalis-hud) | 한국어 HUD · #3355 | 체력·스태미나·장비 내구도 표시. 부위별 방어력 합계와 전체 한국어 HUD는 미대체 |
| 후순위 | [#1867 QCAdjustments 5.1.3](https://sp-mod.com/mod/1867/qcadjustments) | — | 건스미스 과제 자체를 바꾸지 않도록 #1537·#3713부터 검증 |
| 후순위 | [#2978 UnlockAllBackgrounds 2.0.0](https://sp-mod.com/mod/2978/unlockallbackgrounds) | — | 배경 일괄 해제는 원래 메뉴 배치 복원과 다름 |
| 후순위 | [#3177 Better Flea 3.0.1](https://sp-mod.com/mod/3177/better-flea) | — | #2844를 경제 기준으로 유지. 두 가격 산식과 매물 조정을 겹치지 않음 |
| 후순위 | [#3274 WaermebildVisier (Thermal Through Scopes) 2.0.0](https://sp-mod.com/mod/3274/waermebildvisier-thermal-through-scopes) | — | #2930과 고배율 조준경의 열상 처리 중복 가능 |
| 후순위 | [#3291 GPNVG18Thermal (GPNVG-18 Thermal Goggles) 2.0.0](https://sp-mod.com/mod/3291/gpnvg18thermal-gpnvg-18-thermal-goggles) | — | 새 장비의 품목 추가보다 기존 #2930과 고글 전환을 먼저 확인 |
| 후순위 | [#3323 EVEN MORE Bot Names 1.1.0](https://sp-mod.com/mod/3323/even-more-bot-names) | — | 기존 #1873으로 이름 다양성부터 확인. 이름 공급원 이중 적용 방지 |
| 후순위 | [#3507 Catalogue 2.2.0](https://sp-mod.com/mod/3507/catalogue) | — | #1617과 지급 창이 중복됨. 별도 해금·목록 체계는 후순위 |

### Forge 외부 후보와 포크

- **AI 경로**는 [Chazut SAIN RC4](https://github.com/Chazut/SAIN/releases/tag/v5.0.0-rc4), [Pathing Fixes 1.0.0](https://github.com/MrFums/PathingFixes-SPT5/releases/tag/v1.0.0-spt5), [ORBIT RC2](https://github.com/Chazut/ORBIT/releases/tag/4.0.0-rc2)다. 5용 파일만 후보로 삼는다. 셋을 하나의 필수 묶음으로 취급하지 않는다. 시험판이 불안정하면 STM 본체 단독 또는 기본 AI에서 멈춘다.
- **분리 시험**은 [Raid HUD와 Black Division Patrols](https://github.com/larbeartv-spt/Claude-SPT-5.0-Mods/releases/tag/all-zips-2026-12-26), [Backdoor Bandit](https://github.com/waited33/Porting-SPT-BackdoorBandit/releases/tag/5.0.1)이다. 각각 화면 표시, 일부 순찰, 문 파괴만 평가한다. HUD는 기존 한국어판을 보존하고, 순찰은 ISB 의존성 충족 건수에 넣지 않는다.
- [포크별 근거](audit/2026-12-29-spt-5.0.1-mods.md#other-sources)에 따라 Easy Mounting·Fast Grenade Throw·Trader Restock Refresh는 배포 파일과 소스가 맞는지 확인될 때까지 제외한다. HUD·Kmy 조합도 같은 이유로 미룬다. Show Me The Money는 Price Index의 실제 표시값이 맞지 않을 때만 재검토한다.

<a id="workflow5"></a>
## 11. 의존성에 따른 작업 순서와 자체 제작 우선순위

**P0**는 원본·데이터 보호와 공통 기반, **P1**은 핵심 플레이 복원과 여러 모드가 공유하는 기능, **P2**는 개별 기능 보완, **P3**는 시각 효과·선택 기능이다. 우선순위는 중요도이고 단계는 선행 조건을 반영한 실제 검토 순서다. 같은 단계에서는 앞쪽 의존 모드를 먼저 확인한다. P0라도 프로필에 쓰는 기능은 7A까지 실행하지 않는 계획이다.

[단계별 모드표](audit/2026-12-29-spt-5.0.1-mods.md#deps5)와 [CSV](audit/2026-12-29-spt-5.0.1-mods.csv)에서 **5.0.1 작업 단계 → 복원 우선순위 → 우선 처리 방식**으로 정렬하면 된다. 표의 순서는 시험과 개발의 순서다. 게임 내부 로더의 강제 정렬이나 아래 모든 모듈 간의 필수 의존성을 의미하지 않는다.

| 단계 | 먼저 확인할 것 → 후속 작업 | 다음 단계로 넘어가는 기준 |
|---|---|---|
| 0 · 보존 | 33개 반영 후 4.1.6·프로필·설정·번역·이력 DB 보존 계획 수립. 87개 결속 표시와 미확인 항목, 표시가 없는 C08·C16·C19의 상인·품목·과제·팀원 ID 목록 대조 | 되돌릴 원본과 비교 기준 확보. 미해결 ID는 별도 목록으로 남기고 기존 프로필 사용 보류 |
| 1A · 기반 | 별도 5.0.1 기본판·새 프로필 → 기본 맵·프레스티지·콘텐츠 중복 확인 → #902와 #2310을 각각 시험. #3123·#2879·#3083·#1950은 사용처별로 추가 | 서버와 게임이 기본 상태로 기동하고 신규 레이드 종료·저장이 됨. 구형 백포트·프리패처 제외 |
| 1B · 스택 | #236 신규 프리셋 → #2480 기능을 StackUnify에서 한 번만 적용 → 서버와 게임 표시 대조 | 스택 분할·병합·재접속 뒤 총량 보존. 규칙 적용 뒤 게임이 받은 한도까지 확인 |
| 2A · 기본 UI | F12 → #3207·#3095 → SptKoreanConfig. #1342, #3054, #1431, #3373은 독립 확인. 기본 한국어 사전과 웹 언어 키 대조 | 각 설정이 저장되고 화면 전환·지도 로드·한글 키가 정상. 실패한 UI에 의존하는 기능만 대기 |
| 2B · 연동 UI | #3054 → #3158, #1431 → 자체 마커, #1342 → #1745 기능 시험. #1283 단독 → #3713 연동은 3B. #3756 또는 #3821 단독 | 과제 진행률·표식과 조립 비용 일치. 정렬 후 잠금 칸·수량 보존. 폐기 연동 실패 시 #1745 제외 |
| 3A · 경제 | #2844의 기존 가격·잠금 규칙 복원 → #3228 표시 확인. #2648 판매 목록과 #2383 스킬, #1619 전리품을 독립 비교 | 미승인 재판매 예외 없음. 동일 물품의 매입·판매·수수료가 맞고 기존 레벨·난이도 기준 유지 |
| 3B · 서버·슬롯 | 아이템 표 확정 → HelmetSlotUnion → SlotCategoryRelax → SlotFilterSweep 검사 전용 → 장비·상인 규칙 검토. 검사 결과 확인 전 자동 수정 보류 | 슬롯·약실·탄창·상인 구매·재접속 검증. 이후 콘텐츠를 추가하면 해당 품목에 대해 1B·3B 반복 |
| 4A · STM | #902 2.0.0과 3B 장비 기준 → STM 서버·본체와 기본 팀원 전투. 원본 PIT와 별도 SAIN 애드온은 제외 | 고용 → 장비 이동 → 사망·탈출 → 우편·창고·재접속까지 팀원과 장비 수량 일치 |
| 4B · 전투 | 4A 결과 보존 → SAIN RC4 단독 연동 → 선택 STM SAIN 애드온. 별개로 Pathing Fixes 동작 확인 | 기본 봇·팀원 역할 분리. 독립 COMET 중복 없음. 애드온 실패 시 본체 기능 유지 |
| 4C · 이동·이벤트 | #902 + Pathing Fixes → ORBIT RC2. SAIN 동시 사용 시 탈출은 ORBIT만 담당. 이후 ScavRaidWaves와 감염률을 각각 확인 | 경로·봇 휴면·탈출 중복, 웨이브와 감염률 누적 없음. SAIN 실패만으로 ORBIT를 필수 보류하지 않음 |
| 5A·5B · 편의 | 입력·장비·전투 화면을 기능별 추가 → 한국어 파일 재대조 → 그래픽·선택 HUD는 마지막에 한 개씩 비교 | 같은 장비·맵에서 입력 중복·UI 잔상·프레임·메모리 확인. 실패한 효과만 제외 |
| 6A · 공용 API | 1A 중복 조사로 남은 소비처만 대상으로 #2426·#1426 이식 필요성 검토. #2310 기반 품목·번들 매핑 → #2478 검토 | API 호출과 원본 자산 확보, 최소 샘플의 로드 확인. 막힌 기능은 6B의 해당 분기만 중지 |
| 6B · 콘텐츠 | #2478 + #2426 + #902 → #2485. #1025 → #1125, #1263 → #2195 등은 별도 분기. 상인·장비 → 관련 과제·보상 → 번역 | 저장된 품목·상인·과제 ID 대응, 1B·3B 및 레이드 재시험. 실내 개방만으로 #3353 진행 불가 |
| 7A · 전송 | 신규 시험 프로필에서 먼저 검증 → 대응 관계가 모두 확인된 복제본에서만 ProfilePorter·프레스티지 전송 여부 판단 | 누락 ID·중복 지급·기존 수량 손실이 하나라도 있으면 이전 보류. 기존 4.1.6을 유지하고 새 프로필 경로만 검토 |

<a id="patch-priority"></a>
### 업데이트 이후 달라진 자체 패치 우선순위

**P0부터 조사하고, 실제 기록을 바꾸는 기능은 마지막에 판단한다.** 아래 우선순위는 보존 위험과 선행 모드 유무에 따른 제안이다. [기존판 4개의 4.1.6 후속 순서](UPDATE-CHECK-4.1.6-2026-12-29.md#held416)는 그대로 둔다.

| 우선순위 | 현재 기준과 남은 기능 | 자체 작업을 줄이거나 미룰 조건 |
|---|---|---|
| P0 · 보존 | C19 0.1.11의 전송품·코인·가격표, B09 1.11.0의 DB, C08 1.2.0의 배치, C16 1.2.5의 의상·머리 ID, C06 스킬 배분을 ProfilePorter의 읽기 전용 비교 대상으로 우선 분류 | 식별자가 맞지 않으면 이전 보류. 기본 프레스티지에 전송품 변환이 없으면 PrestigeTransferKeep은 이식하지 않는다. 퍽 복원은 별도 P1 |
| P1 · 공통 기능 | A01·A02의 F12·다중 선택과 번역 → B04 본체 1.4.1의 한국어 세력 마커 → 슬롯 규칙·STM 본체 순 | #3097·#3040 지도 전체를 먼저 만들지 않는다. [Extended 2.5.3test](https://github.com/BLACKHAWKMODS/DynamicMaps-Extended/releases/tag/2.5.3test)는 4.1용이다. STM의 SAIN 연동은 본체와 분리 |
| P1 · 공개 대안 우선 | B09·B10 기록은 Satellite와 Raid Replay, 창고는 #3756 또는 #3821, C06은 #2383의 저장 범위부터 대조 | 별도 녹화기·정렬기 개발은 후순위. 기존 DB 조회와 배분 포인트의 실제 공백만 남긴다. C04의 내장 #1300도 중복 제작 제외 |
| P2 · 개별 기능 | C13은 건강 화면의 **부위별 방어력 합계** 표시만 분리. B02는 음향과 아드레날린 10초, A07은 장전 취소 시 탄창 반환, B08은 고유 상품 식별만 검토 | [Armor Expert](https://sp-mod.com/mod/3106/armor-expert)는 장비 검사 정보다. B08의 #3024도 5용 미등록이므로 4.1용 가격표를 이식하지 않는다. 시험 가격 +1루블은 제외 |
| P3·보류 | C11·C12 그래픽 설정, C14 고양이, C15 전용 맵. C18 가스는 P2지만 콘텐츠 확보 전 보류 | 원본 에셋·5용 API가 없는 항목은 뒤로 둔다. #2554는 5용을 먼저 검토하고 C10은 광학 설정 4개만 별도 대조 |

### 전체 구성의 자체 작업 순서

| 우선순위 | 작업 순서 | 범위를 줄이는 기준 |
|---|---|---|
| P0 | ProfilePorter의 읽기 전용 ID 대조 설계 → StackUnify의 최종값 확인 → PrestigeStashRelax·PrestigeTransferKeep의 보존 조건 정의 | 프레스티지 5·6 기본 보상과 #3332 변경점부터 분리한다. 7A 전에는 변경·지급 기능을 사용하지 않는다. |
| P1 · 소스 이식 | #2524 제한 규칙 → #2687 SICC·#2373 탄창 → #922 모자·#1878 방어판 → #2175 구매 한도. 각 변경은 독립 비교 | #236이나 기본 기능에 동일한 동작이 있으면 중복 이식하지 않는다. #2373을 #2792로 대체하면 탄창 크기 대상이 달라진다. |
| P1 · 자체 연동 | 한국어 기본 사전·F12 → 세력 마커 → 슬롯 3종 → STM 본체. #2736은 실제 재판매 제한과 예외 ID가 확인된 범위만 구현 | #374가 없으면 예외는 비워 둔다. #3332 전체 퍽 구현은 원본 보상과 전송 보호를 검토한 후 결정한다. |
| P1 · 선행 조사 | #2426 봇 등록, #1426 패처 사용처, #2478 자산, #3232 이벤트 의존성을 먼저 조사 | 중요도가 높아도 원본·계약이 빠진 경우 개발을 보류한다. #2485용 원본이 확보되지 않아도 기본 STM은 분리 유지한다. |
| P2 | 거래 화면·GogglesWheel·AirdropCaller·웨이브·감염률 → #2434·#3019·#3171·#1527 등 서버 규칙 → PortableTraders·Quick Trader Load Times | 선행 모드의 실제 부족분만 보완한다. #1090은 예광 색상에 외부 API가 여전히 필요할 때만, #1277은 #3156 외의 소비처가 있을 때만 검토한다. |
| P3 | 배경·그래픽·메뉴·장식, 자산이 필요한 일부 복원, 사용처가 남은 웹 연동 | 기존 화면이나 기본판으로 충족되면 종료한다. 구형 백포트 경계 문제는 재현될 때만 다룬다. |

### 기존 설정을 유지했는지 판단할 기준

- **창고와 화폐** · [화폐 설정 기록](mod-patches/svm-currency-off.md)과 [StackUnify 동작](../src/StackUnify/README.md)에 따라 루블·달러·유로 5천만, GP 5천, 물물교환품 999를 우선 비교한다. 현재 BarterItemsStacks가 맡는 이 규칙을 5용 StackUnify에 통합하는 방안이다. 이전 저장 스택을 담을 수 없는 경우 한도를 줄이지 않는다. 서버와 클라이언트가 받은 값 모두 확인한다.
- **경제와 전리품** · [설정 조정 기록](mod-patches/mod-pages-tuning-2026-11-18.md)의 Ultimate Flea 잠금 꺼짐과 수요 0.04·탄력성 0.4·가격 하한 0.8·상한 2.5, Lots of Loot의 맵별 값과 Static 1.5·MarkedRoom 2·RefRoom 1을 대조한다. [AIOTrader 단독 예외](mod-patches/2736-trademarker-aiotrader-flea-exception.md)를 종합 상인 전체로 확대하지 않는다.
- **AI·팀원·이벤트** · ORBIT 배회 50%, PMC·플레이어 스캐브 탈출 남은 시간 40~70%·50~90%, [ISB 2시간 레이드 기준 분대 4~5개](mod-patches/isb-2h-spawn-plan-2026-11-18.md), 세관·인터체인지 감염률 각각 50을 기준으로 삼는다. 새 버전의 설정 의미가 달라진 항목은 동작을 비교한다. 기존 프리셋을 그대로 복사하지 않는다.
- **저장과 프레스티지** · [전송품이 코인으로 바뀐 사례](fixes/2026-11-16-prestige-perks-eats-transfer.md)를 회귀 시험에 포함한다. 장비·탄약·부착물·팀원·우편·보상 합계와 상인·과제 상태를 저장 전후로 맞춘다. 기능 대체만으로 기존 ID를 자동 치환하지 않는다.

**현재 진행 범위는 문서화까지다.** 별도 설치, 프로필 복제·이전, 업데이트, 설정 변경, 코드 작성·빌드 및 실행 시험은 모두 보류했다.
