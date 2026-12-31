# 문서 색인

> **2026-12-31 · 관리 폴더 백업과 로컬 정리 완료** · [인수인계](HANDOVER-2026-12-30.md#drive-handover) · [Google Drive 백업 폴더](https://drive.google.com/drive/folders/12CvaETj7CHVizanKRNPOj4szZkzhXdRH) · [완료 내역](PROCEDURE.md#drive-backup) · [복원 방법](PROCEDURE.md#drive-restore)
>
> 85개 ZIP(266.79 GiB)을 검증하고 원본 160,058개(407.23 GiB)를 정리했다. `downloads/`·`extracted/`·`backup/`은 비어 있다. 현재 `E:\Spt`는 유지했다. 복원 시험과 패치 제작은 보류한다.
>
> **2026-12-30 · SPT 4.1.6 실사용 33개 업데이트 · 기존판 4개 유지 · 남은 실행 시험 보류**
>
> [제외 4개 모드의 설정·한글 보존과 대체·패치 방안](UPDATE-CHECK-4.1.6-2026-12-29.md#held416) · [상인](UPDATE-CHECK-4.1.6-2026-12-29.md#held-b08) · [방어구](UPDATE-CHECK-4.1.6-2026-12-29.md#held-c13) · [뇌진탕](UPDATE-CHECK-4.1.6-2026-12-29.md#held-b02) · [지도](UPDATE-CHECK-4.1.6-2026-12-29.md#held-b04)
>
> [최신 인계](HANDOVER-2026-12-30.md) · [실사용 37개 처리표](audit/2026-12-30-live.md) · [문제별 조치와 롤백](fixes/2026-12-29-spt-416-trial.md#live-restore) · [설치 모드 317개와 기록 16,514개](INSTALLED-MODS.md)
>
> **5.0.1 재조사 · 12월 30일 실사용 기준** · [33개 중 19개, 전체 317개 중 102개가 5용 파일 검증 통과](UPDATE-CHECK-2026-12-29.md#live33) · [33개 반영·4개 유지 상세](audit/2026-12-29-spt-5.0.1-mods.md#live33)
>
> **전환·시험·제작 보류** · [대체 모드 선정](UPDATE-CHECK-2026-12-29.md#selection5) · [작업 순서](UPDATE-CHECK-2026-12-29.md#workflow5) · [자체 패치 우선순위](UPDATE-CHECK-2026-12-29.md#patch-priority)
>
> **4.1.6 유지** · [상향 48건과 보류 조건](UPDATE-CHECK-4.1.6-2026-12-29.md) · [전체 비교 CSV](audit/2026-12-29-spt-4.1.6-mods.csv)
>
> **4.1.6 진행 기록** · [기준 백업과 37개 배포본 검사](audit/2026-12-29-spt-4.1.6-run.md)
>
> **4.1.6 작업표** · [13단계 순서](UPDATE-CHECK-4.1.6-2026-12-29.md#steps37) · [공통 검증](UPDATE-CHECK-4.1.6-2026-12-29.md#checks37) · [37개 모드별 체크리스트](UPDATE-CHECK-4.1.6-2026-12-29.md#tasks37) · [최종 확인](UPDATE-CHECK-4.1.6-2026-12-29.md#finish37)
>
> **4.1.6 시험 후보 37건** · [충돌·중단 기준](UPDATE-CHECK-4.1.6-2026-12-29.md#risk37) · [설정·한글화](UPDATE-CHECK-4.1.6-2026-12-29.md#settings37) · [백업](UPDATE-CHECK-4.1.6-2026-12-29.md#backup37) · [롤백](UPDATE-CHECK-4.1.6-2026-12-29.md#rollback37)
>
> **버전·의존성 점검** · [SPT 4.1.6 설치본과 공식 5.0.1 비교](UPDATE-CHECK-2026-12-29.md) · [317개 모드별 배포 현황](audit/2026-12-29-spt-5.0.1-mods.md) · [필터용 CSV](audit/2026-12-29-spt-5.0.1-mods.csv)
>
> [5.0.1 의존성 104건](audit/2026-12-29-spt-5.0.1-mods.md#deps5) · [대체·자체 제작 215건](audit/2026-12-29-spt-5.0.1-mods.md#options) · [Forge 후보 51개](audit/2026-12-29-spt-5.0.1-mods.md#alternatives) · [자체 프로젝트 24종](UPDATE-CHECK-2026-12-29.md#local-port)
>
> SPT 본체는 4.1.6을 유지했다. 아래 이전 수치와 인계는 각 작업 당시의 기록이다.

대상: `E:\Spt` (SPT 4.1.6, EFT 0.16.9.5.40743).
**2026-11-19 기준 모드 317개 / 설치 파일 16,283개**(`INSTALLED-MODS.md`, 설치 기록 `OK — 0/0`) + **직접 만든 것 24개**(`src/`, 테스트 프로젝트 제외. 그중 자기 이름의 설치 자리를 가진 것 20개 — 아래 "직접 만든 모드" 절). **서버 모드 185개**(11-19 17:05 기동 `ModLoader: 총 185 개`), **게임 플러그인 256개**(11-19 17:39 기동 `256 plugins to load`, `[Error` 1 · `[Fatal` 0). 11-11 값(305개 · 서버 174 · 플러그인 248)에서 늘어난 경위는 `INSTALLED-MODS.md` 머리말.

> **15차(15-A PPES — 기존 맵의 좀비)까지 들어갔다.** 차수별 설치 목록은 [INSTALLED-MODS.md](INSTALLED-MODS.md), 12~15차 경위는 각 차수 제목에 걸린 계획·후보 문서, 10·11차 결과는 [STAGE10-RESULT.md](STAGE10-RESULT.md)·[STAGE11-RESULT.md](STAGE11-RESULT.md), 계획은 [PLAN-STAGE10.md](PLAN-STAGE10.md).
> 11월 19일 마지막 인계는 [HANDOVER-2026-11-19-3.md](HANDOVER-2026-11-19-3.md)(**오후의 PPES·좀비 세션** — 설치본과 문서 대조(버전 둘·locale 수·직접 만든 모드 절), AirdropProbe 제거, 기존 맵 좀비 후보 조사 → **15-A PPES**, 세관·인터체인지용 자체 모드 **ZombieMapInfection**, PPES 서버 페이지·인게임 한글화, 세관 레이드에서 감염자 71명 출현·공격 확인. PR #149~#153). 그 앞은 [HANDOVER-2026-11-19-2.md](HANDOVER-2026-11-19-2.md)(**TraderListView 사용자 제보 둘** — 목록에서 미조사 물건을 격자처럼 "알 수 없는 아이템"·실루엣으로 감추고, 우클릭 문맥 메뉴(조사 등)를 연다. 게임에서 확인. 오후의 PPES·좀비 작업은 PR #149~#153). 그 앞은 [HANDOVER-2026-11-19.md](HANDOVER-2026-11-19.md)(**TraderListView 실제 구매 확인** — 통화·물물교환 구매가 목록에서 되고 재고가 곧바로 준다. 레프 상자의 구매 제한 숫자가 안 주는 것은 게임 창·서버도 같아 이 모드 밖의 일이다. 설치 목록 로드 수를 서버 183 · 플러그인 256 으로 고쳤다). 그 앞은 [HANDOVER-2026-11-18-3.md](HANDOVER-2026-11-18-3.md)(**ISB 2시간 스폰·모드 페이지 일괄 점검** — ISB 맵마다 분대 4~5개를 2시간에 나눠 짰고, 서버 모드 페이지 14개를 훑어 SAIN·Lots of Loot·CCI·UltimateFlea 경제·TheBlacklist 희소 매물 다섯을 중상급/권장값으로 바꾸고 나머지는 사용자 값을 지켰다. UltimateFlea 풀이 TheBlacklist 되살림 674건을 다시 연 것을 실측했고 그대로 두기로 했다. 서버 재기동 후 반영 확인). 그 앞은 [HANDOVER-2026-11-18-2.md](HANDOVER-2026-11-18-2.md)(ProfilePorter 툴팁·창 배치·상한 4096)와 [HANDOVER-2026-11-18.md](HANDOVER-2026-11-18.md). 그 앞은 [HANDOVER-2026-11-17-2.md](HANDOVER-2026-11-17-2.md)(**14차 새 모드** — Hideout Interiors·Hideout Last Stand(첫 습격 승리)·Satellite·T Override 를 넣고, T Override PageUp 메뉴를 한글화하려고 SptKoreanConfig 에 함수 결과·인자·인스턴스 필드 바꾸기를 더했다. 좀비 모드(SPZombies + 선행 6)는 넣었다가 FogSix 안개·낮 조명으로 화면이 하얗게 날아가 뺐다. Skill Cap 100 은 Skills Extended 와 비호환이라 넣지 않았다. F12 5,475/5,475 · 지금 서버 183 · 플러그인 255). 그 앞은 [HANDOVER-2026-11-17.md](HANDOVER-2026-11-17.md)(**인게임 메뉴 F6·F7·F8·F10·F12 한글화** — F12 창이 Better BepInEx 라 틀이 영문이던 것, F6 SAIN 프리셋 화면, F8 두 편집기, F10 ImpactCue 를 메서드 범위 문자열 패치와 ko-KR 판으로 잡고 용어를 통일했다. 로그는 "전부 사용됨"이었지만 화면을 찍어 정적 생성자 글자가 남은 것을 찾아 고쳤다. F12 5,195/5,195 · 지금 서버 181 · 플러그인 252). 그 앞은 [HANDOVER-2026-11-16-2.md](HANDOVER-2026-11-16-2.md)(**서버 웹 화면 한글화** — 모드 카드 15장, 모드 페이지 안쪽 전부를 번역기 `ko-ui.js` 로 잡고 모드 순서로 다시 점검해 번역할 UI 문구 3,627 → 0. 웹에 남던 아이템 이름은 게임 locale(`SptKoreanLocale`)에 넣어 QuestCodex 미번역 849 → 75, locale 사전 `8804/8804`. 지금 서버 181 · 플러그인 252). 그 앞은 [HANDOVER-2026-11-16.md](HANDOVER-2026-11-16.md)(**프레스티지 이전 창고** — 격자 8×12·허용 목록 528 id·클라이언트 관문 둘을 떼고, 3332 Prestige Perks 가 전송 물건을 코인으로 바꿔 먹는 것을 막았다). 그 앞은 [HANDOVER-2026-11-15.md](HANDOVER-2026-11-15.md)(**11-14~11-15 이틀** — 11-14 는 검사 아홉으로 재는 날이었고(922·3171 의 결속 표시가 떨어진 것, 로드 수 175/248, 옛 해제본과 견주던 검사를 고친 것), 11-15 에 **밀려 있던 업데이트 18개(15.8GB)를 전부** 올렸다. 그 사이 결함 셋을 가렸다 — **플리를 막던 상인 마커**(Moe-TradeMarker, AIOTrader 만 예외), **프리셋 화면의 유령 모델**(Combat Log 의 사망 화면 가해자 모델), **포터 격자의 겹침**(접힌 아이템을 편 크기로 그렸다 — 95→24→**0**). 체력 기준값을 SVM 값에서 출발하게 바꾸고(PMC 1,550 · 스캐브 7,011), **12차**로 고정 소프트 아머를 떼는 모드를 넣었다. 지금 서버 176 · 플러그인 250 · F12 한글화 **5,184/5,184**). 그 앞은 [HANDOVER-2026-11-13.md](HANDOVER-2026-11-13.md)(**사용자가 준 다섯 갈래를 모두 닫았다** — F12 한글화 `5,155/5,155`, 총기 부품 끊긴 참조 0 과 인게임 부착 확인, 플리 수치 불변, 레벨 잠금은 **끈 채로 두기로 결정**, 제작 모드엔 창 모양 기억과 `꾸러미로 저장`. 그 과정에서 제보 **다섯**을 고쳤다 — 마지막은 **편집기와 교환창이 서로를 몰라** 저장이 거절되던 것이다). 그 앞은 [HANDOVER-2026-11-11.md](HANDOVER-2026-11-11.md)(**성능·메모리** 한 줄기 — 게임이 스스로 적는 값으로 한 기동에 2,367 → 6,696 MB 를 쟀고, 남의 리뷰 185건 중 아이스브레이커 보고를 우리 로그의 `[PerfCensus]` 로 교차검증해 **off-map 작업을 가리는 플러그인을 만들어 넣었다**. VRAM Cleaner 설치로 11차를 시작했다). 그 앞은 [HANDOVER-2026-11-10.md](HANDOVER-2026-11-10.md)(외부 모드 업데이트 20개를 모두 올리고 서버·게임·레이드에서 쟀다. 설정·번역이 날아갈 자리 넷을 막았고 아이템 이름 한글화를 시작했다. 이어 **설치본 46 GB 와 프로필을 떠서 구글 드라이브에 올리고**, 이 저장소를 **처음으로 GitHub 원격에 올렸다**). 그 앞은 [HANDOVER-2026-11-09.md](HANDOVER-2026-11-09.md)(ProfilePorter 완료 — 파일 지우기·세부 보기 창, 격자 자리 결함, 창을 스스로 찍게 만든 `--shot`).

> 8차까지가 절차를 거친 설치고, 그 뒤 **절차 밖에서 들어온 8개**는 2026-10-28 에 설치 기록을
> 뒤늦게 복원해 문서에 올렸다. 당시 기록이 아니라 "지금 가진 파일" 목록이다 —
> [REVIEW-LOAD-ORDER.md](REVIEW-LOAD-ORDER.md) 와 INSTALLED-MODS.md 의 "절차 밖에서 들어온 것"
> 절을 함께 본다.

## 먼저 볼 문서

| 문서 | 내용 |
| --- | --- |
| [MODS-GUIDE.md](MODS-GUIDE.md) | 설치된 모드가 무엇을 하는지 — 기능별 묶음, 직접 만든 것, 결속 목록, **알려진 충돌**, 지우면 안 되는 파일, 손볼 설정 |
| [REVIEW-MODS-AUDIT-2026-11-12.md](REVIEW-MODS-AUDIT-2026-11-12.md) | **네 갈래 점검(2026-11-12)** — 한글화 누락(퀘스트는 구멍 0, 남은 것은 아이템 이름 17,512항목), 총기 부품 로드(총기 1,038종·칸 6,846개 전수 — 약실 0결함·빈 `mod_launcher` 18칸은 바닐라, **끊긴 부품 참조 33회**는 모드가 만든 것이고 서버도 554줄로 적는다), 플리마켓을 덮어쓰는 모드 12+30개의 순서와 최종 상태(**TheBlacklist 가 UltimateFlea 보다 뒤에 돈다**), 레벨별 구매·판매 제한은 **UltimateFlea 가 이미 2,148개 잠그고 있다** |
| [REVIEW-FIVE-ASKS-2026-11-13.md](REVIEW-FIVE-ASKS-2026-11-13.md) | **다섯 갈래 조사(2026-11-13)** — 위 네 갈래를 하루 뒤에 **다시 재고** 다섯째(제작 모드)를 더했다. 퀘스트·플러그인 사전은 관문 통과, 총기 끊긴 참조는 **0회**로 유지, 플리마켓 수치는 그대로. **가격표는 화면마다 다르고**(QuickSell 401k ↔ ShowMeTheMoney 321k, 3단계에서 확인), **레벨 잠금은 꺼져 있다**(`levels.json` 세 손잡이가 `false`) — 11-12 의 "이미 잠겨 있다" 는 지금 사실이 아니고, **끈 채로 두기로 정했다**(2026-11-13, 사용자 결정 — 켜야 할 것으로 읽지 않는다). AirdropCaller 창의 잘리는 글자 넷과 ProfilePorter 메인 창에 화면 관문이 없는 것도 적었다 |
| [REVIEW-LOAD-ORDER.md](REVIEW-LOAD-ORDER.md) | **로드 순서와 기능 겹침 점검** — 순서를 바꿀 수 있는지, 어느 설정이 죽어 있는지. 실측 방법도 적었다 |
| [REVIEW-INTEGRATION-MOD.md](REVIEW-INTEGRATION-MOD.md) | **중복 기능을 통합 모드로 모을 수 있나** — 마지막에 로드되는 모드를 만들 수 있다는 것을 서버 코드로 확정하고(`OnLoadOrder`), 무엇까지 되고 무엇이 안 되는지와 권하는 범위를 적었다 |
| [INSTALLED-MODS.md](INSTALLED-MODS.md) | 지금 설치된 모드 전체 — 버전, 게임/서버 위치, 프로필 결속 여부, 설치 기록 (**자동 생성**, 직접 고치지 않는다) |
| [UPDATE-CHECK-2026-11-15.md](UPDATE-CHECK-2026-11-15.md) | **모드 업데이트 18개(2026-11-15)** — 밀려 있던 것을 **전부 올렸다**(15.8GB). 묶음 U-A~U-F 로 나눠 결속 모드는 하나씩 넣었고, 기동 11회가 모두 `총 175 개` · 거부 0 · 고유 48 · 번들 1 이다. 새 판이 싣지 않는 설정(Ultimate Flea 의 레벨 잠금 끈 값, ORBIT 의 zones, Amonya 의 id 표, Interchange 의 F12)은 **지켜 뒀다**. 2010 DWV 는 **5.0.1 메이저**라 클라이언트 플러그인이 하나 늘었다(다음 게임 기동에서 248 → 249). 게임 쪽은 아직 안 봤다 |
| [CHECK-2026-11-14.md](CHECK-2026-11-14.md) | **모드·문서 확인(2026-11-14)** — 검사 아홉을 돌린 결과. 설치 기록 `OK — 0/0`, F12 `5,155/5,155`, 우리 DLL 넷이 빌드와 같음. **업데이트 17개**가 밀려 있고, 922·3171 은 **제작자가 결속 표시를 뗐다**. 실측값을 갈았다(서버 175 / 플러그인 248, 늘어난 셋은 우리 모드). `check-installed-vs-extracted` 가 **옛 해제본과 견주던 것**을 고쳤고(1453 MSGA 거짓 경보), Forge 밖 4개도 손으로 봐 넷 다 최신임을 확인했다 |
| [UPDATE-CHECK-2026-11-09.md](UPDATE-CHECK-2026-11-09.md) | **외부 설치 모드 업데이트 점검** — 업데이트 있는 20개, 설치 후 수정된 것 가리기(md5 대조), 묶음별 업데이트 계획. 다시 재는 도구는 `check-mod-updates.mjs`·`check-installed-vs-extracted.mjs` |
| [EXPORT-2026-11-10.md](EXPORT-2026-11-10.md) | **설치본 추출·백업** — 설치된 모드와 설정을 통째로 떠서(16,622개 / 46 GB) 압축하고 구글 드라이브에 올린 기록. 담는 기준 두 길, 서버가 떠 있는 채로 뜰 때의 안전장치, 되돌리는 방법. 도구는 `tools/export/` |
| [WORKLOG.md](WORKLOG.md) | 단계별 작업 이력, 발생한 문제와 조치, 바로잡은 안내 |
| [BACKLOG.md](BACKLOG.md) | **나중에 할 일** — 작업 중에 범위 밖으로 미룬 것만. 후보 목록이 아니라 하기로 정한 것 |
| [PROCEDURE.md](PROCEDURE.md) | 모드 추가 절차(조회→다운로드→해제→충돌 검사→설치→**기록 검사**→검증→되돌리기), SVM 메모, 무시해도 되는 로그 메시지 |
| [audit/2026-11-06-install-audit.md](audit/2026-11-06-install-audit.md) | **설치본 정합성 감사 7항목** — 기록↔파일 대조, 중복 기록, 서버 모드 수, 플러그인 DLL↔로드, 고아 cfg, SPT 버전 표기, 테스트 출력. 하위 세션이 만들고 컨트롤러가 숫자를 다시 재어 **결론 두 곳을 정정**했다(실제 손실 0건) |

## 차수별 계획과 결과

| 문서 | 내용 |
| --- | --- |
| [STAGE8-RESULT.md](STAGE8-RESULT.md) | **8차 결과 한 장 요약** — 넣은 14개, 넣지 않기로 한 4개와 이유, 뺀 1개, 설치 중에 고친 다섯 가지. 나머지 8차 문서로 링크가 걸린다 |
| [PLAN-STAGE8.md](PLAN-STAGE8.md) | 8차 계획 — OP·AI 동료·HUD 포팅본. 단계별 순서와 8-C 결과 절 |
| [COMPARE-STAGE8-B.md](COMPARE-STAGE8-B.md) | 8-B 택일 3건 비교 — 설치본 설정과 후보 DLL 을 직접 열어 대조 |
| [REVIEW-STAGE8-D.md](REVIEW-STAGE8-D.md) | 8-D 치트 표시 2개 검토 + Tushonka F12 설정 확정 |
| [CANDIDATES-ZOMBIES.md](CANDIDATES-ZOMBIES.md) | **기존 맵에 나오는** 대체 좀비 모드 후보(2026-11-19) — SPT 에 내장된 2024 감염 이벤트가 `enabled: false` 로 꺼져 있다는 것, SVM 할로윈 스위치로는 좀비가 안 나온다는 것(역컴파일), 1순위 PPES |
| [CANDIDATES-OP-416.md](CANDIDATES-OP-416.md) | 외부 OP 모드 목록 58개를 Forge 로 재검증한 결과 |
| [PLAN-STAGE7.md](PLAN-STAGE7.md) / [CANDIDATES-STAGE7.md](CANDIDATES-STAGE7.md) | 7차 계획과 후보 65개 |
| [PLAN-STAGE6.md](PLAN-STAGE6.md) | 6차 계획 — sp-mod 밖(GitHub·Nexus)까지 훑은 결과 |
| [PLAN-STAGE5.md](PLAN-STAGE5.md) | 5차 계획과 실행 결과 |
| [CANDIDATES-416.md](CANDIDATES-416.md) / [CANDIDATES-GUN-TRADER.md](CANDIDATES-GUN-TRADER.md) | 미설치 후보 136개 / 총기·상인 재조사 27개 |
| [CANDIDATES-ATTACH-COMPAT.md](CANDIDATES-ATTACH-COMPAT.md) | `All In Weapon` 대신 **총기별로** 부착물 호환을 정하는 수단 — 후보 2개의 소스를 읽어 본 결과와, 직접 만드는 쪽의 셈 |
| [CANDIDATES-LIST-127534.md](CANDIDATES-LIST-127534.md) | 공개 목록 "Encode's Mod List Vol. 1"(모드 215개)에서 **이 설치본에 없는 125개**를 분야별로 — 용량·결속·의존성 포함. 설치 불가 5개와 선행 모드가 막는 3개도 적었다 |
| [REVIEWS-PERF-2026-11-11.md](REVIEWS-PERF-2026-11-11.md) | **설치 모드의 성능 관련 사용자 리뷰** — Forge 는 댓글 API 가 없어 Livewire 로 읽었다(모드 312개 / 댓글 5,077건 중 성능 언급 185건). 우리 로그로 교차검증된 Icebreaker `[PerfCensus]`·Interchange 프레임당 1,400회, 재현되지 않은 Hideout Cat, 이미 고쳐진 넷, 사라진 모드 둘 |
| [MEMORY-AUDIT-2026-11-11.md](MEMORY-AUDIT-2026-11-11.md) | **메모리 실측** — 게임이 스스로 적는 `totalMemoryBeforeCleanUp` 로 한 기동(3시간 17분)에 2,367 → 6,696 MB 를 쟀다. 의심했다가 아닌 것으로 밝혀진 넷(airdrop heartbeat·Moe-TradeMarker·Wishlist 캐시·ReflectSix), 남는 의심 셋, 모드를 더하지 않고 고칠 거리, 다음 기동에서 할 A/B |
| [CANDIDATES-PERF.md](CANDIDATES-PERF.md) | **성능·메모리 정리 후보 10개**(2026-11-11) — 4.1.6 호환 751개를 카테고리까지 훑어 추렸다. 이미 깔린 성능 모드 10종, 봇 쪽 셋의 겹침과 Smoothie×PiP Disabler 의 `✓½`, 4.1.6 버전이 없어 차단된 10개의 사유 |
| [CANDIDATES-SOFT-ARMOR-SWAP.md](CANDIDATES-SOFT-ARMOR-SWAP.md) | **고정 소프트 아머를 떼는 모드 조사(2026-11-15)** — 설치본의 방탄판 모드 넷은 모두 탈착 가능한 판 쪽이고, 옛 후보 둘(1270·1828)은 4.1.6 이 끊겼다. 사흘 전 나온 **Armor Tweaks and Additions**(3355)의 `Soft Armor Swap` 이 그 기능이고, 받아서 설정 틀까지 본 뒤 **12차로 넣었다**(모듈 넷은 따로 끈다) |
| [STAGE11-RESULT.md](STAGE11-RESULT.md) | **11차(성능·메모리) 결과** — 11-A VRAM Cleaner 1.1.0. 받은 바이트·md5·겹침·서버 시험(216초, 174 그대로)·기록 검사. **2026-11-12 기동으로 재어졌다** — `248 plugins to load`·`VRAMCleaner loaded!` 둘 다 확인됐고, 기대했던 F12 항목은 `.cfg` 가 생기지 않아 **아예 없다**(사전에 더할 줄도 없다) |
| [STAGE10-RESULT.md](STAGE10-RESULT.md) | 10차 단계별 **실측 결과** — 기준선, 10-A·10-B, 설치 후 게임 기동 확인. 플러그인 수가 왜 +4 인지(라이브러리 DLL·GUID 충돌), F12 한글화 위험, 다음 단계 판정 기준에 더할 것 |
| [plans/2026-11-17-six-mods-install-plan.md](plans/2026-11-17-six-mods-install-plan.md) | **14차(2026-11-17) 계획과 결과** — Hideout Interiors·Hideout Last Stand(첫 습격 승리)·Satellite(+포트 맵 4)·T Override(PageUp 메뉴 한글화, LootNet.Fika 를 꺼야 켜진다)를 넣었다. **SPZombies(선행 6 + 맵)는 넣었다가 뺐다** — 좀비 맵이 FogSix 안개·낮 조명으로 하얗게 날아갔다(§15). **Skill Cap 100 은 Skills Extended 제작자가 비호환을 밝혀 넣지 않았다.** 매니페스트 `download/manifest-stage14.json` |
| [PLAN-STAGE10.md](PLAN-STAGE10.md) | 위 두 후보 문서를 **순차 설치·시험 계획**으로 묶은 것 — 설치 전 결정(10-0, 전부 끝남), 부착물 호환 단독 단계(10-A), 넣는 모드 121개를 17단계로. 단계마다 통과·멈춤 판정과 되돌리기를 적었다. 차수가 10인 이유는 생성기의 9차가 "절차 밖에서 들어온 것"에 이미 쓰여서다 |

## 사고와 수정 기록

| 문서 | 내용 |
| --- | --- |
| [fixes/2026-11-15-profileporter-grid-overlap-is-real-data.md](fixes/2026-11-15-profileporter-grid-overlap-is-real-data.md) | **포터 격자의 겹침 — 접힘을 안 봤다**(2026-11-15). `upd.Foldable.Folded` 를 빼먹고 편 크기로 그렸다. 가로만 줄여서는 모자라 **가로·세로 둘 다(음수 무시)** 줄여야 겹침이 0 이 된다(95→24→0). `SizeReduceDown` 은 SPT 모델에 없어 `JsonExtensionData` 에서 꺼낸다. **"자료가 겹쳤다" 고 단정했던 오판 기록**도 그대로 남겼다 |
| [fixes/2026-11-15-health-max-differs-svm-vs-healthperlevel.md](fixes/2026-11-15-health-max-differs-svm-vs-healthperlevel.md) | **체력 최대값이 화면마다 다른 까닭**(2026-11-15) — SVM 은 DB 틀에, Health Per Level 은 프로필에 쓴다. 사용자가 길 C 를 골라 `base_health` 를 SVM 값으로 옮겼다(PMC 1,550 · 스캐브 7,011) |
| [fixes/2026-11-14-trademarker-flea-and-preset-ghost-model.md](fixes/2026-11-14-trademarker-flea-and-preset-ghost-model.md) | **플리를 막던 상인 마커와 프리셋 화면의 유령 모델**(2026-11-14~15) — 앞은 Moe-TradeMarker(AIOTrader 만 예외로 풀었다), 뒤는 Combat Log 의 `사망 화면에 가해자 모델`(끄고 다시 죽어 확인) |
| [fixes/2026-10-27-pit-stash-ammo.md](fixes/2026-10-27-pit-stash-ammo.md) | **봇 AI 정지 사건 전말** — 9x19 탄창의 5.56 탄 때문에 PIT 동료 생성이 깨지고, 반쯤 만들어진 동료 기록이 레이드를 망가뜨렸다. 내가 세운 가설 셋 중 둘이 틀린 경위도 적었다 |
| [fixes/2026-10-28-olympus-missing-item-ids.md](fixes/2026-10-28-olympus-missing-item-ids.md) | **서버 오류 48건의 전말** — Olympus 가 만들지 않는 아이템 id 48개를 참조한다. 증거·배제한 후보·제작자 보고용 영문 정리와 id 48개 전체 |
| [fixes/2026-10-27-pit-lootpatrol-nre.md](fixes/2026-10-27-pit-lootpatrol-nre.md) | PIT `LootPatrolLayer.GetDecision` NullReference 조사 + 제작자 보고용 영문 정리 |
| [fixes/2026-11-05-aicoreagent-invalidcast.md](fixes/2026-11-05-aicoreagent-invalidcast.md) | **BigBrain 봇 업데이트에서 매 프레임 InvalidCast 4,524줄** — STM 을 Release 로 다시 깐 뒤 0줄이 됐지만 그때 변수를 둘 바꿔 **원인은 미확정**이다. 진단용 finalizer 를 어떻게 짰는지도 적었다 |
| [fixes/2026-11-13-inventory-save-conservation-rollback.md](fixes/2026-11-13-inventory-save-conservation-rollback.md) | **저장이 디스크 확인에서 되돌려진다** — 12게이지 탄이 680 → 700 으로 늘어 보존 판정에 걸렸다. **아무것도 쓰이지 않았다.** 제출 단계는 제출본만, 디스크 단계는 제출본+보존된 것을 봐서 **둘이 다른 것을 보고 있었다** — 쓰기 전에 최종 상태로 한 번 더 보게 맞췄다. **20발이 어디서 났는지는 아직 모른다**(tpl 별 내역을 적게 해 뒀다) |
| [fixes/2026-11-13-stash-transfer-silent-drops.md](fixes/2026-11-13-stash-transfer-silent-drops.md) | **스태시 교환창에서 가방 안의 것을 끌면 아무 일도 안 일어난다** — 서버 로그에 전송 요청 자체가 없었다. 정책대로 거른 것인데(바닥에 놓인 것만 건넨다) **말해 주지 않아** 결함처럼 보였다. 이유를 상태줄에 적고 막게 고쳤다. **그 뒤 열었고(§4) 유령까지 잡았다(§6)** — 막고 있던 것은 판정 한 줄과 창의 관문 둘뿐이었다. 옮긴 것이 게임 화면에 남던 것은 복제가 아니라 **돌고 있는 게임에 알리지 않아서**였고, 보험이 쓰던 길로 밀어 넣게 고쳤다. **인게임에서 양방향 확인됐다** |
| [fixes/2026-11-13-stm-gear-editor-clears-session.md](fixes/2026-11-13-stm-gear-editor-clears-session.md) | **장비 편집기를 닫으면 화면의 세션이 함께 사라진다** — 장비 편집을 다녀온 뒤 스태시 교환이 격자가 아니라 **옛 목록형**으로 떴다. 범인은 덮개의 정리 코드가 화면의 것인 `ActiveProfileSession`·`ActiveProfileInventoryController` 까지 비우던 것이고, 로그가 분기를 적고 있어 바로 짚였다. 두 줄을 지워 고쳤다(컴파일 경고 0). **설치하고 인게임에서 닫았다**(11-13, 경고 4회 → 0회) |
| [fixes/2026-11-11-icebreaker-offmap-guard.md](fixes/2026-11-11-icebreaker-offmap-guard.md) | **아이스브레이커 백포트가 다른 맵에서도 하는 일 둘** — 60초마다 LOD 전수조사(`[PerfCensus]`, 우리 라이트하우스 58,529개)와 매 프레임 씬 이름 읽기. 설정으로는 못 끈다(`DevMode`·`DiagHotkeys` 꺼진 채로 돌았다). 밖에서 두 메서드만 가리는 플러그인 `src/IcebreakerOffMapGuard`. **첫 설치본(11-11)은 F12 열쇠의 홑따옴표 때문에 `Awake` 가 터져 아무것도 가리지 못했다**(11-12 17:11 기동에 `[PerfCensus]` 3회). 19:07 에 고쳐 다시 넣었고 **21:36 기동에서 걸린 것을 확인했다** — hideout 에서 census 0회(§6·§7) |
| [fixes/2026-11-06-lighthouse-rework-load-stall.md](fixes/2026-11-06-lighthouse-rework-load-stall.md) | **리워크 라이트하우스 진입 로딩 멈춤** — 멈춘 자리(심장박동 정지)와 두 번의 메모리 실측. 1차는 남은 4,466 MB 에서 멈추고 2차는 **72 MB 에서 47분을 돌아**, 메모리 여유로 설명하려던 가설을 거뒀다. **원인 미확정** |
| [fixes/2026-11-06-apply-inventory-accepts-overlap.md](fixes/2026-11-06-apply-inventory-accepts-overlap.md) | **`apply-inventory` 가 격자 겹침을 거절하지 않는다** — 실측과 되돌림(295개, 차이 0). 처음 "설계와 모순 아님" 으로 닫았다가 **계획 5 재작성에서 요건이 떨어져 나간 것**으로 정정한 경위도 적었다 |
| [fixes/2026-11-05-raid-end-crash-mono.md](fixes/2026-11-05-raid-end-crash-mono.md) | 레이드 종료 후 게임 강제 종료 — 시각별 확인 사실과 좁히는 방법. **원인 미확정** |
| [fixes/2026-10-30-pipdisabler-scope-misalign.md](fixes/2026-10-30-pipdisabler-scope-misalign.md) | PiP Disabler 에서 고배율 조준경 시야가 광축 아래로 떨어진다 — 끄면 정상. 지금은 `.cfg` 다섯 값이 기본값이 아닌 상태로 증상이 없어 **그대로 둔다** |
| [install-records/README-removed-stale-lines-2026-11-06.md](install-records/README-removed-stale-lines-2026-11-06.md) | 철 지난 설치 기록 **26줄을 지운 내역** — 줄 단위 표와 근거. 기록을 지우는 일이므로 지운 것을 남겼다 |
| [mod-patches/stackunify-pinned-stacks.md](mod-patches/stackunify-pinned-stacks.md) | 구경 43종의 최대 스택을 **지금 쓰이던 값으로 고정**했다 — 한 구경 안에서 값이 갈려 있던 15종을 포함. 넣은 값 전체와 되돌리는 법 |
| [mod-patches/theblacklist-restore-author-bans.md](mod-patches/theblacklist-restore-author-bans.md) | 콘텐츠 모드 제작자가 막아 둔 아이템 858건을 플레아에서 다시 막았다 — **244건이라던 숫자가 틀렸던 경위**와 아직 열려 있는 114건 |
| [mod-patches/svm-currency-off.md](mod-patches/svm-currency-off.md) | SVM 과 BarterItemsStacks 가 같은 화폐 스택을 쓰고 있었다 — SVM 쪽 네 줄을 껐다. **되돌리는 법과 Greed 로 저장할 때 주의** |
| [mod-patches/505-olympus-firearmMags.md](mod-patches/505-olympus-firearmMags.md) | Olympus 가 없는 총기를 참조해 탄창 적용이 중간에 멈추던 것 — 12개 제거. **되돌리는 법과 원본 보관 위치** |
| [mod-patches/505-olympus-firearmMags-mags.md](mod-patches/505-olympus-firearmMags-mags.md) | 위 문서의 후속 — 같은 파일에서 **없는 탄창 41개**를 뺐다 |
| [external-mods/stage8-G-GamePanelHUD-port.md](external-mods/stage8-G-GamePanelHUD-port.md) | Forge 밖에서 받은 유일한 모드 — 출처·해시·바이러스 검사·라이선스 검토 |

## SPT Team Manager (STM) — 직접 만드는 포크

PIT Fireteam 의 포크. 다른 런처 프로필을 팀원으로 쓴다. **이 묶음은 먼저 인계 문서를 읽고 시작한다.**

| 문서 | 내용 |
| --- | --- |
| [STM-HANDOVER.md](STM-HANDOVER.md) | **STM 인계 (먼저 읽어라)** — 지금 설치본, 반드시 지킬 불변식 11가지, 코드 지도, 열린 항목, 다음 사람이 집을 거리 |
| [specs/2026-10-31-spt-team-manager-design.md](specs/2026-10-31-spt-team-manager-design.md) | 설계 — 왜 "빼는 쪽만" 쓰는지, 프로필 팀원과 용병이 어디서 갈라지는지 |
| [specs/2026-11-04-stash-parity-checklist.md](specs/2026-11-04-stash-parity-checklist.md) | **대조표** — 스태시 조작을 칸으로 세어 "내 스태시=O, 팀원 편집기=X" 를 추린 표. 미측정 칸이 없고, 남은 X 는 전부 "설계상 닫는다" 다 |
| [specs/2026-11-04-stash-operations-survey.md](specs/2026-11-04-stash-operations-survey.md) | 그 배경 조사 — 컨트롤러를 바꾸면 무엇이 서버로 나가는지(불변식 11 의 근거) |
| [specs/2026-11-04-death-strip-gate.md](specs/2026-11-04-death-strip-gate.md) | 사망 시 장비 삭제 관문 |
| [fixes/2026-11-05-aicoreagent-invalidcast.md](fixes/2026-11-05-aicoreagent-invalidcast.md) | Release 로 다시 깐 뒤 사라진 매 프레임 InvalidCast — **원인은 미확정** |

## 그 밖

| 문서 | 내용 |
| --- | --- |
| [SERVER-WEB-KOREAN.md](SERVER-WEB-KOREAN.md) | 서버 웹 설정창(SIC) 한글 로케일 |
| [REVIEW-KOREAN-LOCALIZATION.md](REVIEW-KOREAN-LOCALIZATION.md) | **F12 밖의 한글화 범위 검토** — 모드 메뉴·퀘스트·이벤트·장비·대사. 서버가 실제로 내려주는 `kr` locale 61,125항목을 재어 **영문 산문 18,798항목 / 208만 자**를 확인했고, 퀘스트가 왜 1순위인지·아이템 설명은 왜 번역해도 안 보이는지·ISB 자막은 파일만 넣으면 되는지를 실측으로 적었다. 권하는 단계와 먼저 정할 것도 있다 |
| [HANDOVER-2026-11-19-3.md](HANDOVER-2026-11-19-3.md) | **2026-11-19 오후 세션 인계 (최신)** — 설치본·문서 대조, AirdropProbe 제거, 15-A PPES 와 ZombieMapInfection(기존 맵·세관·인터체인지 좀비), PPES 서버 페이지·인게임 한글화, 세관 레이드 감염자 71명 확인. 11-16 ~ 11-19-2 인계는 위 머리말 줄에 차례로 있다 |
| [HANDOVER-2026-11-15.md](HANDOVER-2026-11-15.md) | **2026-11-15 세션 인계** — 11-14~11-15 이틀. 검사 아홉으로 재고, **업데이트 18개를 전부** 올리고, 결함 셋(상인 마커 플리 차단 · 유령 모델 · 포터 격자 접힘)을 가려 고쳤다. 체력 기준값을 SVM 쪽으로 옮기고 12차(소프트 아머 탈착)를 넣었다. **내가 두 번 틀린 기록**도 함께 적었다 |
| [HANDOVER-2026-11-13.md](HANDOVER-2026-11-13.md) | **2026-11-13 세션 인계** — 사용자가 준 다섯 갈래(한글화·총기 부품·플리 충돌·레벨 제한·제작 모드)를 **모두 닫고**, 그 과정에서 나온 제보 넷을 고쳤다. F12 `5,155/5,155`, 가방 안의 것도 스태시 교환으로 건너가고, 편집기에 `꾸러미로 저장` 이 생겼다. **탄 20발의 출처**(스태시 교환)까지 밝혀 고쳤고, 남은 것은 그 **인게임 확인** 하나 |
| [HANDOVER-2026-11-11.md](HANDOVER-2026-11-11.md) | **2026-11-11 세션 인계** — 성능·메모리. 후보 조사(751개 전수 훑기) → 메모리 실측(게임이 적는 값으로 2,367 → 6,696 MB) → VRAM Cleaner 설치(11-A) → 남의 리뷰 185건 교차검증 → 아이스브레이커 off-map 작업을 가리는 플러그인 작성·설치. 값을 치르고 배운 것 여섯, 다음에 집을 거리 여덟 |
| [HANDOVER-2026-11-10.md](HANDOVER-2026-11-10.md) | **2026-11-10 세션 인계** — 외부 모드 업데이트 20개(U-A~U-H)를 모두 올렸다. 업데이트가 설정·번역을 날리는 자리 넷, 한글 사전이 다른 모드의 꾸밈을 지우던 결함, 더한 도구 다섯, 값을 치르고 배운 것 여섯 |
| [HANDOVER-2026-11-09.md](HANDOVER-2026-11-09.md) | 2026-11-09 세션 인계 — ProfilePorter 완료. 내보낸 파일이 격자 자리를 통째로 잃던 결함(§20·§21)과 다시 보내기, 파일 지우기·세부 보기 창(설계·계획 2026-11-09), 그리고 **창을 스스로 찍게 만든 `--shot`** 으로 화면 여섯 군데를 고쳤다 |
| [HANDOVER-2026-11-08-2.md](HANDOVER-2026-11-08-2.md) | 2026-11-08 두 번째 세션 인계 — 요청 3(에어드랍 격자) 검증 완료, ProfilePorter 설계부터 P4(창)까지, BTR 대화 한글화 |
| [HANDOVER-2026-11-08.md](HANDOVER-2026-11-08.md) | 2026-11-08 첫 세션 인계 — A5-4 레이드 적립 실측, 요청 2~4 정리 |
| [HANDOVER-2026-11-07-2.md](HANDOVER-2026-11-07-2.md) | **2026-11-07 두 번째 세션 인계** — 요청 1(전적 적립) 인게임까지 완료, 요청 2(스태시 교환) 격자 화면과 끌어다 놓기, ISB 자막·명단 줄 수·버튼 글씨 고침, 설치 검사 도구 |
| [HANDOVER-2026-11-07.md](HANDOVER-2026-11-07.md) | 2026-11-07 첫 세션 인계 — 저널 복구 경로 실측, Airdrop 프리셋 전역화와 장비 뽑기, 묵은 문서 아홉 곳 정정. 설치본은 그대로 |
| [HANDOVER-2026-11-06.md](HANDOVER-2026-11-06.md) | 2026-11-06 세션 인계 — 10차 완료, F12 한글화 전수, 설치본 감사, **게임 DB 퀘스트 네 묶음 한글화 완료**, 남은 미확정 |
| [HANDOVER-2026-10-26.md](HANDOVER-2026-10-26.md) | 2026-10-26 세션 인계 |
| [../src/SptKoreanConfig/README.md](../src/SptKoreanConfig/README.md) | F12 설정 창 한글화 플러그인 |
| [../src/SptKoreanLocale/README.md](../src/SptKoreanLocale/README.md) | **게임 DB locale 한글화 서버 모드** — 지금 **사전 22개 / 9,355항목**이다(2026-11-19 소스 기준, PPES 이벤트 퀘스트 546 포함 — 봇 역할 이름 23 · BTR 대화 44 · 아이템 이름 742(바닐라 28 · ISB 계열 378 · QuestCodex 퀘스트 아이템 336) · 퀘스트 이름 1,243 · 목표 3,482 · 설명 1,526 · 대사·메일 1,744). **사전에 값을 직접 쓰면 날아가는 실측**, `LazyLoad.AddTransformer` 로 가는 이유, **나중에 등록한 변환기가 이긴다**는 것(ExpandedTaskText 가 `int.MaxValue` 를 쓴다), 다시 펴낼 때 기준이 `en` 이어야 하는 이유, 묶음을 병렬로 나눠 번역할 때의 검사가 여기 있다 |
| [../src/PluginLocales/README.md](../src/PluginLocales/README.md) | **모드 폴더 안에 넣는 한국어 locale 5개 (1,647항목)** — ISB 무전·방송 자막 222줄, 보관함 정렬 창, 위시리스트 확장, 주변 아이템 패널, ImpactCue F10 설정 창(1,309). 모드마다 각각 어떻게 locale 코드를 고르는지 역컴파일로 확인한 표와, **모드 업데이트에 날아가므로 다시 넣는** 절차 |
| [../src/GridWindowScroll/README.md](../src/GridWindowScroll/README.md) | 가방·상자 내부 인벤 창을 화면 안에 가두는 플러그인 (보이는 칸 수 제한 + 스크롤) |
| [../src/StackUnify/README.md](../src/StackUnify/README.md) | 최대 스택 크기를 한 곳에서 정하는 서버 모드. **`PostLoad` 단계가 클라이언트에 닿는다는 실측**도 여기 있다 |

직접 만든 것은 **Forge 모드가 아니라 설치 기록에 없다.** INSTALLED-MODS.md 의 "다른 경로로 설치된 것"
표를 본다. 목록과 설계 문서는 아래 "직접 만든 모드" 절에 있다.

## 직접 만든 모드 (`src/`)

**24개**(테스트 프로젝트 제외, 여러 조각인 AirdropCaller·ProfilePorter·PrestigeStashRelax 는 하나로,
`ServerWebUiKorean` 은 ModCardKorean 에 묶어 센다). 그중 **자기 이름의 설치 자리를 가진 것이 20개**다 —
2026-11-19 실측으로 `BepInEx\plugins\` 에 9개(AirdropCaller ·
DynamicMapsFactionMarkers · GogglesWheel · GridWindowScroll · IcebreakerOffMapGuard ·
PrestigeStashRelax · SptKoreanConfig · SptTeamManager · TraderListView), `user\mods\` 에 14개(AirdropCaller ·
HelmetSlotUnion · ModCardKorean · PrestigeStashRelax · PrestigeTransferKeep · ProfilePorter · ScavRaidWaves ·
SlotCategoryRelax · SlotFilterSweep · SptKoreanLocale · SptTeamManager-ServerMod · StackUnify ·
WebConfigBridge · ZombieMapInfection)이고, AirdropCaller·PrestigeStashRelax·STM 은 양쪽에 걸쳐 있어 모드로는 20개다(AirdropProbe 는 같은 날 지웠고 ZombieMapInfection 을 더했다).
`AirdropCaller.exe`·`ProfilePorter.exe` 는 설치본 루트에 선다.
`PluginLocales`·`ServerWebKorean` 은 자기 폴더 없이 **남의 모드 폴더와 서버 웹에 파일로** 들어가고,
`CompatToggle`·`AirdropProbe` 는 지금 설치본에 없다.

| 모드 | 무엇 | 설계·계획 |
| --- | --- | --- |
| **SptTeamManager (STM)** | PIT Fireteam 포크. 다른 런처 프로필을 팀원으로 | [인계](STM-HANDOVER.md) · [설계](specs/2026-10-31-spt-team-manager-design.md) · 계획 [1](plans/2026-10-31-spt-team-manager-plan-1-foundation.md)·[2](plans/2026-11-01-spt-team-manager-plan-2-raid.md)·[3](plans/2026-11-02-spt-team-manager-plan-3-gear-editing.md)·[4](plans/2026-11-02-stm-plan4-kit-loadouts.md)·[5](plans/2026-11-03-stm-plan5-gear-parity.md)·[6](plans/2026-11-06-stm-plan6-accrual-and-stash-transfer.md) · [대조표](specs/2026-11-04-stash-parity-checklist.md) · [조사](specs/2026-11-04-stash-operations-survey.md) · [사망 관문](specs/2026-11-04-death-strip-gate.md) · [편집기 여섯](specs/2026-11-06-stm-six-checks.md) · [전적 대응표](specs/2026-11-07-stm-raid-tally-mapping.md) · [제거 조사](specs/2026-11-04-allinweapon-removal-survey.md) |
| **AirdropCaller** | 외부 창으로 보급을 부른다(`.Server`+`.Plugin`+`.App` 세 조각) | [설계](specs/2026-10-28-airdrop-caller-design.md) · [1단계](specs/2026-10-29-airdrop-stage1-findings.md) · [2단계](specs/2026-10-29-airdrop-stage2-result.md) |
| `AirdropProbe` | 보급 지점 측정기 + 드롭 시험(0.3.1). AirdropCaller 1단계용 — 둘 다 확인을 마쳐 **2026-11-19 에 지웠다**(지금 설치본에 없다) | 위 설계 §7.9 · [1단계](specs/2026-10-29-airdrop-stage1-findings.md) |
| **ProfilePorter** | 프로필 사이로 물건을 베낀다 — 격자로 골라 우편으로 보낸다(`.Server`+`.App` 두 조각) | [설계](specs/2026-11-08-profile-porter-design.md) · [인계](HANDOVER-2026-11-09.md) |
| `PrestigeStashRelax` | 프레스티지 **이전 창고**의 격자·품목을 넓힌다(서버 `PrestigeStashRelax` + 게임 `PrestigeStashRelaxClient` 두 조각) | [설계](specs/2026-11-15-prestige-stash-relax-design.md) · [계획](plans/2026-11-15-prestige-mods-install-plan.md) |
| `PrestigeTransferKeep` | 3332 Prestige Perks 가 전송 물건을 코인으로 바꾸는 것을 되돌린다 | [INSTALLED-MODS](INSTALLED-MODS.md) "다른 경로로 설치된 것" |
| `ModCardKorean` | 서버 웹 첫 화면 모드 카드와 웹 화면 한글화(`ServerWebUiKorean` 의 `ko-ui.js` 를 함께 싣는다) | [모드 페이지 검토](REVIEW-MOD-PAGE-KOREAN.md) · [웹 UI 감사](AUDIT-WEB-UI-KOREAN-2026-11-16.md) |
| `SptKoreanConfig` | F12 설정 창 한글화 | [README](../src/SptKoreanConfig/README.md) |
| `SptKoreanLocale` | 게임 DB locale 한글화 | [README](../src/SptKoreanLocale/README.md) · [범위 검토](REVIEW-KOREAN-LOCALIZATION.md) · [아이템 범위](specs/2026-11-06-item-locale-scope.md) · [계획](plans/2026-11-02-korean-localization-plan.md) |
| `PluginLocales` | 모드 폴더에 넣는 한국어 locale 4개 | [README](../src/PluginLocales/README.md) |
| `ServerWebKorean` | 서버 웹 설정창 한글 locale | [문서](SERVER-WEB-KOREAN.md) |
| `IcebreakerOffMapGuard` | 아이스브레이커 백포트가 **다른 맵에서도** 하는 일 둘을 밖에서 가린다(LOD 전수조사·매 프레임 씬 이름 읽기) | [경위·설계](fixes/2026-11-11-icebreaker-offmap-guard.md) |
| `GogglesWheel` | 야시경·실드 휠 | [설계](specs/2026-10-30-goggles-wheel-design.md) · [계획](plans/2026-10-30-goggles-wheel-plan.md) |
| `DynamicMapsFactionMarkers` | 지도에 세력 표시 | [설계](specs/2026-10-30-dynamicmaps-faction-markers-design.md) · [계획](plans/2026-10-30-dynamicmaps-faction-markers-plan.md) · [세력 조사](specs/2026-10-30-faction-identification-survey.md) |
| `GridWindowScroll` | 가방·상자 창을 화면 안에 가둔다 | [README](../src/GridWindowScroll/README.md) |
| `TraderListView` | 상인 화면 격자↔목록 전환·가격·이름·재고·등급 정렬, EDIT ASSORTS 겹침 해소 | [README](../src/TraderListView/README.md) · [설계](specs/2026-11-18-trader-list-view-design.md) · [계획](plans/2026-11-18-trader-list-view-plan.md) |
| `StackUnify` | 최대 스택을 한 곳에서 정한다 | [README](../src/StackUnify/README.md) |
| `HelmetSlotUnion`·`SlotCategoryRelax` | 슬롯 필터를 넓힌다(STM 편집기가 기댄다) | STM 인계 불변식 9 |
| `SlotFilterSweep` | 칸 필터에서 **없는 부품 id** 를 걷어낸다(기본은 세기만) | [감사](REVIEW-MODS-AUDIT-2026-11-12.md) |
| `ScavRaidWaves` | 스캐브 레이드 웨이브 | — |
| `WebConfigBridge` | 서버 웹 설정 다리 | — |
| `ZombieMapInfection` | 할로윈 좀비의 맵별 감염률 — 세관·인터체인지에도 나오게(15-A PPES 와 함께) | [README](../src/ZombieMapInfection/README.md) · [후보·설치](CANDIDATES-ZOMBIES.md) |
| `CompatToggle` | 호환 토글(**지금 설치본에 없다**) | [설계](specs/2026-10-26-compat-toggle-design.md) · [계획](plans/2026-10-26-compat-toggle-plan.md) |

그 밖의 조사 문서: [F12 메뉴 검토](specs/2026-10-26-f12-menu-review.md) ·
[모드 페이지 후보](specs/2026-10-26-modpage-candidates.md).

## 기록 폴더

| 폴더 | 내용 |
| --- | --- |
| `install-records/` | 설치 단위별 파일 목록 `installed-<Tag>.txt` (`모드폴더<TAB>E:\Spt 기준 경로`). **되돌릴 때 이 목록만 삭제**. 정합성은 `node tools/check-install-records.mjs` 로 재고 `OK — 0/0` 이어야 한다 |
| `audit/` | 설치본 정합성 감사 보고 |
| `download/` | 단계별 `manifest-stage*.json`, 크기 검증 `download-results*.json`, 경로 충돌 검사 `conflict-check-stage*.txt` |
| `server-tests/` | 설치 직후 테스트 서버 출력 |
| `fixes/`, `mod-patches/`, `external-mods/` | 위 "사고와 수정 기록" 참조 |
| `stage2-survey/` | 차수별 Forge 조회 원자료 |
| `specs/`, `plans/` | 직접 만든 플러그인 설계 |

`installed-<Tag>.dirs.txt`가 있으면 그 단계에서 **빈 폴더**를 만들었다는 뜻이다(모드가 폴더
존재를 요구하는 경우). 되돌릴 때 함께 지운다.

충돌 검사 결과 파일은 **설치 전** 것이다. 설치 후 다시 돌리면 자기가 깐 파일을 "이미 있는
경로"로 잡으므로 재생성하지 않는다.

## 설치 단위 이름

| 단계 | Tag | 모드 |
| --- | --- | --- |
| 1차 | `batch1`~`batch4` | UI·탄약 정보·개조 화면 편의 23개 |
| 2차 | `stage2-A`, `stage2-C`, `stage2-B1~B3` | 편의 5, SVM, WTT CommonLib·Armory·Artem |
| 3차 | `stage3-T1~T3`, `stage3-L1~L4` | Skipper·Open Sesame·give-ui, Lotus·Scorpion·Ref·HarryHideout |
| 4차 | `stage4-U1`, `stage4-U2` | Kaeno-TraderScrolling, TraderSpace |
| 5차 | `stage5A-<id>` ~ `stage5E-<id>` | A UI 21, B 총기 9, C 탄약 6, D 상인 10, E 치트·도구 6 |
| 6차 | `stage6A-<id>`, `stage6B-<id>`, `stage6C-<id>`, `stage6D-<이름>` | 상인·파츠. GitHub·Nexus 모드는 id 대신 이름(`gh-`·`nexus-` 접두) |
| 7차 | `stage7A`~`stage7E-<id>` | 방어구·탄환·파츠·상인 (C 조는 결속 26개를 하나씩) |
| 8차 | `stage8A-<id>` ~ `stage8G-gamepanelhud` | OP·AI 동료·HUD. 자세한 것은 [STAGE8-RESULT.md](STAGE8-RESULT.md) |
| 9차 | (없음) | 생성기가 "절차 밖에서 들어온 것" 에 이미 써 버린 차수다. 설치 단위 이름으로는 쓰이지 않는다 |
| 10차 | `stage10-A` ~ `stage10-O-<id>-<이름>` | 모드 121개를 17단계로. 결속 단계(10-K·10-L)와 대형 맵(10-M·10-O)은 **하나씩** 넣고 단계마다 멈췄다. 자세한 것은 [STAGE10-RESULT.md](STAGE10-RESULT.md) |

## 백업 경로와 과거 복귀점

12월 31일에 `../backup/`의 내용을 [Google Drive의 SPT-Mods-Backup/SPT-4.1.6_2026-12-30/](https://drive.google.com/drive/folders/12CvaETj7CHVizanKRNPOj4szZkzhXdRH)에 보관하고 로컬 사본을 정리했다. 아래 표는 [새 폴더에 복원](PROCEDURE.md#drive-restore)한 뒤 `backup/` 아래에서 찾을 경로다. Git에는 포함하지 않는다.

| 폴더 | 시점 |
| --- | --- |
| `416-1229/base/` · `416-1229/before-live-1230/` | **33개 업데이트 직전** 기준 사본과 변경 파일. `416-1229/live-1230/manifest.json`에 적용 전후 해시와 순서가 있다. [실사용 복구](fixes/2026-12-29-spt-416-trial.md#live-restore) |
| `416-1229/test/` · `416-1229/held-*/` | 과거 시험 전용. 실사용 복구 대상에서 제외한다. |
| `clean-2026-10-24/` | 모드 설치 전 BepInEx·서버 설정·doorstop 원본 |
| `profiles-before-batch2`~`batch4` | 1차 각 묶음 직전 |
| `profiles-before-stage2A`·`stage2C`·`stage2B`·`stage3` | 2~3차 |
| `profiles-before-stage5A`~`stage5E` (+ 결속 모드별 `-<id>`) | 5차 |
| `profiles-before-stage6A`~`stage6D` (+ `-<id>`) | 6차 |
| `profiles-before-stage7A`~`stage7E` (+ `-<id>`) | 7차. C 조는 결속 26개를 모드별로 떴다 |
| `profiles-before-stage8-A`·`-C`·`-E`·`-F`, `stage8C-2906` | 8차 |
| `profiles-before-remove-miyako`, `profiles-before-ammo-fix` | Miyako 제거 직전, 프로필 탄약 수정 직전 |
| `profiles-before-stage9-recovered` | 절차 밖 6개(결속 3개 포함)가 들어오기 전. **우리가 뜬 것이 아니라 SPT 자체 백업(`2026-10-27_08-34-54`, 현지 17:34)에서 건져 온 것**이다. `activeMods.json` 에 모드 106개만 적혀 있어 설치 전임을 확인했다 |
| `firearmMags.json.orig`, `LRH-config.jsonc.orig` | 8차에서 고치기 전 모드 설정 원본 |
| `svm-presets/`, `allinweaponunslotted-config`, `painter-assort-original.json` 등 | 모드 설정 수정 전 사본 |

결속 모드를 플레이한 뒤 빼야 하면 해당 단계 **직전** 백업으로 프로필을 되돌려야 한다.
