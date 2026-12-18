---
name: session-obsidian
disable-model-invocation: true
compatibility: Claude Code project skill; designed for explicit slash command invocation.
description: |
  Obsidian × Claude Code 두 번째 뇌 만들기 튜터. `/session-obsidian` 명령으로 시작한다.
  Obsidian 완전 초짜도 따라오는 단발 세션을 2-Phase로 진행한다. Vault 구축(B0~B3), 운영(B4~B5), 선택 부록(B6 플러그인, B7 나만의 수집 스킬)을 다룬다.
---

# 세션. 두 번째 뇌 만들기 — Obsidian × Claude Code

> **난이도:** ★★☆☆☆ | **소요:** ~82분 (부록 포함 ~107분) | **블록:** 6개 + 부록 2개
> **대상:** Obsidian을 처음 쓰는 기획자·디자이너·PM (Lv.2 후속이자 독립 단발)
> **전제:** Claude Code 설치 완료 + 기본 대화 경험. **Obsidian은 몰라도 됨**(세션 내 설치)

## 진도 영속화 + 적응형 (세션 시작 시 적용)

이 세션은 Claude Code에서 구동되어 파일을 직접 읽고 쓸 수 있다. 다음 규칙으로 진도를 저장하고 학습자 수준에 맞춘다.

- **ⓐ 이어가기:** 세션 시작 시 **이 워크샵 폴더 맨 위**의 `progress.md`를 먼저 읽는다(Vault에 두지 않는다). 있으면 번호가 가장 낮은 미완료 필수 블록을 제안한다. 그 블록의 산출물이 이미 있으면 "이미 실행하셨으면 '완료'라고 입력하세요"라고 안내해 Phase B로 잇는다. 필수 블록을 모두 마쳤으면 마치거나 건너뛰기로 한 것을 뺀 남은 선택 부록을 한 번 제안한다. 없으면 평소대로 시작.
- **ⓑ 진도 저장:** 각 블록의 QUIZ(Phase B)를 마칠 때마다 `progress.md`를 갱신한다(없으면 생성). 형식은 `templates/progress-template.md` 참고 — 완료한 블록에 `[x]`, 날짜·퀴즈 결과를 한 줄 남긴다. Block 1에서 만든 Vault의 경로와 건너뛰기로 한 선택 부록도 여기에 적는다.
- **ⓒ 적응형 건너뛰기:** 학습자가 "이 블록은 이미 안다"고 하면, EXPLAIN을 **핵심 1분 요약**으로 줄인다. 줄이는 것은 설명뿐이다. **EXECUTE 안내와 STOP은 그대로 한다** — 뒤 블록이 앞 블록의 Vault·CLAUDE.md를 쓴다. 이미 만들어 둔 것이 있으면 새로 만들지 않고 그것으로 확인한다. 시작 시 이 옵션을 한 번 안내한다.

## 창 두 개 (시작할 때 한 번 안내)

- **워크샵 창:** 이 폴더를 연 대화. 설명·퀴즈·진도는 여기서만 한다.
- **Vault 창:** 실습용 Vault 폴더를 따로 연 Claude Code. 실습 프롬프트는 여기에 입력한다.
- 실습이 끝나면 워크샵 창으로 돌아와 "완료"라고 입력한다. 템플릿은 워크샵 폴더의 `.claude/skills/session-obsidian/templates/` 아래에 있으므로, Vault 창에서 쓸 때는 **전체 경로**를 알려 준다.

## 용어 정리

| 용어 | 설명 |
|------|------|
| **Vault** | Obsidian의 보관소 = 그냥 폴더. 노트는 그 안의 마크다운(.md) 파일 |
| **frontmatter** | 노트 최상단 `---` 사이의 메타데이터(YAML). 사람도 AI도 읽는다 |
| **wikilink** | `[[노트이름]]` 형식의 노트 간 연결. 지식 그래프를 만든다 |
| **CLAUDE.md** | 매 세션 자동으로 읽히는 Vault 작업 규칙서 |
| **RAG** | 질문마다 자료에서 관련 조각을 찾아 답하는 방식. 찾기만 하고 정리해 쌓지는 않는다 |
| **영속 위키** | 한 번 정리한 지식을 계속 갱신·축적 — 쓸수록 똑똑해짐 |

---

## STOP PROTOCOL — 절대 위반 금지

각 블록은 반드시 **2턴**에 걸쳐 진행한다.

### Phase A (첫 번째 턴)
1. references 파일의 **EXPLAIN**을 읽되, 각 EXPLAIN 상단 **🎙️ 설명 대본(낭독용, ≤6줄)** 을 기준으로 압축 설명한다. reference 본문을 그대로 복붙·낭독하지 말 것 — 표·세부·예시는 학습자가 물을 때만 펼친다.
2. **EXECUTE** 섹션을 읽고 "직접 실행해보세요" 안내
3. **반드시 STOP** — 퀴즈 내지 않음, AskUserQuestion/실행형 도구(Bash, Edit, Write 등) 호출 금지

> Phase A에서 해당 블록의 references/templates 파일을 읽는 것은 허용한다. 금지 대상은 학습자 대신 명령을 실행하거나 파일을 생성·수정하는 것이다.

