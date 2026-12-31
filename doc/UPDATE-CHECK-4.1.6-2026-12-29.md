# SPT 4.1.6 유지용 모드 업데이트 검토

**2026-12-29 KST · EFT 0.16.9.5.40743 · SPT 4.1.6 유지 · 12월 30일 실사용 33개 반영**

**[기존판 4개 유지 사유와 해결안](#held416)** · [상인 편집](#held-b08) · [방어구 표시](#held-c13) · [뇌진탕](#held-b02) · [지도 확장](#held-b04)

[실행 기록과 37개 배포본 비교](audit/2026-12-29-spt-4.1.6-run.md) · 기준 백업·시험본 SHA-256 일치 · 배포본 37/37개 확보

**12월 31일** · 배포본·해제본·복귀점은 [Google Drive에 보관](PROCEDURE.md#drive-backup)하고 로컬 사본을 정리했다. [복원 방법](PROCEDURE.md#drive-restore) · [인수인계](HANDOVER-2026-12-30.md#drive-handover) · 시험·제작 보류 유지

**[13단계 작업 순서](#workflow37) · [공통 검증 6개](#checks37) · [37개 모드별 체크리스트](#tasks37) · [최종 확인](#finish37)**

[37개 충돌·시험 기준](#risk37) · [설정·한글화](#settings37) · [백업 절차](#backup37) · [롤백 절차](#rollback37)

[317개 전체 비교 CSV](audit/2026-12-29-spt-4.1.6-mods.csv) · [상향 48건의 검토 결과](#order416) · [버전 역전·판단 유보](#exceptions416) · [33개 반영 후 5.0.1 대응표](audit/2026-12-29-spt-5.0.1-mods.md#live33) · [5.0.1 전환안](UPDATE-CHECK-2026-12-29.md#selection5) · [설치 기록](INSTALLED-MODS.md)

[SPT 4.1.6](https://github.com/SP-Tushonka/build/releases/tag/4.1.6)과 **기존 구성을 유지**하는 조건이다. 4.1.7 전용 파일, 5용 파일, 다른 배포자의 포크와 시험판은 정규 상향 후보에서 제외했다. 4.1.6용 Forge 빌드가 더 높은 번호인 **48건 중 검증 통과는 44건**이다. 이 가운데 선행 조건이 풀리지 않은 5건과 중복·변경 실익이 낮은 2건을 빼고 **37건을 시험 후보**로 골랐다. [실사용 처리표](audit/2026-12-30-live.md)와 [최신 인계](HANDOVER-2026-12-30.md)에 12월 30일 결과를 정리했다.

> **설치 전 37건 추가 점검** · F12 설정 30개의 현재 키 1,573개는 모두 설치된 사전과 대응한다. 새 버전에서는 키·설정·메뉴가 달라질 수 있다. 특히 C03 설정 덮어쓰기, C04 툴팁 중복, C08 배치 이전, C12 설정 초기화, C19 전송품 처리는 후속 시험 대상이다.

| 설치 기록과 비교 | 건수 | 처리 방향 |
|---|---:|---|
| 상향 · A~C | 37 | A 8건·B 10건·C 19건을 13단계에 배치. 단계 단위로 시험, 문제 시 개별 분리 |
| 상향 · D~F | 11 | 중복·실익 재검토 2건, 선행 조건 보류 5건, 검증 실패 4건 |
| 동일 | 246 | 현행 유지. 공개 빌드 통과 215건, 실패 31건 |
| 설치 기록보다 낮음 | 7 | 로그·ZIP·빌드 범위 확인 전 하향 제외 |
| 필터 밖 또는 기존 ID 404 | 8 | 각각 4건. 최신이라고 단정할 수 없음 |
| 지도 애드온·외부 배포 | 8 | 각각 4건. 본체와 별개로 현행 유지 |
| **합계** | **317** | Forge 일반 모드 309개 중 301개가 4.1.6 필터에 포함 |

### 먼저 확인할 세 가지

1. **변경 전 기준을 확보한 뒤 첫 시험은 Better BepInEx 1.1.0 한 건이다.** 현행 F12 한글 메뉴와 입력이 유지되면 UI Fixes 6.0.5를 별도로 비교한다. 둘을 한 번에 바꾸면 입력·패치 오류의 원인을 나누기 어렵다.
2. **파일의 SPT 범위와 빌드 ID를 함께 본다.** [Foldables 2.0.1](https://sp-mod.com/api/v0/mod/2422/versions?filter%5Bversion%5D=2.0.1)은 4.1용 **34061**과 5용 **34060**이 따로 있다. 07:31 KST 공개된 이 버전을 1차 표의 2.0.0에서 갱신했다. Lots of Loot Redux의 모드 번호 5.0.0도 4.1용 파일을 따로 제공한다.
3. **4.1.6을 고정한다.** 현재 All Weapons Flea와 Rippers Casino의 서버 요구 범위는 `=4.1.6`이다. Icebreaker 1.2.6은 `~4.1.7`이므로 1.2.5까지만 검토했다. 4.1용 [SAIN·ORBIT 개발판](https://github.com/Chazut/ORBIT/releases/tag/4.0.0-rc2)은 기존 STM·설정과의 조합이 검증되지 않아 이번 순서에서 뺐다.

<a id="deps416"></a>
## 의존성 때문에 결과가 달라지는 항목

48개 목표 버전의 [Forge 의존성](https://sp-mod.com/api/v0/mods/dependencies?mods=3158:1.2.1,2706:3.6.0&spt_version=4.1.6)을 조회했다. 12건에 연결 모드가 있고 36건은 등록이 비어 있었다. 처음 묶어서 조회했을 때 CommonLib 관련 경고를 받은 9건을 각각 다시 요청했다. **6건은 개별 조회에서 해소됐고, 2건은 충돌이 남았으며 1건은 버전이 반환되지 않았다.** 개별 해소는 전체 구성의 호환을 보장하지 않는다.

| 대상 | 선행 조건과 판단 |
|---|---|
| [Briefing 1.2.1](https://sp-mod.com/mod/3158/briefing) | Quest Codex 1.12.0이 이미 기록돼 있다. 2.0.1은 5용이므로 함께 올리지 않는다. |
| [ORBIT 3.6.0](https://sp-mod.com/mod/2706/orbit) | BigBrain 1.5.0 → Waypoints 1.9.0·SAIN 4.5.1 → ORBIT 순으로 동작을 확인한다. 세 선행 모드가 모두 현재 기록과 일치한다. 5용 경로 보정 모드로 바꾸지 않는다. |
| [Hideout Last Stand 1.0.4](https://sp-mod.com/api/v0/mod/3353/versions?filter%5Bversion%5D=1.0.4&include=dependencies) | 기존 #3326 1.0.0을 1.2.0으로 올리는 것만으로는 부족하다. 설명상 [Hideout Extensions](https://sp-mod.com/mod/3257/hideout-extensions) 1.5.0 이상, Forge 연결은 **1.5.1 · 32768**이다. 현재 317개에 없는 추가 모드다. |
| [Make Shotguns Great Again! 1.23.0](https://sp-mod.com/api/v0/mod/1453/versions?filter%5Bversion%5D=1.23.0&include=dependencies) | 현재 없는 [Lots of Ammo](https://sp-mod.com/mod/1898/lots-of-ammo)는 **2.0.1 · 32792**만 직접 연결된다. 2.0.2로 임의 대체하지 않는다. #2310 3.0.7 → #1898 → #1453을 별도 검증해야 한다. |
| [ECOT](https://sp-mod.com/api/v0/mod/2195/versions?filter%5Bversion%5D=2.0.2&include=dependencies) · [Icebreaker](https://sp-mod.com/api/v0/mod/2866/versions?filter%5Bversion%5D=1.2.5&include=dependencies) · [Russian Special Forces Pack](https://sp-mod.com/api/v0/mod/3035/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 세 배포판 모두 직접 연결된 [CommonLib 3.0.8](https://sp-mod.com/api/v0/mod/2310/versions?filter%5Bversion%5D=3.0.8)이 정확히 `4.1.3`으로 표시된다. 설치본 3.0.7은 `~4.1.3`으로 4.1.6에 포함된다. 앞 두 건은 간접 요구와 충돌하고 마지막은 후보가 비어 있다. 3.0.8을 강제로 적용하지 않는다. |
| CommonLib 개별 조회에서 해소된 6건 | #1263·#1453·#2864·#3022·#3156·#3332다. 이 중 #1263은 자체 빌드 실패, #1453은 선행 모드 미설치로 여전히 제외한다. |
| [Trader Modding 3.0.0](https://sp-mod.com/mod/1283) · [Modding Stats Helper 2.0.0](https://sp-mod.com/mod/1300) | 두 판 모두 상향이지만 전자에 후자의 기능이 들어 있다. #1283을 우선 비교하고 #1300은 별도 상향을 보류한다. 두 모드에 결속 표시가 있으므로 기존 항목을 바로 제거하지 않는다. |

<a id="workflow37"></a>
## 37개 후보의 단계별 작업 순서

**12월 30일 최종 처리** · 시험본 3개 통과, 3개 실패, 14개 보류, 17개 미실시다. 지시에 따라 남은 시험을 중단하고 B02·B04·B08·C13을 제외한 33개를 실사용본에 반영했다. 아래 체크 표시는 시험본 통과를 뜻한다. CSV 마지막 네 열은 실사용 처리·버전·파일 수·근거다. 아래의 이전 시험 지침은 재개 시에만 적용한다.

[기존 검토표](#order416)의 A01~C19는 항목을 찾는 번호다. **[01~13단계 순서표](#steps37)와 CSV의 ‘작업 순서’ 1~37**을 따른다. 은신처 배치를 같은 조건에서 비교하려고 C14를 C08 뒤에, 장비·외형 저장을 함께 확인하려고 C16을 C13 뒤에 두었다. D~F 11건은 제외한다.

**2026-12-29 21:24 KST 변경 · 사용자 지시에 따라 13단계별로 묶어 시험하고 문제 발생 시 개별 분리한다.** 01단계의 A01은 이미 단독 시험했다. 이후 같은 단계의 후보는 순서표대로 배치한 뒤 함께 기동하고 재시작한다. 각 모드의 기능·설정·한글 표시는 여전히 따로 판정한다. 모드 하나만 바꾸라는 아래의 기존 지침은 문제가 재현될 때의 분리 검사에 적용한다. 결속 모드의 프로필과 DB는 단계 직전 상태를 함께 보관한다. 개별 모드의 필수 의존성은 [선행 조건](#deps416)과 [충돌 점검표](#risk37)를 따른다. 먼저 시험한 모드가 보류되면 그 항목은 기존판으로 복귀해 검증한다. 해당 신규판이 꼭 필요한 후속 항목만 함께 보류하고 나머지는 마지막 정상 조합에서 계속한다.

**2026-12-29 21:40 KST 추가 지시** · 자동 입력으로 재현할 수 없는 드래그와 레이드 연속 조작 등은 해당 동작만 미확인으로 남기고 후속 단계도 진행한다. 실제 이상이 없고 검증이 남은 후보는 CSV에서 `진행 중`으로 표시한다. 시험 조합에는 포함할 수 있지만 최종 통과 수에 넣지 않는다. 새 오류나 기존 기능의 실제 손실이 확인되면 여전히 분리·복구 대상이다.

### 00단계 · 변경 전 기준 확보

- [x] 별도 작업 지시와 대상 ID·4.1.6용 빌드 번호를 확인했다. [백업 절차](#backup37)에 따라 원본·시험본·복귀점의 경로가 서로 다르고, 백업 파일과 해시가 일치한다.
- [x] 변경 없는 시험본에서 서버·게임·런처가 실사용 경로를 공유하지 않는지 확인했다. 원래 설정으로 기동·레이드 종료·재접속까지 재현하고 기존 로그를 보관하고 화면에서 확인한 수치를 기록했다.
- [x] CFG·프리셋·서버 JSON·DB와 한글 사전을 같은 시점으로 보존했다. [설정·한글화 기준](#settings37)에 따라 CFG와 연결된 30개 모드의 1,573개 키와 CFG가 확인되지 않은 7개 모드를 분리했다. 기존 원문·번역 누락·오류는 따로 기록했다.
- [x] 결속 표시 7건(C03·C04·C05·C09·C10·C13·C18)과 전송 기능 C19는 각각 직전 상태의 별도 복귀점을 마련할 수 있다. 데이터가 바뀌는 시험에는 폐기 가능한 프로필 복제본을 쓴다.

<a id="checks37"></a>
### 매 모드에 반복하는 공통 검증

[체크리스트 CSV](audit/2026-12-29-spt-4.1.6-mods.csv)에서 ‘작업 순서’가 있는 37행만 필터링하고 숫자 오름차순으로 정렬한다. **각 행의 확인란 6개**에 `통과` 또는 `실패`를 기록한다. 판정은 `미실시`, 여섯 확인란은 `미확인`으로 시작한다. 시도하지 못한 검사는 `미확인`으로 두고 사유를 ‘근거·복구 결과’에 쓴다. 해당하는 CFG가 없어도 실제 서버·메뉴·데이터 중 적용되는 부분을 대조한다.

| 확인란 | 매번 해야 할 일 | 통과 기준 |
|---|---|---|
| 백업 | 직전 정상 조합·시각·백업 위치와 추가 보존 대상을 기록하고 복원 경로 점검 | 파일·해시가 일치하고 프로필·DB·번역이 한 세트로 확보됨 |
| 빌드·기동 | ID·대상 버전·빌드 ID·SPT 범위 확인 → 새 패키지와 기존 파일 목록 비교 → 단계 안에서 대상만 변경 → 서버·게임 순으로 기동 | 의도한 구성만 로드되고 이전 로그 대비 새 의존성·패처·DB 오류 없음 |
| 설정 | 새 기본값과 기존 설정을 키별 대조. 공통 키의 형식·단위·범위를 확인한 뒤 기존 값을 반영. 추가·이름 변경·삭제 키는 별도 기록 | 유지 대상의 실제 동작이 같고 새 값과 예외가 설명됨. 설정 초기화·무시·상호 덮어쓰기 없음 |
| 한글 | GUID·섹션·키·설명·자리표시자를 비교하고 실제 F12·게임·서버 웹 중 해당 화면을 연다. 한글 검색·글꼴·잘림까지 확인 | 기존 한글 소실과 새 미번역이 없고, 이전부터 남은 원문은 근거와 함께 구분됨 |
| 기능 | 아래 항목별 작업을 재현하고 함께 사용하는 모드도 다시 확인 | 목표 기능과 연동 기능 모두 정상. 장비·수량·잔고·보상 차이가 예상과 일치 |
| 재접속 | 저장 후 게임·서버를 종료하고 다시 시작해 같은 화면·기능을 재확인. 레이드 관련 항목은 진입·종료 결과도 확인 | 설정·한글·프로필·DB가 유지되고 새 오류가 반복되지 않음 |

**다음 작업으로 넘어가는 기준**

- **통과** · 여섯 확인란과 모드별 판정 기준을 모두 만족할 때만 아래 상자를 체크한다. 결과·로그 위치·복귀점을 CSV에 기록한다. 단계가 끝나면 해당 단계의 공통 기능을 재시험하고 정상 조합을 확정한다.
- **보류** · 선행 조건 미충족, 번역 보완 필요, 기능 제거 수용 여부 미정 등은 체크하지 않는다. 변경했다면 [롤백 절차](#rollback37)에 따라 기존판 복구까지 확인한다. 2026-12-29 09:58부터 이번 37건의 새 문구에 한해 시험본 한글 사전 보완을 승인받았다. 12월 30일 실사용 지시에 따라 한글 사전을 함께 반영했다. 자체 패치 제작은 계속 보류한다.
- **실패** · 데이터 손실·중복, 저장 이상, 기동 실패, 신규 패치 오류가 있으면 진행을 멈춘다. [롤백 절차](#rollback37)에 따라 복원·재검증하고 실패 근거와 복귀 결과를 남긴다. 정상 상태를 확인하기 전에는 다음 항목을 시작하지 않는다.

<a id="steps37"></a>
### 단계별 순서표

표의 단계명을 누르면 해당 모드 체크리스트로 이동한다. 단계별 통과 조건은 최종적으로 남긴 조합에서 확인한다. 보류·실패한 모드는 원래 버전을 유지하며 새 버전의 통과 건수에 넣지 않는다.

| 단계 | 모드별 진행 순서 | 시작 전 확인 | 단계 통과 조건 |
| --- | --- | --- | --- |
| [01 · 설정 창과 공통 UI](#stage416-01) | A01 → A02 | 기존 F12가 열리고 메뉴·인벤토리 조작이 재현됨 | 한글 검색·값 저장·다중 선택·취소가 모두 정상 |
| [02 · 과제·거래·재장전](#stage416-02) | A03 → A04 → A05 → A06 → A07 → A08 | A02와 현행 Quest Codex 1.12.0 조합을 확인 | 과제·표식·거래 정산 및 탄창 수량이 일치 |
| [03 · 효과와 화면 표시](#stage416-03) | B01 → B02 → B03 | 기존 부상 효과와 Combat Log를 기록 | 피격 효과 해제와 오버레이 재열기 성공 |
| [04 · 지도와 공용 패처](#stage416-04) | B04 → B05 → B06 | 기본판·변형 맵의 표시와 공용 패처를 쓰는 모드 6개를 기록 | 층·좌표·마커가 맞고 연동 모드 6개 모두 정상 기동 |
| [05 · 격자와 상인 편집](#stage416-05) | B07 → B08 | A02와 원래 상인 편집 내보내기 파일을 확인 | 접힌 장비 내용물·편집 전후 상인 목록이 일치 |
| [06 · 레이드 기록과 AI](#stage416-06) | B09 → B10 → C01 | DB·지도 4개·현재 STM 분대와 탈출 조건을 확인 | 이전·새 레이드 재생 및 팀원 정산 성공 |
| [07 · 전리품과 경제](#stage416-07) | C02 → C03 → C04 | 설정 차이 9개와 기존 구매·재판매 제한을 기록 | 배율·거래·조립 결과와 기존 예외가 유지 |
| [08 · 스킬과 보상](#stage416-08) | C05 → C06 → C07 | 스킬·잔여점·과제 XP와 양쪽 패처를 기록 | 스킬 저장과 시험 과제 보상이 한 번만 반영 |
| [09 · 은신처](#stage416-09) | C08 → C14 | 프로필별 배치·숨김·장식과 기존 방어전 상태를 확인 | 배치·장식·오디오가 재진입 후에도 정상 |
| [10 · 야시경과 그래픽](#stage416-10) | C09 → C10 → C11 → C12 | 같은 맵·장비·시간대에서 조준·광원 기준을 확보 | 시야·입력·그래픽 옵션이 재시작 후 유지 |
| [11 · 방어구와 외형](#stage416-11) | C13 → C16 | 방어판 상태와 기존 머리·의상 ID를 기록 | 내구·슬롯·외형이 재접속 후 동일 |
| [12 · 전장과 가스 효과](#stage416-12) | C15 → C17 → C18 | B04~B06·B10의 지도 시험과 기존 Icebreaker 상태를 확인 | 다른 맵으로 돌아와도 전용 패치·효과가 남지 않음 |
| [13 · 프레스티지 전송](#stage416-13) | C19 | 전송 전 폐기용 복제본과 지급 예상표를 별도로 확보 | 전송품·코인·우편·창고의 누락과 중복이 모두 0건 |

<a id="tasks37"></a>
### 37개 모드별 검증 체크리스트

첫 숫자는 CSV의 **작업 순서**, A01~C19는 기존 표와 CSV의 **시험 순번**이다. 각 항목은 대상 버전과 빌드, 선행 확인 → 통과 기준 순으로 읽는다. [공통 검증 6개](#checks37)를 통과하고 [기존 중단 기준](#risk37)에도 걸리지 않을 때만 체크한다.

<a id="stage416-01"></a>
#### 01단계 · 설정 창과 공통 UI

- [x] **01 · A01 Better BepInEx 1.1.0** (빌드 33045)<br>
  [F13 한글 사전 1건 보완 조건으로 통과. 재기동 후 79% 유지와 80% 복귀 확인](audit/2026-12-29-spt-4.1.6-run.md).<br>
  기존 F12 메뉴와 한글 검색 화면 확보 → 한글로 설정을 찾아 백분율을 직접 입력한다. 저장·재실행 후 값과 검색 결과가 같고 초기화 버튼과 새 입력란에 이전에 없던 원문이 노출되지 않는다.
- [ ] **02 · A02 UI Fixes 6.0.5** (빌드 33292)<br>
  A01 및 현행 Discarder 5.0.0 조합 → 스택을 나눠 다중 선택으로 옮긴 뒤 폐기를 취소하고 상인 탭을 다시 연다. 수량·상인 탭·단축키가 유지되고 한글 툴팁이 잘리지 않는다.

<a id="stage416-02"></a>
#### 02단계 · 과제·거래·재장전

- [x] **03 · A03 Briefing 1.2.1** (빌드 16203)<br>
  Quest Codex 1.12.0 고정 → 기존 과제 하나를 기본 탭과 Briefing에서 각각 열어 한글 목표·진행 수·보상이 일치하고 완료 수가 목표를 넘지 않는지 확인한다.
- [ ] **04 · A04 Breakout Outlines 1.3.1** (빌드 32788)<br>
  현행 과제 아이템 표식 두 종류 고정 → 과제 장비를 착용·해제한다. 한글 툴팁과 표식이 겹치지 않고 기존 색·외곽선이 복귀한다.
- [ ] **05 · A05 Name Plate 1.3.0** (빌드 33442)<br>
  기존 아이콘과 players.json·nemesis.json 보존, 구형 EditionCustomizer 동시 로드 여부 확인 → 이름표와 아이콘을 선택해 재접속한다. 봇 표시와 한글 이름이 깨지지 않고 이전 선택을 다시 불러올 수 있다.
- [ ] **06 · A06 OpenBarters 1.2.0** (빌드 16163)<br>
  A02 유지, 기존 교환가·지급량 기록 → 새 F12 설정의 배율·최소가 설명과 한글 키를 대조한다. Ctrl+클릭으로 회수한 뒤 취소·실제 교환을 따로 시험해 소모량을 맞춘다.
- [ ] **07 · A07 Mag Retention Reload 1.3.1** (빌드 16146)<br>
  재장전 전 장착·예비 탄창과 잔탄 기록 → 빈 칸이 있을 때와 없을 때 일반·긴급 재장전을 비교한다. 보관 옵션과 한글 입력 설명이 맞고 떨어진 탄창까지 합산해 수량이 같다.
- [ ] **08 · A08 Magazine Check Interrupt 2.0.0** (빌드 33499)<br>
  A07 결과와 Direct Reload 버전 고정 → 기본·대체 애니메이션 총기에서 탄창 확인을 취소한 뒤 발사·재장전한다. 입력키가 유지되고 손 동작이 잠기지 않는다.

<a id="stage416-03"></a>
#### 03단계 · 효과와 화면 표시

- [ ] **09 · B01 Effects Manager Framework 1.2.0** (빌드 16731)<br>
  Broken Limbs Don't Heal과 기존 B02 버전 고정 → 프레임워크만 바꾼 뒤 부상·치료를 재현한다. 연동 메뉴의 기존 한국어가 남고 치료 뒤 화면 효과가 정상적으로 풀린다.
- [ ] **10 · B02 Bring Back Concussion 1.4.0** (빌드 16732)<br>
  B01에서 로드 오류·효과 잔류 시 B02 보류, 정상 복원 후 재검토 → 총성·폭발·머리 피격을 나눠 시험한다. 신규 음향·흐림 옵션의 설명과 적용값을 확인하고 회복 후 소리와 화면이 모두 정상으로 돌아온다.
- [ ] **11 · B03 WebOverlay 1.16.0** (빌드 33652)<br>
  Combat Log·Quest Codex·Scope Rangefinder 유지 → 게임 화면 모드를 전환하고 전투 로그와 과제 링크를 다시 연다. 한글 글꼴·창 위치·입력 복귀가 정상이다.

<a id="stage416-04"></a>
#### 04단계 · 지도와 공용 패처

- [ ] **12 · B04 Dynamic Maps 1.3.1** (빌드 16474)<br>
  Managed DLL 두 개와 #3097·자체 마커 보존 → 기본 맵에서 새 미니맵 위치를 저장한다. 확대·층 전환·피크·다시 열기 후 위치, 한글 진영명, 세력 마커가 맞는다.
- [ ] **13 · B05 Map Variants 1.2.1** (빌드 16330)<br>
  B04에서 확인한 지도와 #3022·#3025 구형 조합 고정 → 기본판과 백포트를 각각 선택해 한글 이름·로딩 화면·층·탈출구를 확인한다. 다른 지도의 타일이 섞이지 않는다.
- [ ] **14 · B06 UnityToolkit 2.0.3** (빌드 16828)<br>
  현행 #2677·#2866·#2937·#3022·#3025·#3125 로드 기준 확보 → 패처와 공용 DLL을 한 세트로 비교한다. 연동 모드 6개가 모두 로드되고 한글 메뉴·부착 UI·지도 전환이 정상이다.

<a id="stage416-05"></a>
#### 05단계 · 격자와 상인 편집

- [x] **15 · B07 Foldables 2.0.1** (빌드 34061)<br>
  4.1용 빌드 34061과 A02 연동 확인 → 내용물이 있는 시험 장비의 접기·펼치기와 이동을 반복한다. 칸·수량이 보존되고 F12와 서버 쪽 문구 차이를 기록한다.
- [ ] **16 · B08 Ultimate Trader Assort Editor 2.2.0** (빌드 16625)<br>
  기록 2.1.1·DLL 2.0.0 구분, Ledger 내보내기 두 파일 확보 → 한글 상인명으로 검색해 다중 선택·취소와 별도 저장을 시험한다. 다시 열어 의도한 품목만 바뀌고 가격·잠금·프리셋이 일치한다.

<a id="stage416-06"></a>
#### 06단계 · 레이드 기록과 AI

- [ ] **17 · B09 Raid Review 1.11.0** (빌드 16297)<br>
  DB·위치·로그를 같은 시점으로 보존, ORBIT는 기존판 유지 → 이전 기록을 연 뒤 새 시험 레이드를 저장하고 재시작해 둘 다 재생한다. 참가자·한글 이벤트·타임라인이 남고 이전 기록이 줄지 않는다.
- [ ] **18 · B10 Satellite 2.0.2** (빌드 33889)<br>
  4.1용 파일, config.jsonc·addons.json·지도 4종 확보 → addon200~203을 각각 열어 기존 레이어·위치·층·보스 표시를 비교한다. 웹 화면의 한국어와 저장한 설정이 다시 열린다.
- [ ] **19 · C01 ORBIT 3.6.0** (빌드 32864)<br>
  B09 재생 확인 후 BigBrain 1.5.0·Waypoints 1.9.0·SAIN 4.5.1 고정 → 배회 50%, 남은 시간 기준 main_objectives 50~90%·player_scav 40~70%, SAIN 탈출 꺼짐과 새 상한 0을 대조한다. 2시간 레이드에서 STM 추종·봇 휴면 복귀·탈출·정산과 한글 웹 메뉴·재생을 확인한다. 팀원 실종·중복 탈출이 없다.

<a id="stage416-07"></a>
#### 07단계 · 전리품과 경제

- [ ] **20 · C02 Lots of Loot Redux 5.0.0** (빌드 33071)<br>
  4.1용 빌드 33071, 설정·프리셋 두 파일 차이 확보 → 맵별 Loose 설정과 Static 1.5·MarkedRoom 2·RefRoom 1·오버레이 꺼짐을 확인한다. 웹의 신규 그룹 이름이 한글로 보이고 같은 맵에서 전리품을 반복 생성해도 배율이 중첩되지 않는다.
- [ ] **21 · C03 Ultimate Flea 1.3.3** (빌드 16739)<br>
  결속 복귀점, 설정 7개와 경제·거래 상태 동시 확보 → 기본 파일과 키별 병합 후 잠금 해제·가격 계수·서버 quickListPriceMode 값 avg·한글 판매 메뉴를 확인한다. 등록·취소·구매·재판매 후 잔고·수수료와 AIOTrader 단독 예외가 맞는다.
- [ ] **22 · C04 Trader Modding and Improved Weapon Building 3.0.0** (빌드 33312)<br>
  결속 복귀점, #1300 1.2.0 툴팁과 기능 중복 분리 가능 여부 → 현행 #1300을 고정해 한글 능력치와 가격 표시를 비교한다. 같은 부품 2개를 조립·분해·재구매해 수량과 비용을 맞춘다. 기존 툴팁이 새 표시를 가리면 보류한다.

<a id="stage416-08"></a>
#### 08단계 · 스킬과 보상

- [ ] **23 · C05 Skills Extended 4.0.0** (빌드 33892)<br>
  결속 복귀점, 양쪽 패처·스킬·업적 기준 확보 → 스킬·잠금·XP를 대조하고 재접속한다. 내장 한국어 파일의 기존 497키 차이와 새 누락을 분리해 F12·웹·실제 스킬 설명을 확인한다.
- [ ] **24 · C06 Skill Distribution 2.0.2** (빌드 32913)<br>
  C05의 스킬 구성 고정, 서버·게임 모듈 짝 확인 → 시험용 포인트를 한 번 배분한다. 한글 스킬명과 배분 안내가 맞고 재접속 후 사용점·잔여점·XP가 이중으로 바뀌지 않는다.
- [ ] **25 · C07 Fair Progression 1.2.0** (빌드 16208)<br>
  C06 결과 고정, 완료 전 과제와 기대 XP 기록 → 웹 편집기의 상인·구간·과제 한국어와 배율을 대조한다. 시험 과제 하나를 완료하고 저장 후 XP 증가분이 예상과 같다.

<a id="stage416-09"></a>
#### 09단계 · 은신처

- [ ] **26 · C08 Hideout Interiors 1.2.0** (빌드 16684)<br>
  현행 1.0.0 배치의 복원 경로 확보, #3353 0.3.1 고정 → 배치·숨김·장식과 한글 분류 메뉴를 확인한다. 은신처를 다시 열고 방어전에 진입해도 배치가 유지된다. 1.1.0 기준 안내만으로 통과 처리하지 않는다.
- [ ] **27 · C14 Tarkin's Hideout Cat 1.1.2** (빌드 16270)<br>
  C08 통과본 또는 복원한 기존 인테리어 유지 → 장식 이름과 소리 설정을 확인하고 은신처·방어전을 오간다. 고양이나 소리가 중복되지 않고 C08에서 비교한 배치가 같다.

<a id="stage416-10"></a>
#### 10단계 · 야시경과 그래픽

- [ ] **28 · C09 ECOTI 4.0.4** (빌드 33739)<br>
  결속 복귀점, 서버 수정 파일 1개와 기존 ECOTI 오류 시점 기록 → 서버 설정을 키별로 대조하고 한글 웹 화면과 GogglesWheel을 확인한다. 두 레이드 연속으로 열상·야간·조준을 전환해 검은 화면이나 기존 오류 증가가 없다.
- [ ] **29 · C10 Borkel's Realistic Night Vision Goggles 3.0.5** (빌드 33527)<br>
  결속 복귀점, 기록 3.0.4·DLL 3.0.3 구분, C09 결과 고정 → 기존 916키와 새 장비별 키를 비교한다. 같은 고글의 조준·탈착·전환 뒤 밝기·렌즈·시야와 한국어 프로필명이 유지된다.
- [ ] **30 · C11 ReflectSix 1.0.3** (빌드 16089)<br>
  다른 Six 모드와 해상도·시간대 고정 → 한글 SSR 옵션을 바꾸고 복원한다. 같은 장소에서 반사·하늘·프레임을 대조해 깜박임이나 검은 표면이 남지 않는다.
- [ ] **31 · C12 TraceSix 1.1.0** (빌드 16087)<br>
  84키 원값과 화면 기준 확보, 초기화 후 재입력 가능 → 새 기본값에서 필요한 설정을 다시 입력한다. 같은 맵에서 한글 광원·유리 옵션과 유리 표면·프레임·메모리를 비교한다. 재실행 후 렌더링 오류나 설정 초기화가 없다.

<a id="stage416-11"></a>
#### 11단계 · 방어구와 외형

- [ ] **32 · C13 Armor Tweaks and Additions 1.1.0** (빌드 16237)<br>
  결속 복귀점, ArmorHealthReadout 제거 영향 수용 여부 → 부위별 방어력 합계가 사라지는 변경과 한글 누락을 구분한다. 장착·수리·탈착 후 방어판과 내구를 대조한다. 필요한 표시를 유지하지 못하면 보류한다.
- [ ] **33 · C16 GF2 Skin Pack 1.2.5** (빌드 16224)<br>
  #1277 게임 1.0.8·서버 1.1.0과 #2310 3.0.7 조합 확인 → 기존 머리와 의상을 저장·재접속해 같은 외형이 남는지 확인한다. 신규 캐릭터명·의상명의 원문 노출과 잘못된 ID를 기록한다.

<a id="stage416-12"></a>
#### 12단계 · 전장과 가스 효과

- [ ] **34 · C15 Arena Map Port 1.0.1** (빌드 32998)<br>
  0.6.0에서 1.0.1 전체판 사용, 1.0.0용 핫픽스 제외, B04·B06 지도 기준 확보 → 맵 선택·스폰·한글 안내를 확인하고 전투 후 일반 맵으로 돌아온다. 멈춤이나 전용 조명·지도 패치 잔류가 없다.
- [ ] **35 · C17 Manimal's Lighthouse Rework Backport 1.0.8** (빌드 16318)<br>
  B04~B06과 B10 기준, #2310·#2512 유지 → 등대와 일반 맵을 연속으로 연다. 양쪽 지도 데이터·addon203 좌표·한국어 탈출구·계절 효과가 해당 맵에만 적용된다.
- [ ] **36 · C18 Manimal's CS Gas 2.1.0** (빌드 16236)<br>
  결속 복귀점, #2310·#2512와 Icebreaker 1.2.4 고정, C09·C10 장비 기준 유지 → 기존 방독면 목록과 한글 경고를 확인한다. 가스 지역 진입·이탈·마스크 교체 후 피해·화면 효과가 해제되고 맵을 다시 열 수 있다.

<a id="stage416-13"></a>
#### 13단계 · 프레스티지 전송

- [ ] **37 · C19 Prestige Perks 0.1.11** (빌드 16225)<br>
  전송 직전 전용 복제본, #2540·#2310·#2512와 PrestigeTransferKeep·PrestigeStashRelax 고정 → 새 activePerks.tierPrices와 한글 HUD·가격, 내장 사전의 기존 164키를 대조한다. 전송 전후 및 재접속 뒤 창고·우편·코인·장비·팀원별로 대조해 유실과 중복이 모두 0건이다.

<a id="finish37"></a>
### 최종 확인 · 단계별 통과 조합 전체

- [ ] 시험본을 완전히 종료한 뒤 다시 기동했다. [읽기 전용 검사](#checks416tools)의 차이를 승인된 변경 목록과 비교했다. 새로 누락된 파일·사전 항목·미확인 오류가 없다.
- [ ] F12 한글 검색과 저장, 서버 웹 설정, 아이템·과제·장비의 한글 이름과 툴팁을 다시 확인했다. 1,573개 기존 키의 유지·변경·삭제 내역과 새 키의 번역 결과를 따로 기록했다.
- [ ] [경제 설정](mod-patches/mod-pages-tuning-2026-11-18.md)의 레벨 잠금 꺼짐, 수요 0.04·가격 탄력성 0.4·하한 0.8·상한 2.5와 [AIOTrader만 허용한 예외](mod-patches/2736-trademarker-aiotrader-flea-exception.md)를 확인했다. 거래·조립·보상·스킬 지급을 한 번씩 재현해 수량과 잔고를 맞췄다.
- [ ] 기본 맵과 변형 맵에서 지도·야시경·가스 효과·재장전·STM 분대 탈출을 해당 조건에 맞춰 재시험했다. 레이드 기록·정산 후 은신처 배치·장비·외형이 유지된다.
- [ ] C19 전송 시험 결과와 복제본을 다른 시험 데이터에서 분리했다. 보류·실패 항목은 기존판 복구와 연동 기능을 확인했다. 단계 종료 후 뒤늦게 문제가 드러난 경우 해당 단계 직전 정상점으로 복귀하고 영향받은 항목의 통과 표시를 해제했다.
- [ ] CSV의 **미실시 + 진행 중 + 통과 + 보류 + 실패 = 37건**이며 체크된 항목 수와 통과 건수가 같다. 통과 조합의 버전·빌드·설정 차이·한글 화면·로그·복귀점을 기록했다. **실사용 적용은 별도의 지시로 진행했으며 전체 조합 시험은 보류했다.**

[단계별 순서표로 돌아가기](#steps37) · [기존 충돌 점검표](#risk37) · [설정과 한글화 상세](#settings37) · [백업](#backup37) · [롤백](#rollback37)

<a id="held416"></a>
## 기존판을 유지한 4개 모드의 해결안

**2026-12-30 KST · SPT 4.1.6 · 문서 조사만 진행.** 실사용 33개 업데이트 이후의 CFG·한국어 사전과 기존 시험 기록, 보관 중인 DLL의 등록 정보, Forge 배포 설명을 대조했다. 새 설치·설정 변경·실행 시험·패치 제작은 하지 않았다. 빌드는 Forge의 `builds[].id` 기준이다. 4.1.6용 배포 여부와 이 조합에서의 작동 여부를 구분한다.

| 후속 검토 순서 | 기존판 → 검토판 | 보존을 우선한 판단 | 대체 가능한 범위 | 자체 패치 필요성 |
| --- | --- | --- | --- | --- |
| 1 · [B08](#held-b08) | Ultimate Trader Assort Editor 2.1.1 → 2.2.0 | Case 가격만 해당 상인 설정에서 관리하는 방안 우선 | CaseTrader 자체 가격표로 루블 가격 지정 가능 | 가격만이면 불필요. 재고·교환·과제까지 자동 이전하려면 난도 높음 |
| 2 · [C13](#held-c13) | Armor Tweaks 1.0.0 → 1.1.0 | 건강 화면의 부위별 합계가 필요하면 1.0.0 유지 | Show Me The Plates로 장비별 내구도 확인 | 기존 화면과 계산까지 같아야 하면 표시 전용 모듈 검토 |
| 3 · [B02](#held-b02) | Bring Back Concussion 1.2.2 → 1.4.0 | 음향 경로와 아드레날린 조건을 모두 고칠 때까지 1.2.2 유지 | Under Fire는 아드레날린만 일부 대체 | 파일 경로 보정과 기존 효과 복원이 각각 필요 |
| 4 · [B04](#held-b04) | Dynamic Maps 1.2.1 → 1.3.1 | 1.2.1 + Extended 2.5.2 + Map Variants 1.2.1 유지 | 별도 지도 애드온과 Satellite로 일부 보완 | 확장 지도와 세력 표시를 나눠 이식해야 하므로 가장 큼 |

순서는 기존 기능을 적게 바꾸고 문제 범위를 좁힐 수 있는 안부터 정했다. **지금은 네 모드 모두 기존판 유지**다. 해결안이 승인된 경우에도 [기존 시험 기록](audit/2026-12-29-spt-4.1.6-run.md)과 [실사용 적용표](audit/2026-12-30-live.md)를 구분한다. 6단계 시험본에는 이후 적용한 17개가 없어 현재 조합을 대표하지 않는다.

<a id="held-b08"></a>
### B08 · 가격 저장과 상인별 상품 ID

**확인된 원인.** [편집기 2.2.0 · 빌드 16625](https://sp-mod.com/api/v0/mod/2834/versions?filter%5Bversion%5D=2.2.0&include=dependencies)는 시작할 때 저장한 판매 항목의 원래 ID로 대상을 찾는다. S05·S05R에서 Case의 상품 140개는 품목과 조건이 같았지만 두 기동 사이에 같은 판매 ID가 하나도 없었다. 의약품 보관함을 274,580에서 274,581루블로 바꾼 시험 기록은 남았고 재시작 후 적용은 0건이었다. 이 결과만으로 다른 상인이나 구판의 동작을 단정할 수 없다.

- **설정으로 해결할 범위** · 실사용 [CaseTrader #3024](https://sp-mod.com/mod/3024/casetrader-buy-any-case) 1.0.1의 `README.md`와 `ContainerScanner.TryResolvePrice`에서 품목 템플릿 ID별 `priceOverrides`가 확인됐다. 여기에는 고정 루블 가격을 넣을 수 있고 배율보다 우선한다. 전체 배율 1, 무제한 재고, 충성도 1, 제외 목록 2개, 현재 빈 가격표를 기준으로 둔다. 과거 시험의 +1루블은 사용자 설정이 아니다. Case의 같은 상품을 두 편집기로 중복 관리하지 않는다. 고정 가격은 시세에 따라 원가와 함께 움직이지 않는다.
- **대체재 한계** · [Assort editor #1518](https://sp-mod.com/api/v0/mod/1518/versions)은 3.9 계열, [Trader Assort Extender #2279](https://sp-mod.com/api/v0/mod/2279/versions)는 3.11 계열이다. [Live Trader Assorts #3495](https://sp-mod.com/mod/3495/live-trader-assorts)는 정해진 판매 목록·가격을 바꾸는 방식으로 개별 편집 내역을 승계하지 않는다. 고정 ID 상인에 한해 편집기 2.2.0을 사용하는 방법은 아직 검증되지 않았다.
- **설정·한글** · `com.goatboy.ultimate-trader-assort-editor`의 편집 버튼과 내보내기 모두 켜짐, 2/2키를 유지한다. 신규 ‘조립 화면에서 게임 기본 프리셋 표시’ 1개는 시험 사전에서 확인한 꺼짐 기준이다. 상점 편집기의 영어 버튼은 F12 사전과 별개다. `edits/Ledger/assortexport.json`과 `questassortexport.json`은 원본 내보내기 자료이며 활성 편집 내역과 구분한다. 기록 버전 2.1.1과 기존 DLL 표시 2.0.0·서버 2.1.0도 구분한다. Forge의 [구판 빌드 목록](https://sp-mod.com/api/v0/mod/2834/versions)과 [CaseTrader 목록](https://sp-mod.com/api/v0/mod/3024/versions)에 각각 14636·14848이 `failed`로 표시돼 있다. 구판 복구 기준은 실제 설치 백업이다.
- **자체 제작 가능성** · [공개 편집기 소스](https://github.com/GoatBoyo/UltimateTraderAssortEditor)와 2.2.0의 `TraderModificationPersistenceService.InitializeAndApply`가 검토 지점이다. Case 가격만 필요하다면 자체 패치는 불필요하다. 범용 처리가 필요할 경우 원래 상인·템플릿·부품 구성·변경 전 거래 조건·충성도·과제 제한이 모두 일치하는 후보가 **한 건일 때만** 대응시키는 별도 이전 도구를 검토한다. 원본 내보내기가 없거나 일치 항목이 0개 또는 복수면 보류한다. 이름이나 가격 하나만으로 연결하면 다른 상품을 덮을 수 있다.
- **향후 채택 기준** · Case와 고정 ID 상인을 별도로 비교해 재기동 뒤 의도한 상품만 한 번 반영되고, Ledger 내보내기·과제 잠금·재고·다른 상인의 가격에 차이가 없어야 한다.

<a id="held-c13"></a>
### C13 · 건강 화면의 부위별 방어력과 장비 내구도

**기능 차이.** [Armor Tweaks 1.1.0 · 빌드 16237](https://sp-mod.com/mod/3355/armor-tweaks)은 `ArmorHealthReadout`을 제거하고 GUID를 바꿨다. 기존 [건강 화면 기록](CANDIDATES-SOFT-ARMOR-SWAP.md)과 한글 사전의 ‘부위별 방어력 표시’는 머리·가슴·배·팔다리를 덮는 **방어력 합계**다. 구판 동작을 단순히 ‘방어판 내구 표시’라고 부르면 대체 범위를 과대평가하게 된다.

- **대체 후보** · 제작자가 안내한 [Show Me The Plates #3410](https://sp-mod.com/mod/3410/show-me-the-plates) [1.2.0 · 빌드 16334](https://sp-mod.com/api/v0/mod/3410/versions?filter%5Bversion%5D=1.2.0&include=dependencies)는 4.1 계열 클라이언트 플러그인이다. 방어판·헬멧 인서트 등의 개별 내구도, 파손 경고, 아이콘 표시를 제공한다. 신체 부위별 합계와 같은 위치·계산을 원한다면 1.0.0이 우선이다. 패널 방식으로 충분할 때에만 1.1.0과 대체재 조합을 검토한다.
- **설정·한글** · 기존 `kommie.armortweaks` CFG·사전 7/7키를 원형 보관한다. 새 `com.kommie.armortweaks`에는 중첩·소프트 아머 교체·장비 정비 모두 켜짐, `ExtraAbsorption=0`, `CarryToShot=true`, `DebugLog=false`의 6개와 해당 번역만 대응시킨다. 사전 파일명과 내부 `guid` 모두 맞아야 한다. 서버 `ArmorTweaks/config.json`의 교체·정비도 켜짐이다. 대체재 `com.showmetheplates.cfg`는 별도 설정이며 한국어·패널 배치는 확인되지 않았다. 기존 ArmorInfoPlus·Armor Expert·Armor Class Icon과 표시가 겹칠 수 있다.
- **자체 제작 가능성** · 중간 난도다. 구판의 `HealthPanelPatch`가 연결하던 건강 화면에 읽기 전용 표시 모듈을 별도로 두고 기존 한국어 항목을 옮기는 방안이다. 장착·파손·수리·중첩 때 원래 합계와 같아야 한다. 장비 슬롯과 서버의 피해 계산은 변경 대상에서 제외한다. 구판 DLL과 신판 DLL을 동시에 올려 기능 하나를 되살리는 방식은 중복 패치 위험이 있다.
- **향후 채택 기준** · 결속 모드이므로 동일 시점 프로필·장착품·서버 설정이 필요하다. 소프트 아머 탈착, 부위별 수치, 장비 내구 및 재접속 후 장착 상태가 유지돼야 한다. 대체재의 표시 방식 변경을 허용하지 않으면 기존판을 유지한다.

<a id="held-b02"></a>
### B02 · 음원 경로와 아드레날린 복원을 분리

**서로 다른 두 문제.** [Bring Back Concussion 1.4.0 · 빌드 16732](https://sp-mod.com/api/v0/mod/2550/versions?filter%5Bversion%5D=1.4.0&include=dependencies)에서 음원은 `Resources/brownian.ogg`에 있지만 `BrownianNoise.FindClipFile`이 반환한 경로는 폴더에서 끝났다. S03의 404와 일치한다. 아드레날린 옵션 두 개는 별도로 등록이 없어졌다. 구판의 `ConcussionPatch`와 `RollForAdrenalineValues`는 머리 피격 시 스트레스 저항에 따른 확률로 진통 효과를 준다. 재다운로드나 CFG 복사만으로 두 동작을 복구하기 어렵다.

- **기존판 유지 조건** · `com.harmonyzt.BringBackConcussion`의 기존 22/22키를 보관한다. 강도 0.75, 지속 5초, 이명 꺼짐, 패닉 켜짐, 폭발 반경 7, 소리 회복 6초, 아드레날린 켜짐·10초를 기준으로 삼는다. 현재 [Effects Manager Framework #3123](https://sp-mod.com/api/v0/mod/3123/versions) 1.2.0은 그대로 둔다. 1.4.0의 일부 흐림 옵션 설명에 적힌 1.3 이상은 조회한 4.1 계열 배포 목록에서 확인되지 않았다. 5용 2.x를 섞지 않는다.
- **중간판·대체 후보** · [1.3.1 · 빌드 16609](https://sp-mod.com/api/v0/mod/2550/versions?filter%5Bversion%5D=1.3.1)는 폴더 오타와 선택 의존성 관련 초기화 수정이 명시됐다. 1.4.0의 경로 오류와 구판의 아드레날린 보존을 모두 해결했다는 근거는 없다. [Under Fire – Adrenaline #3147](https://sp-mod.com/mod/3147/under-fire-adrenaline) [1.0.1 · 빌드 16549](https://sp-mod.com/api/v0/mod/3147/versions?filter%5Bversion%5D=1.0.1&include=dependencies)는 #3123이 필요하며 피격·근접 탄환에 반응한다. 기존 머리 피격 확률·10초·한국어와의 일치는 미확인이다. 1.2.2에 겹쳐 쓰면 효과 중첩 우려가 있고 음원 경로도 해결하지 못한다. [Get Concussed #1804](https://sp-mod.com/api/v0/mod/1804/versions)는 3.x용, [Real Sound Simulation #3367](https://sp-mod.com/api/v0/mod/3367/versions?filter%5Bversion%5D=0.9.3&include=dependencies)은 4.1.6용 0.9.3도 #2550에 의존해 단독 대체재에서 제외한다.
- **자체 제작 가능성** · [제작자 소스](https://github.com/harmonyzt/BringBackConcussion)와 대상 빌드의 일치 여부를 먼저 가린다. 음원 파일 경로 보정은 범위가 작다. 기존 스트레스 저항 확률·발동 조건·지속·해제를 별도로 복원하는 작업은 중간 이상 난도다. 다른 모드가 효과를 이미 부여하면 이중 발동하지 않도록 책임을 한쪽으로 한정한다. 구판 단일 DLL과 신판 폴더를 함께 두지 않는다.
- **한글·향후 채택 기준** · 기존 22개 중 삭제된 2개는 독립 기능이 복원될 때만 다시 연결한다. 시험용 신규 번역 31개는 보관 자료이며 실사용 사전에 반영하지 않았다. 추후에는 소리 로드 오류 해소, 기존 아드레날린 10초, 이명 꺼짐과 회복 뒤 시청각 효과 해제를 따로 판정한다.

<a id="held-b04"></a>
### B04 · 지도 확장의 명시적 비호환

**확장 유지가 우선이면 1.2.1로 고정한다.** [Dynamic Maps 1.3.0 배포 내역](https://sp-mod.com/api/v0/mod/1431/versions?filter%5Bversion%5D=1.3.0)에 이미 Extended 비호환이 명시됐다. [1.3.1 · 빌드 16474](https://sp-mod.com/api/v0/mod/1431/versions?filter%5Bversion%5D=1.3.1)의 DLL도 `com.blackhawk.dynamicmapsextended`를 차단한다. [Extended 2.5.2](https://sp-mod.com/mod/3097/dynamicmaps-extended)는 Dynamic Maps와 Map Variants를 요구한다. S04에서는 기본 지도·확장·자체 마커 세 개가 함께 로드되지 않았다. 1.3.0으로만 내리거나 파일명·순서를 바꾸는 방법은 해법이 아니다.

- **현재 보존 범위** · 본체 83/83키, Extended 58/58키, Map Variants 3/3키, 자체 ‘모드 세력 표시’ 켜짐을 한 묶음으로 본다. 본체 서버의 아군·적·보스·스캐브 마커 4개 허용, 층 이동·줌·중앙 정렬 단축키, 세력별 색과 역할, 등대·인터체인지 Vanilla 선택도 포함한다. 자체 플러그인의 토글은 한국어로 직접 등록된다. 시험용 본체 신규 번역 12개는 별도 보관한다.
- **확장을 대체할 때** · 본체 1.3.1과 Extended를 함께 쓰지 않는 구성이 전제다. [Acid’s Addon #213](https://sp-mod.com/addon/213/acids-addon-for-dynamic-maps) [1.0.0](https://sp-mod.com/api/v0/addon/213/versions)은 본체 `~1.3.0` 대상이며 인터체인지 백포트 지도를 제공한다. 기존 [Satellite 2.0.2](https://sp-mod.com/mod/3373/satellite)와 애드온 200~203은 웹에서 쇄빙선·인터체인지·연구소·등대 지도를 보완한다. Extended의 Factory Classic, LabsBoiler, 쇄빙선 16층 선택과 아트, 세력별 색·모양을 게임 내 미니맵에 그대로 제공한다는 근거는 없다. S06에서 보스 응답 차이가 남은 3종은 별도 확인 대상이다.
- **자체 제작 가능성** · [기존 마커 소스](../src/DynamicMapsFactionMarkers/README.md)의 `TryAddMarker(IPlayer)`, `ShouldShowCategory(string)`, `ModdedMapScreen.ReadConfig()`와 `_lastMapView`·`_playerMarkers`·`_dynamicMarkerProviders`가 양쪽 DLL에 남아 있다. 자체 마커를 이식할 여지는 있다. 다만 1.3 계열의 본지도·미니맵 분리와 비기본 봇 공통 표시 때문에 중복·갱신 누락은 미확인이다. 지도 데이터·층·좌표 이식은 마커와 별개로 난도가 높다. [공식 본체 소스](https://github.com/mpstark/SPT-DynamicMaps)의 애드온 구조를 우선 검토하고 비호환 선언만 지우는 접근은 제외한다.
- **향후 채택 기준** · 새 조합에서도 역할 33개, 층별 위치·마커·세력 토글·확대·변형 지도가 보존돼야 한다. 58개 확장 설정은 대응표가 생길 때까지 원본으로 보관한다. 복구 범위는 게임 플러그인, 서버 폴더, `EscapeFromTarkov_Data/Managed`의 `Unity.InternalAPIEngineBridge.003.dll`과 `Unity.VectorGraphics.dll`까지다.

### 재개 시 공통 원칙

1. 33개가 반영된 현행 조합을 새로 복제하고, 해당 시점의 설정·사전·프로필·DB와 연동 파일을 묶어 보관한다. 33개 업데이트 **이전**의 `before-live-1230`을 이 4개만의 새 복귀점으로 쓰면 그 이후 변경까지 잃을 수 있다.
2. 보존 기준은 `BepInEx/config/<GUID>.cfg`와 `BepInEx/plugins/SptKoreanConfig/lang/<GUID>.json`의 섹션·키·형식·값·설명이다. 대체재의 신규 GUID와 자체 UI 문구는 따로 대조한다. 사전이 있어도 삭제된 기능은 돌아오지 않는다.
3. 대체재·패치안은 가능성 평가다. 이번 조사에서 모드 파일을 내려받거나 빌드·실행하지 않았다. 공개 저장소의 기본 브랜치와 4.1.6용 배포본의 소스 일치, 패치 재배포 조건, 새 조합의 기능·한국어·재접속은 미확인이다. [이전 문제와 복구 절차](fixes/2026-12-29-spt-416-trial.md) 참조.

[13단계 순서](#steps37) · [실사용 처리표](audit/2026-12-30-live.md) · [문서 색인](README.md)

<a id="order416"></a>
## 48개 상향 후보의 검토 결과

A~C는 [단계별 순서표](#steps37)와 연결하는 참조 번호다. D~F의 번호는 보류 목록 안의 참조 번호다. **A~E의 대상 빌드는 Forge 검증 통과, F는 검증 실패**다. 버전 링크는 해당 버전의 상세 응답으로 연결된다. 결속은 Forge의 현재 표시, 설정은 보관 원본과 다른 파일 수, 별도는 같은 경로의 원본이 없는 파일 수다. 대시는 이 세 표시가 없는 경우다. 별도 저장한 프리셋과 번역도 보존해야 한다.

### A · 먼저 비교 8건

| 순번 | ID · 모드 | 기록 → 4.1.6용 | 빌드 · SPT 범위 | 보존 | 확인 사항 |
| --- | --- | --- | --- | --- | --- |
| A01 | [3207 Better BepInEx](https://sp-mod.com/mod/3207/better-bepinex) | 1.0.4 → [1.1.0](https://sp-mod.com/api/v0/mod/3207/versions?filter%5Bversion%5D=1.1.0&include=dependencies) | 33045 · `~4.1.0` | — | F12 백분율 직접 입력과 SptKoreanConfig 한글화·단축키를 우선 확인 |
| A02 | [1342 UI Fixes](https://sp-mod.com/mod/1342/ui-fixes) | 6.0.4 → [6.0.5](https://sp-mod.com/api/v0/mod/1342/versions?filter%5Bversion%5D=6.0.5&include=dependencies) | 33292 · `~4.1.0` | — | Discarder 5.0.0과 다중 선택·일괄 이동, 상인 탭 기억 확인. UI Fixes 7은 5용 |
| A03 | [3158 Briefing](https://sp-mod.com/mod/3158/briefing) | 1.2.0 → [1.2.1](https://sp-mod.com/api/v0/mod/3158/versions?filter%5Bversion%5D=1.2.1&include=dependencies) | 16203 · `4.1.6` | — | #3054 Quest Codex 1.12.0은 설치 기록과 일치. 목표 수 초과와 번역 누락 확인 |
| A04 | [3007 Breakout Outlines](https://sp-mod.com/mod/3007/breakout-outlines) | 1.2.0 → [1.3.1](https://sp-mod.com/api/v0/mod/3007/versions?filter%5Bversion%5D=1.3.1&include=dependencies) | 32788 · `~4.1` | — | 장착 후 외곽선 잔상 확인. Quest Checkmarks는 선택 연동이므로 추가 전제에서 제외 |
| A05 | [3131 Name Plate](https://sp-mod.com/mod/3131/name-plate) | 1.1.0 → [1.3.0](https://sp-mod.com/api/v0/mod/3131/versions?filter%5Bversion%5D=1.3.0&include=dependencies) | 33442 · `~4.1.0` | — | 이름표·아이콘·애니메이션과 한국어 표시 확인. 4.1용 선택 |
| A06 | [3194 OpenBarters](https://sp-mod.com/mod/3194/openbarters) | 1.1.3 → [1.2.0](https://sp-mod.com/api/v0/mod/3194/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 16163 · `~4.1.0` | — | 교환 요구 칸 표시와 같은 품목의 필요 수량·제출 결과 대조 |
| A07 | [2589 Mag Retention Reload](https://sp-mod.com/mod/2589/mag-retention-reload) | 1.3.0 → [1.3.1](https://sp-mod.com/api/v0/mod/2589/versions?filter%5Bversion%5D=1.3.1&include=dependencies) | 16146 · `~4.1.0` | — | 탄창 배치 연동 변경. 전술·긴급 재장전과 빈 칸 부족 시 탄창 행방 확인 |
| A08 | [2643 Magazine Check Interrupt](https://sp-mod.com/mod/2643/magazine-check-interrupt) | 1.1.1 → [2.0.0](https://sp-mod.com/api/v0/mod/2643/versions?filter%5Bversion%5D=2.0.0&include=dependencies) | 33499 · `~4.1.2` | — | 대체 재장전 애니메이션과 탄창 확인 취소 검증. 4.1 파일 구분 |

### B · 연동 확인 10건

| 순번 | ID · 모드 | 기록 → 4.1.6용 | 빌드 · SPT 범위 | 보존 | 확인 사항 |
| --- | --- | --- | --- | --- | --- |
| B01 | [3123 Effects Manager Framework](https://sp-mod.com/mod/3123/effects-manager-framework) | 1.1.0 → [1.2.0](https://sp-mod.com/api/v0/mod/3123/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 16731 · `~4.1` | — | 효과 프레임워크부터 단독 확인. #3121 부상 효과와 화면 중첩 검사 |
| B02 | [2550 Bring Back Concussion](https://sp-mod.com/mod/2550/bring-back-concussion) | 1.2.2 → [1.4.0](https://sp-mod.com/api/v0/mod/2550/versions?filter%5Bversion%5D=1.4.0&include=dependencies) | 16732 · `~4.1` | — | #3123 안정화 뒤 총성·폭발·피격 시 먹먹함과 복구 확인. 순서는 시험 편의 |
| B03 | [2879 WebOverlay](https://sp-mod.com/mod/2879/weboverlay) | 1.12.0 → [1.16.0](https://sp-mod.com/api/v0/mod/2879/versions?filter%5Bversion%5D=1.16.0&include=dependencies) | 33652 · `~4.1.0` | — | #3072 Combat Log 오버레이 확인. Vuplex 엔진은 5 전용이므로 이 기능만으로 갱신할 이유는 없음 |
| B04 | [1431 Dynamic Maps](https://sp-mod.com/mod/1431/dynamic-maps) | 1.2.1 → [1.3.1](https://sp-mod.com/api/v0/mod/1431/versions?filter%5Bversion%5D=1.3.1&include=dependencies) | 16474 · `~4.1` | — | 자체 DynamicMapsFactionMarkers와 #3097의 아이콘·진영·줌 확인 |
| B05 | [3040 Map Variants](https://sp-mod.com/mod/3040/map-variants) | 1.1.0 → [1.2.1](https://sp-mod.com/api/v0/mod/3040/versions?filter%5Bversion%5D=1.2.1&include=dependencies) | 16330 · `~4.1.3` | — | #3097과 로딩 화면 아트·변형 맵 확인. #1431 변경과 분리 |
| B06 | [1426 UnityToolkit](https://sp-mod.com/mod/1426/unitytoolkit) | 2.0.2 → [2.0.3](https://sp-mod.com/api/v0/mod/1426/versions?filter%5Bversion%5D=2.0.3&include=dependencies) | 16828 · `4.1.6` | — | 로딩 재개 시점 보정. #3022·#2937·#2866·#3125의 구형 패치가 함께 로드되는지 확인 |
| B07 | [2422 Foldables](https://sp-mod.com/mod/2422/foldables) | 1.1.1 → [2.0.1](https://sp-mod.com/api/v0/mod/2422/versions?filter%5Bversion%5D=2.0.1&include=dependencies) | 34061 · `~4.1.2` | — | #1342 6.0.5에서 레이드 중 접이식 격자 확인. 7.0.0 연동과 #3322 경고는 5용 |
| B08 | [2834 Ultimate Trader Assort Editor](https://sp-mod.com/mod/2834/ultimate-trader-assort-editor) | 2.1.1 → [2.2.0](https://sp-mod.com/api/v0/mod/2834/versions?filter%5Bversion%5D=2.2.0&include=dependencies) | 16625 · `~4.1` | — | TraderListView·Trader Search와 다중 선택·상점 새로고침 후 어소트 보존 확인 |
| B09 | [1479 Raid Review](https://sp-mod.com/mod/1479/raid-review) | 1.10.0 → [1.11.0](https://sp-mod.com/api/v0/mod/1479/versions?filter%5Bversion%5D=1.11.0&include=dependencies) | 16297 · `~4.1.6` | 별도 8 | SQLite 이력과 legacy DLL 보존. 이전 기록 열기·새 레이드 기록·재생 대조 |
| B10 | [3373 Satellite](https://sp-mod.com/mod/3373/satellite) | 1.0.1 → [2.0.2](https://sp-mod.com/api/v0/mod/3373/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 33889 · `~4.1.0` | 별도 1 | 4.1용 파일로 addon200~203 지도별 좌표·층·기록을 확인. 5용 본체와 구분 |

### C · 기능별 격리 시험 19건

| 순번 | ID · 모드 | 기록 → 4.1.6용 | 빌드 · SPT 범위 | 보존 | 확인 사항 |
| --- | --- | --- | --- | --- | --- |
| C01 | [2706 ORBIT 3.0](https://sp-mod.com/mod/2706/orbit) | 3.1.1 → [3.6.0](https://sp-mod.com/api/v0/mod/2706/versions?filter%5Bversion%5D=3.6.0&include=dependencies) | 32864 · `~4.1.6` | 별도 17 | #902 1.5.0·#827 1.9.0·#791 4.5.1 유지. STM·봇 휴면·탈출·프리셋과 원본 미대조 경로 17개 확인 |
| C02 | [1619 Lots of Loot Redux](https://sp-mod.com/mod/1619/lots-of-loot-redux) | 4.2.2 → [5.0.0](https://sp-mod.com/api/v0/mod/1619/versions?filter%5Bversion%5D=5.0.0&include=dependencies) | 33071 · `~4.1.0` | 설정 2 | 설정 2개 대조. Loose 맵별 값과 Static 1.5·MarkedRoom 2·RefRoom 1 및 오버레이 꺼짐 보존 |
| C03 | [2844 Ultimate Flea](https://sp-mod.com/mod/2844/ultimate-flea) | 1.3.2 → [1.3.3](https://sp-mod.com/api/v0/mod/2844/versions?filter%5Bversion%5D=1.3.3&include=dependencies) | 16739 · `~4.1.0` | 결속 · 설정 7 | 설정 7개 대조. 레벨·거래 잠금 해제와 기존 가격 범위·AIOTrader 예외 재검증 |
| C04 | [1283 Trader Modding And Improved Weapon Building](https://sp-mod.com/mod/1283/trader-modding-and-improved-weapon-building) | 2.1.2 → [3.0.0](https://sp-mod.com/api/v0/mod/1283/versions?filter%5Bversion%5D=3.0.0&include=dependencies) | 33312 · `4.1.X` | 결속 | #1300 기능 내장. 단독 조합의 부품 검색·조립·구매·능력치 확인 후 중복 처리 판단 |
| C05 | [2383 Skills Extended](https://sp-mod.com/mod/2383/skills-extended) | 3.1.4 → [4.0.0](https://sp-mod.com/api/v0/mod/2383/versions?filter%5Bversion%5D=4.0.0&include=dependencies) | 33892 · `~4.1.0` | 결속 | 모드 번호 4.0.0의 4.1용 빌드. 기존 스킬·XP 보존 확인. 5 전용 수정은 효과 산정에서 제외 |
| C06 | [2144 Skill Distribution](https://sp-mod.com/mod/2144/skill-distribution) | 1.3.0 → [2.0.2](https://sp-mod.com/api/v0/mod/2144/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 32913 · `~4.1.6` | — | 서버·게임 모듈 짝 확인. #2383과 분리해 스킬 배분·재접속 뒤 잔여점 대조 |
| C07 | [2652 Fair Progression](https://sp-mod.com/mod/2652/fair-progression) | 1.1.0 → [1.2.0](https://sp-mod.com/api/v0/mod/2652/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 16208 · `~4.1.6` | — | 추가 과제 XP와 상인별 보상표 대조. #2144와 같은 시험에서 배율 동시 변경 금지 |
| C08 | [3326 Hideout Interiors](https://sp-mod.com/mod/3326/hideout-interiors) | 1.0.0 → [1.2.0](https://sp-mod.com/api/v0/mod/3326/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 16684 · `~4.1.0` | — | 배치·숨김 상태 보존 확인. 안내는 1.1.0에서의 이전 기준이라 현재 1.0.0부터의 경로와 구형 #3353 연동을 먼저 확인 |
| C09 | [2930 ECOTI - Enhanced Clip-On Thermal Imager](https://sp-mod.com/mod/2930/ecoti-enhanced-clip-on-thermal-imager) | 3.5.1 → [4.0.4](https://sp-mod.com/api/v0/mod/2930/versions?filter%5Bversion%5D=4.0.4&include=dependencies) | 33739 · `~4.1.3` | 결속 · 설정 1 | 설정 1개와 예전 오류 대조. 레이드 후 그래픽 메모리·열상 전환·GogglesWheel 확인 |
| C10 | [954 Borkel's Realistic Night Vision Goggles (NVGs and T-7)](https://sp-mod.com/mod/954/borkels-realistic-night-vision-goggles-nvgs-and-t-7) | 3.0.4 → [3.0.5](https://sp-mod.com/api/v0/mod/954/versions?filter%5Bversion%5D=3.0.5&include=dependencies) | 33527 · `~4.1.0` | 결속 | #2930 검증 뒤 야시경별 렌더링과 부착형 광학 장비를 별도 비교 |
| C11 | [3099 ReflectSix](https://sp-mod.com/mod/3099/reflectsix) | 1.0.2 → [1.0.3](https://sp-mod.com/api/v0/mod/3099/versions?filter%5Bversion%5D=1.0.3&include=dependencies) | 16089 · `4.1.6` | — | SSR 비활성 옵션과 프레임·반사 품질 확인. 다른 Six 계열은 고정 |
| C12 | [3221 TraceSix - Full Raytracing and Voxel GI](https://sp-mod.com/mod/3221/tracesix-full-raytracing-and-voxel-gi) | 1.0.1 → [1.1.0](https://sp-mod.com/api/v0/mod/3221/versions?filter%5Bversion%5D=1.1.0&include=dependencies) | 16087 · `4.1.6` | — | 배포 설명에 설정 초기화 안내. 현행 설정 기록 후 같은 지도에서 광원·프레임·VRAM 비교 |
| C13 | [3355 Armor Tweaks and Additions](https://sp-mod.com/mod/3355/armor-tweaks) | 1.0.0 → [1.1.0](https://sp-mod.com/api/v0/mod/3355/versions?filter%5Bversion%5D=1.1.0&include=dependencies) | 16237 · `4.1.x` | 결속 | ArmorHealthReadout 제거. 건강 화면의 부위별 방어력 합계 누락과 기존 장비·방어구 슬롯 확인 |
| C14 | [2908 Tarkin's Hideout Cat](https://sp-mod.com/mod/2908/tarkins-hideout-cat) | 1.1.1 → [1.1.2](https://sp-mod.com/api/v0/mod/2908/versions?filter%5Bversion%5D=1.1.2&include=dependencies) | 16270 · `~4.1.0` | — | 은신처 소리와 장식 표시 확인. 인테리어 변경과 분리 |
| C15 | [3166 Arena Map Port](https://sp-mod.com/mod/3166/arena-map-port) | 0.6.0 → [1.0.1](https://sp-mod.com/api/v0/mod/3166/versions?filter%5Bversion%5D=1.0.1&include=dependencies) | 32998 · `~4.1.0` | — | 0.6.0 출발. 1.0.0 전용 소형 핫픽스는 대상 밖. 전체판의 공간·로딩·종료 정지 여부 확인 |
| C16 | [3156 GF2 Skin Pack](https://sp-mod.com/mod/3156/gf2-skin-pack) | 1.2.4 → [1.2.5](https://sp-mod.com/api/v0/mod/3156/versions?filter%5Bversion%5D=1.2.5&include=dependencies) | 16224 · `4.1.6` | — | #1277은 ZIP·게임 1.0.8과 서버 1.1.0 구분. #2310 3.0.7 유지. 캐릭터 선택·외형 저장 대조 |
| C17 | [3022 Manimal's 1.0 Lighthouse Rework Backport](https://sp-mod.com/mod/3022/manimals-10-lighthouse-rework-backport) | 1.0.7 → [1.0.8](https://sp-mod.com/api/v0/mod/3022/versions?filter%5Bversion%5D=1.0.8&include=dependencies) | 16318 · `~4.1.6` | — | #1426 2.0.3 확인 뒤 #2310·#2512 고정. 등대 전용 패치가 다른 지도에 남는지 확인 |
| C18 | [2864 Manimal's CS Gas](https://sp-mod.com/mod/2864/manimals-cs-gas) | 2.0.1 → [2.1.0](https://sp-mod.com/api/v0/mod/2864/versions?filter%5Bversion%5D=2.1.0&include=dependencies) | 16236 · `~4.1.6` | 결속 | #2310·#2512 고정. 방독면 화면 효과와 현재 Icebreaker 1.2.4의 가스 동작·장비 점검 |
| C19 | [3332 Prestige Perks](https://sp-mod.com/mod/3332/prestige-perks) | 0.1.10 → [0.1.11](https://sp-mod.com/api/v0/mod/3332/versions?filter%5Bversion%5D=0.1.11&include=dependencies) | 16225 · `4.1.6` | — | #2540과 기존 자체 전송 패치 유지 조건. 복제 프로필로 전송품·코인·보너스 중복과 소실 확인 전 실사용 제외 |

### D · 중복·실익 재검토 2건

| 순번 | ID · 모드 | 기록 → 4.1.6용 | 빌드 · SPT 범위 | 보존 | 확인 사항 |
| --- | --- | --- | --- | --- | --- |
| D01 | [1300 Modding Stats Helper - by wara](https://sp-mod.com/mod/1300/modding-stats-helper-by-wara) | 1.2.0 → [2.0.0](https://sp-mod.com/api/v0/mod/1300/versions?filter%5Bversion%5D=2.0.0&include=dependencies) | 33314 · `4.1.X` | 결속 | #1283 3.0.0 채택 시 독립 기능이 중복. 별도 갱신 제외 후 기존 조합과 비교 |
| D02 | [2386 Use Items Anywhere](https://sp-mod.com/mod/2386/use-items-anywhere) | 2.1.6 → [3.0.2](https://sp-mod.com/api/v0/mod/2386/versions?filter%5Bversion%5D=3.0.2&include=dependencies) | 33897 · `~4.1.0` | — | 배포 설명상 4.1.x 변경 없음. UI Fixes와 상호작용 문제가 있을 때 재검토 |

### E · 선행 조건 보류 5건

| 순번 | ID · 모드 | 기록 → 4.1.6용 | 빌드 · SPT 범위 | 보존 | 확인 사항 |
| --- | --- | --- | --- | --- | --- |
| E01 | [3353 Hideout Last Stand](https://sp-mod.com/mod/3353/hideout-last-stand) | 0.3.1 → [1.0.4](https://sp-mod.com/api/v0/mod/3353/versions?filter%5Bversion%5D=1.0.4&include=dependencies) | 32853 · `~4.1.0` | 결속 · 별도 1 | #3326 1.2.0과 현재 목록에 없는 #3257 1.5.0 이상 필요. 1.5.1 권장. 0.3.1 방어전 저장 상태 이전 미확인 |
| E02 | [1453 Make Shotguns Great Again!](https://sp-mod.com/mod/1453/make-shotguns-great-again) | 1.20.0 → [1.23.0](https://sp-mod.com/api/v0/mod/1453/versions?filter%5Bversion%5D=1.23.0&include=dependencies) | 32897 · `~4.1.6` | 결속 | 현재 목록에 없는 #1898 Lots of Ammo 2.0.1이 반환됨. #2310 3.0.7과 탄약·산탄총 부품·프리셋 대조 선행 |
| E03 | [2195 ECOT - Eukyre's Consortium of Things](https://sp-mod.com/mod/2195/ecot-eukyres-consortium-of-things) | 2.0.1 → [2.0.2](https://sp-mod.com/api/v0/mod/2195/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 16433 · `^4.1.6` | 결속 | #2310 3.0.8 미결정. #1263 5.0.4도 후보로 반환되나 검증 실패. 5.0.3 조합의 실제 수용 여부 미확인 |
| E04 | [2866 MANIMAL'S ICEBREAKER BACKPORT](https://sp-mod.com/mod/2866/manimals-icebreaker-backport) | 1.2.4 → [1.2.5](https://sp-mod.com/api/v0/mod/2866/versions?filter%5Bversion%5D=1.2.5&include=dependencies) | 16430 · `~4.1.6` | — | #2310 3.0.8 미결정. #1426·#2864 등 9개 직접 연결과 자체 경계 패치 확인 필요. 1.2.6은 4.1.7부터 |
| E05 | [3035 Russian Special Forces Pack](https://sp-mod.com/mod/3035/russian-special-forces-pack) | 2.0.1 → [2.0.2](https://sp-mod.com/api/v0/mod/3035/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 16213 · `4.1.6` | 결속 | #2310 3.0.8 미결정. 제작자가 구버전 정리를 요구하므로 기존 파일·추가 무기 보존 범위가 불명확한 상태에서 덮어쓰기 제외 |

### F · 빌드 검증 실패 4건

| 순번 | ID · 모드 | 기록 → 4.1.6용 | 빌드 · SPT 범위 | 보존 | 확인 사항 |
| --- | --- | --- | --- | --- | --- |
| F01 | [2567 CloudSix - Volumetric Clouds](https://sp-mod.com/mod/2567/cloudsix-volumetric-clouds) | 4.0.3 → [4.0.4](https://sp-mod.com/api/v0/mod/2567/versions?filter%5Bversion%5D=4.0.4&include=dependencies) | 16088 · `4.1.6` | — | 대상 빌드 실패. 기존 4.0.3도 현행 공개 표시상 실패. 그래픽 설정 유지 |
| F02 | [1939 BETTER ATTACHMENTS](https://sp-mod.com/mod/1939/better-attachments) | 4.1.5 → [4.1.6](https://sp-mod.com/api/v0/mod/1939/versions?filter%5Bversion%5D=4.1.6&include=dependencies) | 32890 · `4.1.6` | 결속 | 대상 빌드 실패. 기존 4.1.5도 현행 공개 표시상 실패. 결속 부품·장착 무기 보존 |
| F03 | [1263 Epic's All in One](https://sp-mod.com/mod/1263/epics-all-in-one) | 5.0.3 → [5.0.5](https://sp-mod.com/api/v0/mod/1263/versions?filter%5Bversion%5D=5.0.5&include=dependencies) | 16771 · `~4.1.6` | 결속 | 5.0.5와 5.0.4 모두 검증 실패. 5.0.3은 통과 표시. #2195와 함께 유지 |
| F04 | [2500 Wishlist Extended](https://sp-mod.com/mod/2500/wishlist-extended) | 1.2.0 → [1.2.1](https://sp-mod.com/api/v0/mod/2500/versions?filter%5Bversion%5D=1.2.1&include=dependencies) | 16377 · `~4.1` | — | 빌드 실패. 현행 1.2.0과 PluginLocales 번역 및 물물교환 캐시 유지 |

<a id="exceptions416"></a>
## 버전 역전 7건과 판단 유보 16건

| 구분 | ID · 모드 | 설치 기록 | 4.1.6용 | 판단 |
| --- | --- | --- | --- | --- |
| 기존 ID 404 | [3014 Ref Rework](https://sp-mod.com/mod/3014) | 1.0.0 | — | 기존 상세 API에서 404. 현재 번호 유지 |
| 기존 ID 404 | [3011 Show Me The Money (Item Pricing) (4.1.x)](https://sp-mod.com/mod/3011) | 3.0.2 | — | 기존 상세 API에서 404. 현재 번호 유지 |
| 기존 ID 404 | [3317 T Override [SP CHEAT]](https://sp-mod.com/mod/3317) | 1.4.3 | — | 기존 상세 API에서 404. 현재 번호 유지 |
| 기존 ID 404 | [3005 Trader Level Requirements Editor](https://sp-mod.com/mod/3005) | 1.1.0 | — | 기존 상세 API에서 404. 현재 번호 유지 |
| 버전 역전 | [2931 ASBP - Acid's Scalable BepinEx Panel](https://sp-mod.com/mod/2931/asbp-acids-scalable-bepinex-panel) | 1.0.1 | 1.0.0 | 설치 번호의 공개 범위가 ~4.0이다. ASBP와 F12 동작 확인 후 비교 |
| 버전 역전 | [2531 Better Thermal & Night Vision](https://sp-mod.com/mod/2531/better-thermal-night-vision) | 2.1.1 | 2.1.0 | 설치 번호의 공개 범위는 4.1.7이다. 실제 배포 파일과 로그 대조 전 하향 제외 |
| 버전 역전 | [2719 No Aim Swing](https://sp-mod.com/mod/2719/no-aim-swing) | 1.2.0 | 1.1.0 | 설치 번호의 공개 범위는 4.1.7이다. 실제 배포 파일과 로그 대조 전 하향 제외 |
| 버전 역전 | [3100 POMSix](https://sp-mod.com/mod/3100/pomsix) | 1.0.2 | 1.0.1 (검증 실패) | 설치 번호의 공개 범위는 4.1.7이다. 실제 배포 파일과 로그 대조 전 하향 제외 |
| 버전 역전 | [2623 Refined Flea Offer List](https://sp-mod.com/mod/2623/refined-flea-offer-list) | 1.2.0 | 1.1.0 | 설치 번호의 공개 범위는 4.1.7이다. 실제 배포 파일과 로그 대조 전 하향 제외 |
| 버전 역전 | [2556 Repair Skill Extension](https://sp-mod.com/mod/2556/repair-skill-extension) | 1.4.1 | 1.4.0 | 설치 번호의 공개 범위는 4.1.7이다. 실제 배포 파일과 로그 대조 전 하향 제외 |
| 버전 역전 | [1277 WTT - Head and Voice Selector](https://sp-mod.com/mod/1277/wtt-head-and-voice-selector) | 1.1.0 | 1.0.8 | 설치 기록은 서버 1.1.0, 기존 ZIP·클라이언트는 1.0.8. #3156 선행 버전을 파일별로 판단 |
| 외부 배포 | [gh-gamepanelhud-port Game Panel HUD (SPT 4.1.6 포팅본, KmyTarkovApi 2.0.0 포함)](https://arca.live/b/tarkovspt/185302366) | 4.1.6-port | — | 설치한 한국어 포팅본의 후속 4.1.6판 미확인. 내장 KmyTarkovApi 2.0.0과 한 묶음 |
| 외부 배포 | [gh-portabletraders PortableTraders (GitHub)](https://github.com/wangbofan/SPT-PortableTraders) | 1.1.0 | — | 원 저장소 1.1.0 대조. 현재 번호 유지 |
| 외부 배포 | [gh-quicktraderloadtimes Quick Trader Load Times (GitHub)](https://github.com/JoelHauser/QuickTraderLoadTimes) | 1.0.0 | — | 원 저장소 1.0.0 대조. 현재 번호 유지 |
| 외부 배포 | [nexus-vanillatradersrework VanillaTradersRework-Reloaded (Nexus)](https://www.nexusmods.com/escapefromtarkov/mods/10) | 1.0.0 | — | Nexus 후속 버전 미확인. 초상화·파일 경로 유지 |
| 지도 애드온 | [addon200 Satellite - Icebreaker Map](https://sp-mod.com/addon/200) | 1.0.0 | — | #3373 본체와 좌표·층 검증. 애드온 자체의 새 배포판 미확인 |
| 지도 애드온 | [addon201 Satellite - Interchange Backport Map](https://sp-mod.com/addon/201) | 1.0.0 | — | #3373 본체와 좌표·층 검증. 애드온 자체의 새 배포판 미확인 |
| 지도 애드온 | [addon203 Satellite - Lighthouse Backport Map](https://sp-mod.com/addon/203) | 1.0.0 | — | #3373 본체와 좌표·층 검증. 애드온 자체의 새 배포판 미확인 |
| 지도 애드온 | [addon202 Satellite - The Lab (Office) Backport Map](https://sp-mod.com/addon/202) | 1.0.0 | — | #3373 본체와 좌표·층 검증. 애드온 자체의 새 배포판 미확인 |
| 필터 밖 | [1274 Healing Autocancel](https://sp-mod.com/mod/1274/healing-autocancel) | 5.0.1 | — | 매니페스트 5.0.1, 플러그인 로그 1.1.0. 모드 번호와 SPT 번호 혼동 주의 |
| 필터 밖 | [1025 Painter](https://sp-mod.com/mod/1025/painter) | 3.0.0 | — | 3.0.1 표기는 ~4.1.0이나 필터에서 누락되고 빌드 검증 실패. 상인 데이터·결속 주의 |
| 필터 밖 | [2618 Tripwire Improvement](https://sp-mod.com/mod/2618/tripwire-improvement) | 1.1.0 | — | 4.1.6 필터에 해당 ID가 없음. 기존 1.1.0 유지 |
| 필터 밖 | [2173 VRAM Cleaner](https://sp-mod.com/mod/2173/vram-cleaner) | 1.1.0 | — | 5용 배포판으로 교체하지 않는다. 기존 4.1.6 후보를 확인하지 못함 |

동일 번호 246건의 상세 내역은 [CSV](audit/2026-12-29-spt-4.1.6-mods.csv)에 있다. **동일 번호 검증 실패**로 필터링하면 31건을 확인할 수 있다. 이는 현재 공개 빌드의 상태다. 설치한 원본 파일이 손상됐다는 판단이나 삭제 근거로 사용하지 않았다.

## 기존 구성 보존과 중단 기준

- **변경 전 자료**는 현행 4.1.6 설치본, 프로필, 설정, BepInEx 구성과 한국어 파일, 모드별 DB, 기존 배포 ZIP과 설치 기록을 한 시점으로 묶어야 한다. 12월 29일 설치 전 변경 파일 33개 중 상향 대상과 겹쳤던 것은 #1619 2개, #2844 7개, #2930 1개다. [반영 후 비교표](UPDATE-CHECK-2026-12-29.md#local-diffs)에서는 #2844와 #2930의 보존 자료를 새 배포판에 같은 경로가 없는 항목으로 분리했다. 새 기본값과 키별로 비교하고 구형 폴더를 통째로 덮지 않는다.
- **설정 보존**은 [기존 조정 기록](mod-patches/mod-pages-tuning-2026-11-18.md)을 기준으로 한다. ORBIT의 스캐브 배회 50%, main_objectives·player_scav 탈출 남은 시간 50~90%·40~70%, SAIN 탈출 동작 꺼짐을 확인한다. Ultimate Flea의 레벨 잠금과 가격 계수, [AIOTrader만 예외인 재판매 규칙](mod-patches/2736-trademarker-aiotrader-flea-exception.md)을 분리해서 대조한다.
- **한 단계씩** 진행하며 서버 → 게임 → 관련 기능 → 레이드 진입·종료 → 재접속을 확인한다. 상향 48건 중 결속 표시는 14건이다. 이 중 시험 후보 7건은 특히 계정·장비·보상·상인·과제 데이터를 비교한다. 이전 로그의 오류 수만으로 판정하지 않는다. 새 의존성 오류, 장비·수량 변화, 저장 실패, 보상 중복 또는 번역 누락이 생기면 뒤 항목을 멈추고 마지막 정상 파일과 동일 시점 프로필로 되돌리는 계획이다.
- **자체 24종**은 공개 배포 번호 비교에서 제외했다. 20종은 설치된 자체 프로젝트, 2종은 번역, 2종은 미설치 상태다. [자체 프로젝트 목록](UPDATE-CHECK-2026-12-29.md#own-current)을 기준으로 STM·한국어·슬롯·프레스티지 연동만 회귀 확인한다. 자체 코드 변경도 보류한다.

**조사 기준** · 2026-12-29 07:49~07:53 KST에 [Forge API](https://sp-mod.com/developers)에서 일반 모드 309개를 4.1.6 필터로 다시 대조했다. 공개 목록의 최근 최대 10개 버전에서 빌드별 SPT 범위와 검증 상태를 확인했다. `~4.1.`은 비교할 때만 `~4.1`로 해석했다. 이전 404 및 외부 배포는 같은 날 1차 점검 근거를 사용했다. CSV의 상향 의존 정보는 목표판 기준이며, 동일 번호는 앞선 설치 버전 조회 결과를 썼다. 버전이 낮거나 비교 불가한 경우 대상 의존성은 비워 두었다. 모든 판단은 배포 정보와 기존 기록에 근거한 사전 검토다.

<a id="risk37"></a>
## 37개 시험 후보의 충돌 가능성과 중단 기준

**배포본 확보 전 점검 · 2026-12-29 08시 KST.** A01~C19만 평가했다. 신규 패키지를 내려받지 않았으므로 확인한 범위는 기존 파일·의존성 선언·과거 로그와 목표 버전의 공개 변경 내역이다. **실행 호환성과 설정 자동 승계는 미확정**이다. D~F 11건의 보류 사유는 그대로다.

**판단 순서**는 원본 보호 → 변경 전 재현 → 한 후보만 변경 → 설정·한글·기능 시험 → 저장 후 재접속이다. A·B·C의 실제 시험 순서는 [13단계 작업표](#steps37)를 따른다. A에도 공용 화면을 바꾸는 항목이 있다. 영향도 **상 27건**은 공용 패치, 데이터·진행도, 초기화 또는 복합 기능의 이상이 다른 기능까지 번질 수 있다. **중 10건**은 주로 한 화면·효과·입력을 분리해서 확인할 수 있다. 이는 이 구성에 대한 사전 평가이며 실제 충돌 확률은 측정하지 않았다.

| 적용 전 따로 판단할 항목 | 이유와 처리 기준 |
|---|---|
| A01 Better BepInEx → A02 UI Fixes | 두 변경을 분리한다. A01에서 기존 한글 검색·초기화·검색 결과 선택을 먼저 확인한다. A02에서 다중 선택 오류가 나면 A01이 정상인 시점으로 복귀한다. |
| B04 Dynamic Maps → B05 Map Variants → C17 Lighthouse | #3097과 자체 마커가 실제로 로드되는지 확인한다. Dynamic Maps는 `EscapeFromTarkov_Data/Managed` 아래의 두 DLL도 건드리는 구성이다. 플러그인 폴더 사본만으로는 복원이 불완전하다. |
| B06 UnityToolkit → 소비 모드 | 현행 필수 선언 6개를 하나라도 확인하지 못하면 하위 모드 변경을 미룬다. 특히 C17·기존 Icebreaker·Field Attachments를 같이 교체하면 원인 분리가 어렵다. |
| B09 Raid Review → C01 ORBIT | DB와 이전 레이드 재생을 먼저 확인한다. 이어서 ORBIT를 올릴 경우 STM 팀원의 행동·탈출과 기록이 모두 정상이어야 한다. |
| C03 Ultimate Flea | 제작자가 기본 설정 파일 포함을 알렸다. 수정한 설정 7개는 새 키에 맞춰 병합한다. 가격·거래 통계는 설정과 별도로 보존한다. |
| C04 Trader Modding | [3.0.0 안내](https://sp-mod.com/api/v0/mod/1283/versions?filter%5Bversion%5D=3.0.0)상 현재 #1300 1.2.0은 기존 툴팁을 계속 표시한다. 2.0.0은 통합 기능과 함께 쓰면 자체 표시가 중지된다. #1300도 결속 표기가 있어 **기존 조합을 고정**하고, 이 조합을 분리 시험할 조건이 갖춰질 때까지 C04 채택을 미룬다. |
| C08 Hideout Interiors · C12 TraceSix | [인테리어 1.2.0의 배치 유지 안내](https://sp-mod.com/api/v0/mod/3326/versions?filter%5Bversion%5D=1.2.0)는 1.1.0에서 올릴 때의 설명이다. 현행은 1.0.0이다. [TraceSix 1.1.0](https://sp-mod.com/api/v0/mod/3221/versions?filter%5Bversion%5D=1.1.0)은 설정 초기화를 명시한다. 배치 복원 및 재입력 방법을 먼저 확인한다. |
| C13 Armor Tweaks · C19 Prestige Perks | 부위별 방어력 합계 기능 제거는 번역 복구로 해결할 수 없다. 전송품의 코인 변환은 [이전 사고 기록](fixes/2026-11-16-prestige-perks-eats-transfer.md)을 기준으로 결산까지 확인한다. 두 기능 모두 수용 기준을 충족하지 못하면 원래 버전을 유지한다. |

**표의 근거** · ‘필수’는 기존 DLL의 강제 의존 또는 Forge의 연결 정보, ‘선택’은 선택적 연동, ‘참조’는 어셈블리 참조다. ‘기능’은 작업 영역이 겹쳐 시험할 항목이다. 의존성 표시는 충돌이 발생했다는 뜻이 아니다. 모드명을 누르면 해당 목표 버전의 Forge 응답을 볼 수 있다. 비교에 쓰는 기존 ID는 [설치 목록](INSTALLED-MODS.md)과 [전체 CSV](audit/2026-12-29-spt-4.1.6-mods.csv)에 있다.

### A · 먼저 비교할 8건

| 순번 · 대상 배포판 | 영향 | 기존 구성과의 연동·충돌 가능성 | 시험 방법과 중단 기준 |
| --- | --- | --- | --- |
| **A01** [Better BepInEx](https://sp-mod.com/api/v0/mod/3207/versions?filter%5Bversion%5D=1.1.0&include=dependencies) | 상 | 선택 · SptKoreanConfig가 메뉴를 패치. 기본 ConfigurationManager는 현행 필수. #2931 배율·#3095 설정 탭 확인 | 한글 검색과 슬라이더 편집 후 재기동. 메뉴가 닫히거나 기존 값이 바뀌면 중단 |
| **A02** [UI Fixes](https://sp-mod.com/api/v0/mod/1342/versions?filter%5Bversion%5D=6.0.5&include=dependencies) | 상 | 선택 · #1745·#3194·#2589·#2643·#2422 등 13개가 UI Fixes와 연동. 기본 ConfigurationManager는 현행 필수 | 폐기 취소·스택 분할·탭 재진입. 중복 이동이나 수량 손실 시 중단 |
| **A03** [Briefing](https://sp-mod.com/api/v0/mod/3158/versions?filter%5Bversion%5D=1.2.1&include=dependencies) | 중 | 필수 · Forge에서 #3054 Quest Codex 1.12.0을 반환. #1140 과제 추적과 진척 표시 비교 | 같은 과제의 카운트·완료 상태가 원래 과제 탭과 다르면 중단 |
| **A04** [Breakout Outlines](https://sp-mod.com/api/v0/mod/3007/versions?filter%5Bversion%5D=1.3.1&include=dependencies) | 중 | 선택 · 새 판의 Lightweight Quest Checkmarks 연동은 선택. 현행 #3082·#3071 표식과 중첩 시험 | 장비 착용 후 외곽선 잔상이나 제출 표식 누락 시 중단 |
| **A05** [Name Plate](https://sp-mod.com/api/v0/mod/3131/versions?filter%5Bversion%5D=1.3.0&include=dependencies) | 중 | 선택 · #1775 메뉴 연동. 현행 DLL은 옛 EditionCustomizer와 비호환 선언. 동시 로드 여부 확인 | 저장한 이름표와 봇 표시를 재접속 후 비교. 빈 아이콘·선택 소실 시 중단 |
| **A06** [OpenBarters](https://sp-mod.com/api/v0/mod/3194/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 중 | 선택 · #1342와 Ctrl+클릭 동작 공유 가능. #2834 편집·#2648 상인 거래와 비교 | 교환품 회수·취소·정산을 비교. 소모 수량 불일치 시 중단 |
| **A07** [Mag Retention Reload](https://sp-mod.com/api/v0/mod/2589/versions?filter%5Bversion%5D=1.3.1&include=dependencies) | 중 | 선택 · #1342 연동. #2643·#3074와 재장전·탄창 배치 순서 확인 | 긴급·일반 재장전 뒤 탄창과 잔탄 총량 확인. 유실·복제 시 중단 |
| **A08** [Magazine Check Interrupt](https://sp-mod.com/api/v0/mod/2643/versions?filter%5Bversion%5D=2.0.0&include=dependencies) | 중 | 선택 · #1342와 연동. #2589·#3074의 재장전 패치와 동시에 동작 | 탄창 확인을 취소하고 곧바로 발사·재장전. 손 동작 잠김 시 중단 |

### B · 연동을 확인할 10건

| 순번 · 대상 배포판 | 영향 | 기존 구성과의 연동·충돌 가능성 | 시험 방법과 중단 기준 |
| --- | --- | --- | --- |
| **B01** [Effects Manager Framework](https://sp-mod.com/api/v0/mod/3123/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 상 | 참조 · #3121이 EFTEffectManager를 참조. #2550의 화면 효과는 해당 프레임워크를 선택 사용 | 피격→회복→화면 정상화. 로드 예외·효과 지속 시 #2550 변경 보류 |
| **B02** [Bring Back Concussion](https://sp-mod.com/api/v0/mod/2550/versions?filter%5Bversion%5D=1.4.0&include=dependencies) | 중 | 선택 · #3123 사용 시 가장자리 흐림·비네트 추가. #3121·#1582 피격 효과 중첩 시험 | 회복 후 소리·화면이 돌아오지 않거나 효과가 겹치면 중단 |
| **B03** [WebOverlay](https://sp-mod.com/api/v0/mod/2879/versions?filter%5Bversion%5D=1.16.0&include=dependencies) | 상 | 필수 · #3072 Combat Log가 의존. 선택 · #3054·#2735가 연동 | 화면 모드 전환 후 전투 로그와 과제 링크 재개방. 빈 화면·입력 가로채기 시 중단 |
| **B04** [Dynamic Maps](https://sp-mod.com/api/v0/mod/1431/versions?filter%5Bversion%5D=1.3.1&include=dependencies) | 상 | 필수 · #3097과 자체 DynamicMapsFactionMarkers가 의존. #3166·#3040 지도 연동 시험 | 지도 확대·층 전환·피크·진영 마커 확인. 로드 예외나 좌표 어긋남 시 중단 |
| **B05** [Map Variants](https://sp-mod.com/api/v0/mod/3040/versions?filter%5Bversion%5D=1.2.1&include=dependencies) | 상 | 필수 · #3097이 의존. 선택 · #3022·#3025 백포트와 연결 | 기본 맵·백포트 각각 입장하고 층·탈출구 확인. 잘못된 맵 로드 시 중단 |
| **B06** [UnityToolkit](https://sp-mod.com/api/v0/mod/1426/versions?filter%5Bversion%5D=2.0.3&include=dependencies) | 상 | 필수 · #2677·#2866·#2937·#3022·#3025·#3125가 의존하는 공용 패처 | 여섯 소비 모드가 모두 로드되고 맵 전환·부착 UI 정상일 때만 진행 |
| **B07** [Foldables](https://sp-mod.com/api/v0/mod/2422/versions?filter%5Bversion%5D=2.0.1&include=dependencies) | 중 | 선택 · #1342·#2112 연동. #2691의 개머리판·격자 변경과 충돌 가능 | 접고 펼친 뒤 내용물·칸 수·재접속 확인. 사라지거나 겹치면 중단 |
| **B08** [Ultimate Trader Assort Editor](https://sp-mod.com/api/v0/mod/2834/versions?filter%5Bversion%5D=2.2.0&include=dependencies) | 상 | 선택 · 자체 TraderListView와 연동. #2824·#1283 동시 사용 시 편집·저장 대상 혼동 주의 | 편집 취소·저장·다시 열기 후 가격·품목·과제 잠금이 다르면 중단 |
| **B09** [Raid Review](https://sp-mod.com/api/v0/mod/1479/versions?filter%5Bversion%5D=1.11.0&include=dependencies) | 상 | 선택 · #2706·#791 이벤트 연동. #3373과 녹화·재생은 각각 검증 | 이전 기록 열기→시험 레이드 저장→재시작 후 양쪽 재생. 누락·DB 오류 시 중단 |
| **B10** [Satellite](https://sp-mod.com/api/v0/mod/3373/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 상 | 연결 · addon200~203이 본체에 의존. #1431과 좌표·맵 레이어 비교 | 4개 애드온 각각 열기·층 이동·아이콘 위치 확인. 하나라도 끊기면 중단 |

### C · 기능별로 분리할 19건

| 순번 · 대상 배포판 | 영향 | 기존 구성과의 연동·충돌 가능성 | 시험 방법과 중단 기준 |
| --- | --- | --- | --- |
| **C01** [ORBIT 3.0](https://sp-mod.com/api/v0/mod/2706/versions?filter%5Bversion%5D=3.6.0&include=dependencies) | 상 | 필수 · #902 1.5.0·#827 1.9.0·#791 4.5.1. 자체 STM 분대와 #1479 이벤트까지 확인 | 2시간 조건에서 추종·수면 복귀·탈출·정산 확인. 중복 탈출·팀원 실종 시 중단 |
| **C02** [Lots of Loot Redux](https://sp-mod.com/api/v0/mod/1619/versions?filter%5Bversion%5D=5.0.0&include=dependencies) | 상 | 기능 · #3077의 품목 보정과 #236 SVM의 전리품 배율이 함께 작동할 수 있어 나머지 설정 고정 | 동일 맵·동일 조건에서 배율·오버레이 꺼짐과 반복 생성 결과 대조. 배율 중첩 시 중단 |
| **C03** [Ultimate Flea](https://sp-mod.com/api/v0/mod/2844/versions?filter%5Bversion%5D=1.3.3&include=dependencies) | 상 | 기능 · #755·#2736·#3200·#2407과 매물·재판매·가격 정책이 중첩될 수 있음 | 구매·등록·취소·재판매 후 수수료와 잔고 대조. 예외 확대나 가격 상태 초기화 시 중단 |
| **C04** [Trader Modding And Improved Weapon Building](https://sp-mod.com/api/v0/mod/1283/versions?filter%5Bversion%5D=3.0.0&include=dependencies) | 상 | 제작자 경고 · 현행 #1300 1.2.0이 새 툴팁 대신 기존 툴팁을 표시. #2834·#2743 조립·편집 화면도 비교 | 동일 부품 2개 조립·분해·재구매. 표시가 두 겹이거나 비용·수량이 다르면 중단 |
| **C05** [Skills Extended](https://sp-mod.com/api/v0/mod/2383/versions?filter%5Bversion%5D=4.0.0&include=dependencies) | 상 | 기능 · #2144·#2652와 스킬·보상 변화. 게임과 서버 양쪽 패처를 같은 배포판으로 맞춰야 함 | 기존 스킬·잠금·XP를 재접속 후 대조. 열거형 오류·진행도 초기화 시 중단 |
| **C06** [Skill Distribution](https://sp-mod.com/api/v0/mod/2144/versions?filter%5Bversion%5D=2.0.2&include=dependencies) | 상 | 기능 · #2383의 스킬 목록과 #2652 XP 변경을 따로 시험. 한쪽 모듈 누락 주의 | 배분 뒤 재접속해 XP·포인트 대조. 이중 배분이나 남은 점수 소실 시 중단 |
| **C07** [Fair Progression](https://sp-mod.com/api/v0/mod/2652/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 상 | 기능 · #2144·#2383과 XP 계산, 커스텀 상인·퀘스트 모드 보상과 중첩 가능 | 같은 과제 1개 완료 시 예상·실제 XP 대조. 의도하지 않은 배율·보상 누적 시 중단 |
| **C08** [Hideout Interiors](https://sp-mod.com/api/v0/mod/3326/versions?filter%5Bversion%5D=1.2.0&include=dependencies) | 상 | 필수 · 현행 #3353 0.3.1이 의존. 선택 · SptKoreanConfig의 메서드 패치. #3353 신규판은 계속 보류 | 배치·숨김·장식·방어전 진입을 대조. 빈 배치나 재저장 뒤 이동이 생기면 중단 |
| **C09** [ECOTI - Enhanced Clip-On Thermal Imager](https://sp-mod.com/api/v0/mod/2930/versions?filter%5Bversion%5D=4.0.4&include=dependencies) | 상 | 선택 · #2667 연동. #954·#2531 및 자체 GogglesWheel과 광학·입력 중첩. 과거 ECOTI 오류가 있음 | 야간·조준·열상 전환과 두 번째 레이드까지 확인. 기존 인덱스 오류 증가·검은 화면 시 중단 |
| **C10** [Borkel's Realistic Night Vision Goggles (NVGs and T-7)](https://sp-mod.com/api/v0/mod/954/versions?filter%5Bversion%5D=3.0.5&include=dependencies) | 상 | 기능 · #2930·#2531·#2789·GogglesWheel과 야시경·렌즈·밝기 조합 확인 | 같은 야시경으로 조준·탈착·전환. 렌더 손실·시야각 변경·옵션 대량 초기화 시 중단 |
| **C11** [ReflectSix](https://sp-mod.com/api/v0/mod/3099/versions?filter%5Bversion%5D=1.0.3&include=dependencies) | 중 | 기능 · #2567·#3110·#3221과 하늘·안개·반사 처리 중첩 가능 | 같은 맵·시간대에서 웅덩이·하늘 반사 비교. 깜박임·검은 표면 지속 시 중단 |
| **C12** [TraceSix - Full Raytracing and Voxel GI](https://sp-mod.com/api/v0/mod/3221/versions?filter%5Bversion%5D=1.1.0&include=dependencies) | 상 | 기능 · #3099·#2567·#2569와 광원 효과 중첩. native/TraceSixRT.dll도 동반 | 기준 맵의 프레임·메모리·유리 표면 재검증. 재시작마다 초기화되거나 렌더 오류 시 중단 |
| **C13** [Armor Tweaks and Additions](https://sp-mod.com/api/v0/mod/3355/versions?filter%5Bversion%5D=1.1.0&include=dependencies) | 상 | 기능 · #1878·#2814와 방어판 장착·교체, #3106 방어 정보 표시 비교 | 장착·탈착·수리·재접속 후 내구와 슬롯 대조. 표시 손실 허용 전 채택 보류 |
| **C14** [Tarkin's Hideout Cat](https://sp-mod.com/api/v0/mod/2908/versions?filter%5Bversion%5D=1.1.2&include=dependencies) | 중 | 기능 · #3326·#3353과 은신처 배치·진입·오디오 이벤트 중첩 여부 | 은신처 재진입과 방어전 종료 후 중복 오디오·장식 사라짐 시 중단 |
| **C15** [Arena Map Port](https://sp-mod.com/api/v0/mod/3166/versions?filter%5Bversion%5D=1.0.1&include=dependencies) | 상 | 선택 · #791·#1431과 봇·지도 연동. 맵 데이터와 양쪽 모듈이 큰 폭으로 바뀜 | 맵 로드·첫 전투·종료·일반 맵 복귀. 정지나 다음 맵에 패치가 남으면 중단 |
| **C16** [GF2 Skin Pack](https://sp-mod.com/api/v0/mod/3156/versions?filter%5Bversion%5D=1.2.5&include=dependencies) | 상 | 필수 · #1277의 ZIP·게임 1.0.8과 서버 1.1.0 구분. #2310 3.0.7 유지. 현행 버전 조합 확인 선행 | 기존 캐릭터의 얼굴·의상·재접속 후 선택 상태가 달라지거나 로딩 실패 시 중단 |
| **C17** [Manimal's 1.0 Lighthouse Rework Backport](https://sp-mod.com/api/v0/mod/3022/versions?filter%5Bversion%5D=1.0.8&include=dependencies) | 상 | 필수 · #1426·#2310·#2512. #3040·#3097과 등대 변형 지도, addon203 좌표 비교 | 등대→다른 맵 연속 진입. 계절·탈출구 오류나 전용 패치 잔류 시 중단 |
| **C18** [Manimal's CS Gas](https://sp-mod.com/api/v0/mod/2864/versions?filter%5Bversion%5D=2.1.0&include=dependencies) | 상 | 필수 · #2310·#2512에 연결되고 현행 #2866이 의존. #2930·#954와 마스크 중첩 확인 | 가스 지역 진입·이탈 및 장비 교체. 피해·화면 효과가 남거나 맵 진입 실패 시 중단 |
| **C19** [Prestige Perks](https://sp-mod.com/api/v0/mod/3332/versions?filter%5Bversion%5D=0.1.11&include=dependencies) | 상 | 필수 · #2540·#2310·#2512. 자체 PrestigeTransferKeep·PrestigeStashRelax와 보상 변환 중첩 위험 | 폐기용 복제본에서만 전송·코인·우편·수량 확인. 한 건이라도 유실·중복되면 즉시 중단 |

<a id="settings37"></a>
## 현재 설정과 한글화가 유지될 조건

### 현재 파일에서 확인된 범위

- **F12 설정** · 플러그인의 GUID로 연결된 CFG가 37개 중 **30개**다. 설치된 30개 사전과 작업 폴더의 대응 사전이 일치했고, 현재 CFG의 섹션/키 **1,573개 중 1,573개**가 설치 사전에 있었다. 표의 ‘한글 키’는 대응 수/현재 키 수다. 키 이름·형식·범위가 같은 설정은 값을 이관할 수 있고, GUID·섹션·키가 유지되는 항목은 기존 사전을 재사용할 수 있다. 메뉴 패치·글꼴·설명·새 키는 별도 확인이 필요하다.
- **대응 CFG 없음 7개** · A05·A06·B01·B06·C02·C07·C16이다. 서버 설정이나 번들 내부 문구가 있을 수 있다. A06은 [신규 F12 옵션](https://sp-mod.com/api/v0/mod/3194/versions?filter%5Bversion%5D=1.2.0)이 명시돼 있다. 기존 1,573개만 맞더라도 새 키가 빠지면 통과로 보지 않는다.
- **게임 메뉴** · [F12 번역 원리](../src/SptKoreanConfig/README.md)와 [기존 메뉴 점검](AUDIT-INGAME-MENU-KOREAN-2026-11-17.md)을 참고한다. 11월 22일 로그에서 Better BepInEx는 117개, Hideout Interiors는 96개 문자열이 사용됐다. [기존 패치](../src/SptKoreanConfig/lang/_dll-betterbepinex.json)가 제외하는 `MenuWindow::DrawRow`의 일부 원문은 기존 상태다. 텍스트가 등록돼도 실제 새 창에서 글자가 표시되는지 별도로 확인한다.
- **게임·웹 사전** · 설치된 SptKoreanLocale의 사전 22개, ModCardKorean의 `mod-cards.ko.json`·`ko-ui.js`·`ko-ui.json`, 서버 웹 `ko.json`은 각 작업 원본과 줄바꿈을 통일해 비교했다. 내용이 일치했다. 웹 언어 키는 영어·한국어 230개씩이다. 현재 [ModCardKorean의 HTML 삽입 방식](../src/ModCardKorean/HtmlInjection.cs)을 기준으로 검사한다. 새 웹 화면의 URL이나 원문·동적 요소가 바뀌면 화면 한글화가 누락될 수 있다.
- **배포판 내장 한국어** · C05의 `S/SkillsExtended/Resources/Locales/kr.json`에는 영어판 625개 최상위 키 중 128개가 있다. 나머지 497개는 이 파일 기준 누락이며 다른 번역 계층의 보완 여부는 미확인이다. C19의 `B/PrestigePerks/Locales/kr.json`은 영어판 164개 키에 모두 대응한다. B10의 `S/Satellite/web/lang/ko.js`에는 한글이 있다. 새 영문판과 비교하기 전 구형 번역 파일을 새 버전에 덮지 않는다.
- **별도 번역 5종** · [PluginLocales 대상](../src/PluginLocales/manifest.json)은 ISB, Advanced Stash Sorting, ImpactCue, Loot In Vicinity, Wishlist Extended다. 이번 37개에 직접 포함되지 않는다. 5종 모두 현재 설치본과 일치한다. 대상 밖 모드의 번역 손실 여부를 판별하는 기준으로 사용한다.

**경로 표기** · `B/`는 `E:\Spt\BepInEx\plugins\`, `S/`는 `E:\Spt\SPT_Runtime\user\mods\`다. 나머지 게임 경로는 `E:\Spt\` 기준이다. 추가 보존 대상은 전체 백업에서 특히 놓치기 쉬운 항목이다. [CSV](audit/2026-12-29-spt-4.1.6-mods.csv)에는 각 모드의 실제 CFG·사전·설치 기록·모듈 경로를 넣었다.

| 순번 · ID | 현재 설정과 이관 방법 | 한글 키 | 한글화 확인 범위 | 추가 보존 대상 |
| --- | --- | --- | --- | --- |
| A01 · #3207 | 비율·배율·단축키를 대조. 백분율 직접 입력 후 저장 여부 확인 | 21/21 | 전용 패치 · _dll-betterbepinex.json과 _ui.json. 새 입력란·검색·초기화 시 원문 노출 확인 | BepInEx/BetterBepInEx, SptKoreanConfig/lang |
| A02 · #1342 | 빠른 이동·다중 선택·상인 탭·단축키를 새 기본값과 대조 | 138/138 | 키 대조 · F12와 인벤토리의 실제 메뉴·툴팁은 별도 확인 | 게임 DLL 2개와 서버 모듈 한 세트. 기존 #1745 파일 유지 |
| A03 · #3158 | 과제 탭 설정 유지 여부와 진행 수의 상한 표시 확인 | 5/5 | 키 대조 · Quest Codex 아이템 사전과 실제 목표·지도·보상 텍스트 별도 대조 | Briefing/lib, Quest Codex 사전과 과제 진행 기준 |
| A04 · #3007 | 외곽선 색·장착 전후 표시를 대조. 별도 체크마크 모드 추가 불필요 | 17/17 | 키 대조 · 새 연동 옵션·표식 툴팁의 한국어 확인 | BreakoutOutline의 DLL·OutlineShader |
| A05 · #3131 | 별도 CFG 미확인. players.json·nemesis.json과 선택 아이콘을 보존하고 새 기본 자료와 비교 | — | 전용 확인 · F12 근거 없음. 이름표·아이콘 선택 화면의 한글 및 글꼴 확인 | B/NamePlate/players.json, nemesis.json |
| A06 · #3194 | 신규 · 현행 CFG 미확인. 1.2.0에서 대체품 배율·최소 교환가 등 F12 옵션 추가 | — | 신규 사전 검토 · 새 GUID·섹션·키와 가격 설명을 확인. 현행 F12 사전 대응 없음 | 새로 생긴 CFG의 전후 목록, 거래 직전 프로필 |
| A07 · #2589 | 탄창 보관·놓기 조건과 단축키 대조. 빈 칸 부족 상황 포함 | 3/3 | 키 대조 · F12 설정과 탄창 배치 관련 신설 문구 점검 | 두 DLL을 같은 버전으로 보존. 탄창 위치·잔탄 기준 |
| A08 · #2643 | 취소 입력과 대체 애니메이션 총기 재확인. 4.1 빌드로 한정 | 13/13 | 키 대조 · 취소 입력·설명·키 바인딩 표시 확인 | ozen.MagCheckInterrupt 폴더의 본체·Net DLL |
| B01 · #3123 | 별도 CFG 미확인. #3121 부상 화면과 #2550 효과를 프레임워크 단독 변경 후 비교 | — | 전용 확인 · 독립 F12 사전 미확인. 연동 모드의 옵션명·효과 설명 확인 | EFTEffectManager.dll과 #3121·#2550 현행 조합 |
| B02 · #2550 | 총성·폭발·머리 피격에 따른 음향 및 시각 옵션을 따로 비교 | 22/22 | 신규 키 확인 · 먹먹함·비네트·블러 관련 항목과 설명 대조 | BringBackConcussion.dll과 B01 통과 시점의 조합 |
| B03 · #2879 | 표시 설정과 창 위치 대조. 5 전용 Vuplex 변경을 4.1에 적용하지 않음 | 2/2 | 키 대조 · F12와 오버레이 안의 글꼴·한글 출력은 따로 검증 | Anvil-WebOverlay 전체, BepInEx/config/CombatLog |
| B04 · #1431 | 원형 미니맵·드래그·층 전환 및 기존 열기 키 확인. Managed DLL 2개 경로 대조 | 83/83 | 신규 키 확인 · 미니맵 위치·층 메뉴와 자체 한글 진영 표시 점검 | S/mpstark-dynamicmaps/config.json, B/mpstark-dynamicmaps/Maps, Managed DLL 2개 |
| B05 · #3040 | maps.json·타일·로딩 일러스트와 기본/확장 지도 선택 대조 | 3/3 | 키 대조 · 맵 선택명과 로딩 안내, 지도별 한글 라벨 확인 | B/LennoxP90-MapVariants/maps.json·tiles와 서버 쪽 전체 |
| B06 · #1426 | 별도 CFG 미확인. Assemblies.jsonc와 패처·공용 DLL의 짝 유지 | — | 전용 확인 · 독립 사전보다 소비 모드의 메뉴·F12가 로드되는지 확인 | BepInEx/patchers/UnityToolkit 및 B/UnityToolkit/Assemblies.jsonc |
| B07 · #2422 | 서버 config/config.json과 접힘 전후 크기 보존. 4.1 빌드 34061 한정 | 4/4 | 키 대조 · 현행 서버 locales는 ch·en·ru. F12 한국어로 서버 문구까지 보장되지 않음 | S/ozen.Foldables/config 전체와 접힌 아이템의 저장 상태 |
| B08 · #2834 | edits/Ledger 내 어소트·과제 어소트 내보내기 2개 별도 보존. 새 프리셋 적용과 저장 구분 | 2/2 | 신규 키 확인 · F12의 조립 화면 옵션, 다중 선택·새로고침·한글 상인명 확인 | S/Ultimate Trader Assort Editor/edits/Ledger 전체 |
| B09 · #1479 | DB 보존 · 전체 data와 SQLite 라이브러리·legacy, 자동 정리 설정을 한 시점으로 관리 | 15/15 | 키 대조 · 타임라인·사격·전투 이벤트·한글 참가자 표시 별도 확인 | S/RaidReview/data 전체·config·lib/sqlite·runtimes |
| B10 · #3373 | 제작자는 4.1용 설정·애드온 유지 안내. config.jsonc·addons.json·maps의 변화를 대조 | 3/3 | 내장·웹 · web/lang/ko.js와 /satellite 카드, 층·장소·보스 라벨 확인 | S/Satellite 전체와 4개 애드온 파일·설치 기록 |
| C01 · #2706 | 서버 설정·프리셋·구역과 클라이언트 맵을 함께 대조. 전투 봇 상한은 신규 기본 0에서 먼저 비교 | 8/8 | 웹·신규 키 · /orbit 봇 상한·F12와 SAIN 탈출 항목 확인 | S/ORBIT/config.json·presets·zones, B/ORBIT/Config/Maps, BepInEx/ORBIT, SAIN 프리셋 |
| C02 · #1619 | 수동 병합 · config.json과 Presets/default.json 2개. 맵별 Loose와 Static 1.5·MarkedRoom 2·RefRoom 1 유지 | — | 웹 · /lotsofloot와 신규 아이템 그룹·상대 확률·스택 설정명 확인 | S/archangelwtf-lotsoflootredux/config.json 및 Presets 전체 |
| C03 · #2844 | 덮어쓰기 주의 · 7개 수정 파일을 새 기본값과 병합. quickListPriceMode는 서버 웹 기준 avg. F12 동기화 주의 | 1/1 | 웹·신규 키 · /ultimateflea/app.html과 Selling 가격 모드·가격 설명·통화 표기 확인 | S/UltimateFlea/config·data 전체. economy_state.json과 trade_stats.json 포함 |
| C04 · #1283 | 조립·구매·검색 옵션 및 장비 프리셋 대조. #1300 제거는 이 계획의 실행 범위 밖 | 18/18 | 키 대조 · 내장 능력치 툴팁·비용·한글 부품명, #1300 표시와 구별 | #1283과 #1300의 원래 DLL·CFG·프리셋·결속 프로필 |
| C05 · #2383 | 서버 Resources/Configs와 스킬·업적·레벨 값 대조. 5 전용 수정은 효과 산정에서 제외 | 14/14 | 내장·웹 · SkillsExtended/Resources/Locales/kr.json의 현행 497키 차이, /skills-extended와 F12 확인 | B·S 본체, BepInEx/patchers/SkillsExtended.Client.Prepatch.dll, SPT_Runtime/user/patchers/com.cj.skillsextended |
| C06 · #2144 | 게임 입력과 서버 config/config.jsonc, 배분 전후 포인트를 함께 보존 | 58/58 | 키 대조 · F12의 스킬명·배율·배분 메시지와 새 서버 오류 문구 확인 | S/SkillDistribution/config, SkillDistribution-Client.dll, 스킬 프로필 |
| C07 · #2652 | 서버 config/config.jsonc의 과제 XP·적용 범위와 레벨 구간별 보상 기록 | — | 웹 · 새 편집기에 한글 사전 적용 여부 미확인. 레벨 구간·상인별 보상·과제명 확인 | S/FairProgression/config, 미완료 과제의 보상·경험치 기준 |
| C08 · #3326 | 이전 경로 미확인 · 제작자의 유지 안내는 1.1.0 출발. 현행 1.0.0의 프로필별 배치와 숨김을 별도 보존 | 15/15 | 전용 패치 · _dll-hideoutinteriors.json과 CategoryLabel, 새 공유·배치 메뉴 재검사 | BepInEx/config/jrs.hideoutinteriors.*와 HideoutInteriors 하위, 플러그인의 media·photos가 있으면 포함 |
| C09 · #2930 | 수동 병합 · 서버 config/config.json 1개와 기존 조준경 목록·F12 대조. 5용 검은 화면 수정과 구분 | 37/37 | 웹 · /coti, 설정 이름·조준경명·화면 전환 후 한글 UI 확인 | S/LennoxP90-COTI/config 전체, B/LennoxP90-COTI/lamps.json |
| C10 · #954 | 장비별 CFG와 Assets/NVG·Thermal·LensLayouts 대조. 추가 광학 프로필은 새 기본값에서 비교 | 916/916 | 신규 키 확인 · 현행 916개 설정 키. 추가 고글·렌즈 프로필의 섹션과 설명 대조 | B/BorkelRNVG/Assets, S/BorkelRNVGServer와 장착 장비 프로필 |
| C11 · #3099 | SSR 옵션·반사·프레임 기준 보존. 다른 Six 모드는 고정하고 비교 | 43/43 | 키 대조 · SSR·반사 옵션과 제거·변경된 설명 확인 | B/ReflectSix/Assets, 기존 화면 옵션과 비교 기준 |
| C12 · #3221 | 초기화 명시 · 84개 키의 현재 값을 따로 보존하고 새 기본값에서 필요한 값만 재입력. 유리 투시 기본 꺼짐 | 84/84 | 키 대조 · 초기화 뒤 광원·유리 옵션의 이름·설명 및 삭제된 항목 확인 | B/TraceSix 전체·native DLL과 CFG, 기존 그래픽 옵션 비교표 |
| C13 · #3355 | 현행 기록 밖 서버 config.json 보존. 1.1.0에서 ArmorHealthReadout 제거 | 7/7 | 기능 제거 · 사라진 부위별 방어력 합계와 번역 누락을 구분. F12의 남은 장비 옵션 확인 | B/ArmorTweaks.dll, S/ArmorTweaks/config.json, 착용 방어판·내구 기준 |
| C14 · #2908 | 고양이 설정과 CatNodeGraph.json 대조. 자산·소리 변경은 한 묶음으로 확인 | 2/2 | 키 대조 · F12·은신처 안내·장식 이름의 글꼴 확인 | B/tarkin-HideoutCat 전체·bundles, 은신처 상태 |
| C15 · #3166 | 0.6.0에서 1.0.1 전체판 기준. 1.0.0 전용 핫픽스 제외. 맵별 설정·조명 대조 | 4/4 | 키 대조 · 새 맵 이름·스폰 선택·탈출 문구와 F12 확인 | B/maschine-ArenaMapPort·S/ArenaMapPort 전체와 원래 번들 |
| C16 · #3156 | 별도 CFG 미확인. db/CustomClothing·CustomHeads ID 및 착용 머리·의상 기록 | — | 전용 확인 · 신규 캐릭터·외형 이름과 현행 한국어 로케일의 미등록 ID 비교 | S/GF2 Skin Pack 전체, #1277 양쪽·외형 프로필 |
| C17 · #3022 | 양쪽 lighthouse-content.json, 계절·스폰·탈출구 데이터 대조. 기존 맵 DB 통째 병합 제외 | 3/3 | 키 대조 · 지도 이름·탈출구·지도 레이어 한국어와 F12 확인 | B/ManimalLighthouse·S/ManimalLighthouse, Satellite addon203 |
| C18 · #2864 | gas_masks.json·방독면 효과·F12 대조. 기존 Icebreaker 1.2.4 고정 | 21/21 | 키 대조 · 방독면·가스 안내와 신규 시각 효과 옵션 설명 점검 | S/CSGasServer/config/gas_masks.json, B/CSGas, 방독면 장비 기준 |
| C19 · #3332 | config/config.json의 신규 activePerks.tierPrices와 기존 전송 규칙을 분리. 실사용 프로필 시험 제외 | 11/11 | 내장 · PrestigePerks/Locales/kr.json의 164개 대응 키와 새 HUD·가격·지급 문구 대조 | B/PrestigePerks/Locales, S/PrestigePerks/config, 자체 전송 모듈과 전송 전 프로필 전부 |

<a id="backup37"></a>
## 승인 후 사용할 업데이트 전 백업 절차

**기준 백업과 시험본을 검증했다.** [실행 기록](audit/2026-12-29-spt-4.1.6-run.md)의 경로는 정리 전 위치다. 33개 업데이트 직전 자료는 [Drive에서 별도 폴더로 복원](PROCEDURE.md#drive-restore)한다. 아래 경로는 추후 새 백업을 만들 때의 예시다. 기존 [설치·검증 절차](PROCEDURE.md)의 신규 설치용 덮어쓰기 방지와 결속 모드 보호 원칙을 유지한다. 업데이트는 원래 있던 파일도 바꾸므로 설치 기록의 파일을 일괄 삭제하는 제거 방식으로는 원상복구할 수 없다.

### 1. 원본과 시험 위치를 분리

1. **대상 한 개를 고른다.** 순번·설치 ID·기록 버전·4.1.6용 빌드 ID, 선행 모드와 직전 정상 상태를 기록한다. B08은 기록 2.1.1과 플러그인·CFG 2.0.0, C10은 기록 3.0.4와 플러그인·CFG 3.0.3이 다르다. 표기 차이만으로 설치 오류를 단정하지 않는다. 복귀 기준은 **실제 설치 파일과 백업 시점의 해시**다.
2. **모두 정상 종료한다.** 레이드를 마치고 저장을 확인한 뒤 게임, 런처, 서버, 별도 설정 앱·오버레이·브라우저 보조 프로세스를 닫는다. 프로필이나 SQLite 파일이 쓰이는 동안 복사하지 않는다. 잠긴 파일이 있거나 저장 완료 여부가 불분명하면 중단한다.
3. **공간과 경로를 확인한다.** 08:06 KST에 읽은 `E:\Spt`는 49,754파일, 약 106.30 GiB다. 전체 백업 한 벌과 별도 시험본 한 벌에 약 **212.60 GiB**가 추가로 필요하다. 당시 E 드라이브 여유는 약 459.95 GiB였다. 압축 해제·변경본·기록 보관 공간은 별도로 다시 계산한다. 매번 37벌을 만들 필요는 없다.
4. **기준 백업**은 예를 들어 `E:\Spt_Mods\backup\4.1.6\<일시>-<순번>-<ID>\base\`, **시험본**은 `E:\Spt_Test_416\`처럼 서로의 하위 폴더가 아닌 빈 위치를 쓴다. 같은 파일을 공유하는 하드 링크·정션은 피한다. 원본이나 이전 백업 위에 덮어쓰지 않는다. 같은 드라이브의 사본은 디스크 자체 고장에 대비할 수 없으므로 중요 저장 데이터의 별도 매체 보관도 권장한다.

### 2. 같은 시점에 묶어서 보존

| 범위 | 포함할 경로와 확인 이유 |
|---|---|
| 게임과 런타임 | `E:\Spt\` 전체를 기준으로 잡는다. 루트 실행 파일·로더, `BepInEx`, `SPT_Runtime`, `EscapeFromTarkov_Data`를 포함한다. 숨김 파일과 빈 폴더까지 확인한다. |
| 프로필·서버 상태 | `SPT_Runtime/user` 전체. 특히 `profiles`, `profileData`, `mods`, `patchers`, `config-presets`, 런처·설정·사용자 상태 디렉터리를 같은 시점으로 보존한다. 계정·인증 자료는 비공개로 관리하고 보고서·Git·공유 링크에 올리지 않는다. |
| 게임 설정과 패처 | `BepInEx/config` 전체, `plugins`, `patchers`, `BepInEx/ORBIT`·`BepInEx/BetterBepInEx` 등 부가 디렉터리도 포함한다. B04는 `EscapeFromTarkov_Data/Managed/Unity.InternalAPIEngineBridge.003.dll`과 `Unity.VectorGraphics.dll`까지 보존한다. |
| 한글화 | `B/SptKoreanConfig`, `S/SptKoreanLocale`, `S/ModCardKorean`, `SPT_Runtime/SPT_Data/database/locales/web/ko.json`과 모드별 내장 언어 파일을 포함한다. 소스의 대응 사전 및 [PluginLocales](../src/PluginLocales/manifest.json)도 보존한다. |
| 작업 폴더 | `E:\Spt_Mods`의 관련 `doc/download`, `doc/install-records`, `doc/INSTALLED-MODS.md`, 원래 ZIP·해제본·수정 기록 및 관련 자체 소스·사전을 따로 기록한다. 여러 모드가 한 기록에 묶이거나 C01처럼 두 기록에 나뉠 수 있다. `backup` 자체를 재귀 복사하지 않는다. |
| 시험 경계 | 런처·실행 바로가기·앱과 도구가 어느 서버와 설치 경로를 사용하는지 확인한다. 실사용 서버를 동시에 띄우지 않는다. 게임 폴더 밖의 공용 설정·로컬 앱 저장 경로는 실제 사용 위치가 확인된 경우 따로 보존한다. 분리가 확인되지 않으면 시험을 중단한다. |

**설치 기록만 복사할 때 누락되는 사례** · 후보의 전용 설치 경로를 현재 317개 설치 기록 전체와 대조해 8개 모드에서 기록 밖 파일 453개를 찾았다. 이름과 위치만으로 모두 사용자 설정이라고 볼 수는 없다. 캐시·아이콘·로그도 포함한다. 이 집계는 원본과 내용이 다른 파일 수와 별개다.

| 순번 | 기록 밖 파일 | 특히 확인할 데이터 |
|---|---:|---|
| A05 | 2 | `players.json`, `nemesis.json` |
| B08 | 2 | `edits/Ledger/assortexport.json`, `questassortexport.json` |
| B09 | 66 | 레이드 위치·로그. 기록에 포함된 `data/raid_review_mod.db`와 종료 후 남은 `-wal`·`-shm`도 해당 시점의 data 폴더와 함께 보존 |
| C01 | 20 | 서버 구역 데이터·클라이언트의 지도별 설정 |
| C02 | 1 | 버전 조회 캐시. 실제 변경된 설정·프리셋 2개는 별도 보존 |
| C03 | 18 | 백업 설정·경제 상태·거래 통계·가격 자료. 기존 `.bak`만 믿지 않는다. |
| C09 | 343 | 주로 생성 아이콘. 서버 변경 설정 1개는 별도 보존 |
| C13 | 1 | `S/ArmorTweaks/config.json` |

C08은 위 설치 경로 집계 밖인 `BepInEx/config`에서 `jrs.hideoutinteriors.items.*.json`, `decor.*.json` 계열과 패널 파일을 확인했다. **`jrs.hideoutinteriors.*` 전체**와 `HideoutInteriors/layouts`·`prefabs`, 사진·미디어도 함께 포함한다. 프로필별 파일명과 내용은 본문에 싣지 않는다.

### 3. 백업 검증과 시험 시작 조건

- 원본과 사본 각각에서 상대 경로, 파일 수, 크기, SHA-256을 대조한다. 복사 실패·잠금·누락·불일치가 하나라도 있으면 중단한다. [CSV](audit/2026-12-29-spt-4.1.6-mods.csv)의 **현재 DLL 경로 및 SHA-256**은 08:07 KST에 읽은 설치 기록상 DLL 104개의 참고값이다. 보관 라이브러리도 포함한다. 전체 백업 검증에는 그 시점에 만든 별도의 전체 파일 목록이 필요하다.
- 백업 원본은 보존하고 검증한 복사본으로 **변경 전 시험 기동**을 한다. 게임·서버 로그 시각, F12 키, 한국어 표시, 장비·창고·스킬·퀘스트·상인·우편·이력 DB 상태를 기준으로 남긴다. C09의 기존 ECOTI 인덱스 오류처럼 이미 있던 오류를 새 회귀와 구분한다.
- 후보 파일은 승인 후 별도 위치에서 확인한다. 모든 추가·교체·제거 경로와 기존 소유 모드를 대조해 변경 전 목록을 만든다. 다른 모드의 파일을 덮거나 버전별 클라이언트와 서버가 섞일 경우 적용을 중단한다. 신규 설치용 `install-and-test.ps1`의 덮어쓰기 차단을 해제하지 않는다.
- 시험본에서만 단계별로 검증하고 이상 시 후보를 분리한다. 직전 정상 상태를 복구할 수 있도록 단계별 변경 전 파일과 **같은 시점의 프로필·모드 DB**를 묶는다. 새 기본 설정과 기존 값을 키별로 비교하고, 새 키는 기본값으로 남겨 시험한다. 구형 CFG·JSON·번역 폴더의 통째 덮어쓰기는 피한다.
- 37개 중 결속 표시가 있는 **C03·C04·C05·C09·C10·C13·C18**은 각각 별도 프로필 복귀점을 둔다. 표시가 없는 C19도 전송품을 다루므로 동일 수준으로 분리한다. 표시가 없다는 이유로 상태 백업을 건너뛰지 않는다.

<a id="rollback37"></a>
## 문제 발생 시 롤백 절차

**즉시 중단할 상황**은 새 로더·패처·DB 오류, 이전 정상 상태의 한글 표시나 설정 소실, 수량·장비·상인·스킬·보상 변화, 레이드 종료 또는 재접속 실패다. 다음 후보를 추가하기 전에 원인을 분리한다.

| 상황 | 복구 범위 |
|---|---|
| 시험본만 변경했고 실사용본·저장소가 완전히 분리됨 | 시험본을 중지하고 실패본을 격리한다. 원래 실사용본은 그대로 둔다. 계속 시험할 때는 마지막 정상 사본에서 새 시험본을 만든다. |
| 파일 교체 뒤 한 번도 기동하지 않았고 변경 목록이 완전함 | 변경 전 파일을 원래 상대 경로로 복원한다. 추가·삭제된 파일과 공유 DLL을 목록대로 대조한다. 대상 외 경로가 섞이거나 누락을 설명할 수 없으면 전체 복구로 전환한다. |
| 한 번이라도 서버·게임을 기동했거나 프로필·DB·설정이 변경됨 | 마지막 정상 시점의 **설치 트리와 사용자 상태 전체**를 한 묶음으로 복원한다. 본체만 구버전으로 바꾸거나, 이전 DB와 이후 프로필을 섞지 않는다. |
| 실사용 저장소를 건드렸거나 쓰기 범위를 확정할 수 없음 | 추가 기동을 멈춘다. 영향받은 경로와 원본의 백업 대조가 끝날 때까지 복구 범위를 줄이지 않는다. 정상 사본이 없으면 실패 상태를 보존하고 자동 정리·초기화를 하지 않는다. |

1. **실패 증거 보존.** 게임·런처·서버와 보조 앱이 모두 닫힌 상태에서 순번, 빌드 ID, 발생 시점, 증상, 해당 기동의 `BepInEx/LogOutput.log`와 `SPT_Runtime/user/logs/spt`를 별도 보관한다. 이전 정상 백업은 변경하지 않는다.
2. **복귀점 선택.** 최초 실패 직전의 검증된 세트를 고른다. B04·B05·B06, C05·C06처럼 다른 모듈이 이미 연동된 경우 그 조합 전체가 마지막으로 정상인 지점까지 돌아간다. 복귀점 이후의 진행은 복원본에 반영되지 않으므로 실패본도 별도 보존한다.
3. **깨끗한 경로로 복원.** 실패 폴더 위에 덧씌우면 신규 DLL·패처가 남을 수 있다. 실패본과 분리한 빈 위치에 검증한 세트를 복원하고, 실행 경로·프로필 위치를 재확인한다. 다른 모드와 공유하는 파일이나 설치 기록의 모든 파일을 일괄 삭제하지 않는다. `removeModItemsFromProfile`을 켜서 문제를 숨기지 않는다.
4. **상태 일치 확인.** 기동 전 경로·파일 해시·설정과 이전 사전을 비교한다. B09는 DB와 녹화 자료, C03은 경제 상태와 판매 기록, C08은 프로필별 배치, C19는 전송 전 창고·코인·팀원·우편을 함께 대조한다. 원래 같이 쓰던 모드의 설정과 작업 폴더 기록도 같은 시점으로 맞춘다.
5. **복원 검증.** 원래 기동 로그와 비교하고 한국어 검색·저장·재접속 및 해당 행의 재현 시험을 반복한다. 서버가 재저장한 뒤에는 파일 시각이나 해시만으로 정상 여부를 판정하지 않는다. 장비·탄약·거래·스킬·퀘스트·보상 합계가 원래대로이고 새 오류가 없을 때 복구 완료로 표시한다. 다르면 해당 시점의 추가 변경을 중지한다.

<a id="checks416tools"></a>
### 복귀점에서 사용할 읽기 전용 검사

작업 폴더 `E:\Spt_Mods`의 **별도 PowerShell 세션**을 가정한다. 아래는 향후 시험본 또는 복원본이 실제로 준비된 경우의 예시다. 세션을 닫으면 해당 세션의 `SPT_DIR` 지정도 끝난다. 첫 두 검사는 환경 변수, 뒤의 두 검사는 별도의 경로 인수를 읽는다.

```powershell
$testRoot = 'E:\Spt_Test_416'
if (-not (Test-Path -LiteralPath "$testRoot\BepInEx\config" -PathType Container)) { throw '시험 경로를 확인하세요.' }
$env:SPT_DIR = $testRoot
node tools/check-install-records.mjs
node tools/check-lang-coverage.mjs
node tools/check-plugin-locales.mjs "--spt=$testRoot"
node tools/check-web-locale.mjs "$testRoot"
```

- **설치 기록** · 현재 작업 폴더의 원래 설치 목록을 사용한다. 복원 뒤 기준은 `OK — 0/0`이다. 새 판에서 파일이 이동한 경우에는 변경 목록과 먼저 비교한다. 이 검사로 신규 잔여 DLL이나 바이트 동일성까지 입증할 수 없어 전체 경로·해시 대조가 필요하다.
- **F12·한국어** · 현행 전체 사전 범위는 5,475/5,475키, 별도 PluginLocales는 5종 일치, 웹 언어는 230/230키다. 기존 사전 밖 7개 중 6개는 한글 키, TraderListView의 2키는 영문 키와 한국어 설명이다. 새 버전의 키 수가 달라질 수 있으므로 이전 대비 누락·추가·제거·자리표시자를 확인한다. `check-lang-coverage`는 작업 소스 사전과 CFG를 비교하므로 실제 설치 사전도 별도로 대조한다. 웹 검사 역시 원본 사전과 웹 영어 키 대조이므로 실제 설치된 `ko.json`과 화면까지 확인한다.
- **기록 양식** · 순번 / 이전·목표 빌드 / 백업 위치와 시각 / 파일·해시 대조 / 설정 차이 / 한글 누락 / 기능 시험 / 재접속 / 중단 사유 / 복원 후 결과를 한 줄에 남긴다. 실제 진행 내역은 [시험 작업 기록](audit/2026-12-29-spt-4.1.6-run.md)과 CSV를 따른다.
