# Changelog

이 워크샵의 주요 변경 이력. 형식은 [Keep a Changelog](https://keepachangelog.com/) 기반. 시리즈 공통 표준은 제작자 내부 문서 `workshop-series-standard`를 따른다.

## [2026-12-18] — 최종 점검 반영

- B3: 이미 있는 Vault `CLAUDE.md`는 덮어쓰지 않고 더할 내용만 제안받음. 읽히면 안 되는 폴더는 요청에서 제외
- B5: 점검 결과를 워크샵 창에 적은 뒤 샘플 노트를 삭제(확인 근거가 남도록)
- 튜터: 시작 블록은 표를 보여 주고 번호로 받음(질문 도구의 선택지는 4개까지)

## [2026-12-17] — 전체 재검토 반영

### Changed (변경)

- **튜터:** 퀴즈 전에 산출물을 확인한다(Phase B 0단계). 건너뛰기는 설명만 줄인다. 자동 진행과 충돌하던 "한 턴에 EXPLAIN + QUIZ 금지"를 같은 블록으로 한정. 질문 도구가 없으면 채팅으로 출제
- **창과 진도:** 워크샵 창과 Vault 창을 구분하고 `progress.md`를 워크샵 폴더 맨 위로 고정. 템플릿은 전체 경로로 안내
- **B4:** Web Clipper 템플릿을 속성·본문으로 나눠 입력. 정리노트에 원문 링크 요구. 이미지 저장 방법 정정
- **B5:** index·log 갱신 규칙을 CLAUDE.md에 남기게 하고 성공 기준에 추가. 예약 작업의 놓친 실행 설명 보강
- **B6·B7:** Smart Composer를 커뮤니티 플러그인으로 정정, Bases·공식 CLI 안내 추가, 플러그인 권한 주의. 수집 스킬은 `/이름` 직접 호출로 시작하고 덮어쓰기 금지
- **사실 정정:** "AI는 폴더를 뒤지지 않는다" → 폴더 깊이는 약한 신호. RAG와 위키는 함께 쓸 수 있음. 계정 목록에 Ultra 추가, Teams → Team

### Added (추가)

- `scripts/check_blocks.py` — 블록 구조 검사
- LICENSE: 실습용 복사·수정과 팀 안에서의 전달을 허용한다고 명시
- 질문 도구가 없을 때 시작 블록도 채팅으로 선택

## [2026-11-14] — 공식 문서 대조 반영

### Changed (변경)

- **B5 자동화 안내 보강:** "자동화는 로컬 cron" → "로컬에서 — 데스크톱 앱의 로컬 예약 작업(Scheduled) 또는 cron/launchd". 앱 예약 작업은 앱이 열려 있고 PC가 깨어 있을 때만 실행됨을 명시 (설명 대본·안전 5번·Step 4·퀴즈 해설·README DON'T 표). 클라우드 에이전트가 로컬 vault에 접근하지 못한다는 내용과 퀴즈 정답(A)은 그대로.
- README 시리즈 위치 표기를 로드맵 기준(Lv.1~Lv.4 + 선택 분기)으로 추가.

## [2026-07-01] — 튜터 UX 개선 (설명 압축·단축키 견고화·자동 진행)

### Changed (변경)

- **STOP PROTOCOL Phase A:** EXPLAIN을 각 블록 상단 **🎙️ 설명 대본(≤6줄)** 기준으로 압축 설명하도록 명시. reference 원문 복붙·낭독 금지 → 장황한 설명 해소.
- **STOP PROTOCOL Phase B:** 퀴즈 채점·`progress.md` 갱신 후 **확인 없이 같은 턴에서 다음 블록 자동 진행**. 학습자가 "다음"을 직접 타이핑하던 마찰 제거(선택 부록 Block 6·7·마지막 블록만 1회 확인, "그만/멈춰"로 언제든 정지).
- **단축키 일괄 제거:** 개별 단축키(`Cmd+O`·`Cmd+Shift+F` 등)를 Block 1 표·EXECUTE·설명대본에서 **전부 삭제**. 유일하게 남긴 키 = 명령 팔레트 `Cmd/Ctrl+P`. 나머지 기능은 팔레트에서 이름으로 검색하거나 리본/메뉴로 연다.

### Added (추가)

- 전 8블록 EXPLAIN 상단에 **🎙️ 설명 대본** 콜아웃(낭독용 3~5불릿 요약, 세부는 학습자가 물을 때만).
- SKILL "절대 하지 않을 것"에 **reference 밖 단축키 지어내기 금지** 가드레일.

> 근거: 실제 구동 피드백 3건(장황한 설명 / 무효 단축키 안내 / 퀴즈 후 '다음' 수동 입력). block1 단축키 값 자체는 [공식 문서](https://obsidian.md/help/plugins/search)상 유효했으나, OS·버전·본인 재설정으로 계속 어긋나므로 **개별 키를 아예 안 가르치기로**(팔레트 키 1개만 유지). knowledge 편과 STOP PROTOCOL 동기화.

## [2026-06-29] — B2 통찰 1줄 보강

### Added (추가)

- Block 2: "일관된 frontmatter 표준 = AI가 구조적으로 추출하는 틀(Schema)" 콜아웃 1줄. 기능은 기존에 커버됨 — *왜*(구조적 추출)를 명시. 별도 schema 파일은 의도적으로 만들지 않음(규칙은 CLAUDE.md).

## [2026-06-14] — 9+ 품질 개선

### Added (추가)

- 모든 EXECUTE에 `✅ 이렇게 되면 성공` 성공 기준(P1)
- 각 블록 QUIZ에 적용형(시나리오) 문항 + 오답 이유 해설(P3)
- 진도 영속화·적응형 건너뛰기·오답 remediation 규칙과 `templates/progress-template.md`(P4)
- 버전 의존 정보용 변동 정보 박스(P2, Block 1·6)
- `LICENSE`(All rights reserved, 개인 학습 이용 허용), `.markdownlint.jsonc` 하우스 스타일
- README 제작자 푸터, `progress.md` 진도 저장 안내

### Changed (변경)

- SKILL.md description 트리거를 세션 의도 키워드로 한정(일반어 제거)
- Block 3~7에 전제(prerequisite) 콜아웃 추가
- Block 5 점검 실습(sample-broken-note)을 선택 → 권장 필수 1회로 강화

### Removed (삭제)

- 무출처 주장(통계·일화·외부 인용·사내 문서 참조) 제거