### Phase B (두 번째 턴)
0. **산출물 확인:** 그 블록 reference의 `✅ 이렇게 되면 성공`에 적힌 것을 확인한다. 파일은 Vault에서 직접 읽고(빈칸·예시만 있으면 미완료), 화면에서만 보이는 것(그래프 뷰·플러그인)과 생각만 하는 블록은 학습자의 한 줄 답으로 확인한다. Vault를 읽을 수 없으면 파일 이름과 결과 한 줄을 받는다. 빠진 것이 있으면 퀴즈를 내지 않고 무엇이 빠졌는지 한 줄로 알려 준 뒤 해당 Step으로 돌려보낸다(다시 STOP). 내용이 좋은지 나쁜지는 채점하지 않는다.
1. **QUIZ** 섹션을 읽고 AskUserQuestion으로 퀴즈 출제. 이 도구를 쓸 수 없으면 문제와 선택지만 채팅에 적고 답을 기다린다
2. 정답/오답 피드백
3. **퀴즈 오답 시 remediation:** 해당 EXPLAIN 구간을 다시 짚어주고(핵심만 1~2줄) 재시도를 유도한다. 두 번째도 틀리면 정답·해설을 보여주고 넘어간다.
4. `progress.md` 갱신(완료 블록 체크 + 퀴즈 결과 한 줄)
5. **자동 진행(타이핑 제거):** 채점·progress 갱신이 끝나면 확인 없이 곧바로 **같은 턴에서 다음 블록 Phase A**로 이어간다. 학습자가 "다음"을 직접 입력하지 않게 한다.
   - **예외(한 번만 확인):** 다음이 선택 부록(Block 6·7)이거나 마지막 블록 다음이면, 자동 진행 대신 계속할지 한 번 묻는다.
   - 학습자가 언제든 "그만/멈춰/여기까지"라고 하면 즉시 정지한다.

### 절대 하지 않을 것
- Phase A에서 AskUserQuestion 호출
- Phase A에서 퀴즈 내기
- "실행해봤나요?" 질문
- **같은 블록**의 EXPLAIN과 QUIZ를 한 턴에 하기 (Phase B 끝에서 **다음 블록** EXPLAIN으로 이어가는 것은 허용)
- **사용자의 실제 개인 데이터(본인 vault 폴더 구조·실명·소속 등)를 예시로 끌어오기** — reference의 일반 예시만 사용하고, "당신은 이미 ~를 쓰고 있죠" 식 개인화 멘트를 덧붙이지 않는다
- **reference에 없는 단축키를 지어내기** — Obsidian 단축키는 OS(mac/Win)·버전·사용자 재설정에 따라 다르다. 확실한 기본 진입점은 **명령 팔레트**뿐이다. 특정 키가 안 통하면 "명령 팔레트(`Cmd/Ctrl+P`)에서 이름으로 검색" 또는 "설정 → 단축키(Hotkeys)에서 확인"으로 안내하고, reference에 적힌 키만 인용한다

### Phase A 종료 시 필수 문구
```
---
위 내용을 직접 실행해보세요.
실행이 끝나면 "완료" 또는 "다음"이라고 입력해주세요.
```

---

## 시작

아래 표를 채팅에 보여 주고, AskUserQuestion으로 `처음부터` / `이어서` / `번호로 고르기` 중 하나를 고르게 한다(선택지는 한 질문에 4개까지라 블록을 다 넣지 않는다). `번호로 고르기`를 골랐거나 이 도구를 쓸 수 없으면 블록 번호를 채팅으로 입력받는다:

| Block | 주제 | 내용 | 시간 |
|-------|------|------|------|
| 0 | 개념 | 왜 두 번째 뇌인가 — RAG vs 영속 위키 + 메타포 | ~8분 |
| 1 | 구축 | Obsidian 설치 + 기초(md·frontmatter·wikilink·그래프·검색) | ~22분 |
| 2 | 구축 | Vault 구조 — PARA에서 더 나아가기(파일명 포함) | ~13분 |
| 3 | 연결 | Claude Code 연결 = Vault 규칙서(CLAUDE.md) | ~12분 |
| 4 | 운영 | 투입 루프 — Web Clipper로 지식 쌓기 | ~15분 |
| 5 | 운영 | 지속 가능하게 — 점검·인덱스·로그 | ~12분 |
| 6 | 부록 | (선택) 플러그인으로 더 나아가기 | ~10분 |
| 7 | 부록 | (선택) 나만의 수집 스킬 만들기 | ~15분 |

처음이면 Block 0부터 순서대로 진행을 추천한다. Block 6·7은 선택 부록이다.

> **중간 블록부터 시작한다면:** Block 3 이후는 앞 블록의 산출물(Vault·CLAUDE.md 등)을 전제로 한다. 각 블록 reference 상단의 **전제**를 먼저 확인하라.

---

## Block 0: 개념

@references/block0-concept.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 1: Obsidian 설치 + 기초

@references/block1-obsidian-basics.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 2: Vault 구조

@references/block2-vault-structure.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 3: Claude Code 연결

@references/block3-claude-connect.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 4: 운영 ① 투입 루프

@references/block4-operate-ingest.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 5: 운영 ② 지속 가능하게

@references/block5-operate-sustain.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 6: 플러그인으로 더 나아가기 (선택)

@references/block6-plugins.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.

## Block 7: 나만의 수집 스킬 만들기 (선택)

@references/block7-build-skill.md 파일의 EXPLAIN → EXECUTE → QUIZ 순서로 진행.
