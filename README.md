# 2027 정미년 아기 양 연하장 🐑

2027 정미년(붉은 양의 해) 아기 양 캐릭터로 만든 새해 연하장 웹페이지입니다.
서버 없이 `index.html` 하나와 `assets/` 이미지로 동작하며, GitHub Pages에 그대로 올릴 수 있습니다.

- 공개 주소: `https://sky39120-cloud.github.io/sheep-newyear-2027/`

## 쓰는 법

1. 첫 화면에서 **보내는 사람 이름**(필수)과 **받는 분 이름**(선택 · 카드 맨 위 이름을 눌러도 바꿀 수 있고, **♡ 사랑하는** 토글로 ‘사랑하는 ○○님께’로 바꿀 수 있어요), 아기 양 포즈(한복 에디션 8종 + 기본 설날 4종 = 12종), 덕담을 정합니다.
2. **🔗 내 이름으로 링크 공유하기** 또는 **📋 링크 복사하기**로 링크를 카카오톡 등에 보냅니다.
3. **🖼️ 카드로 이미지 저장 (PNG)** 로 1080×1350 연하장 이미지를 저장할 수 있습니다.
4. 연하장을 받은 사람은 **💌 내 이름으로 다른 분께 전달하기**로 자기 이름을 넣어 다시 이어 보낼 수 있습니다. 카드 위·아래와 저장한 이미지에는 순번 없이 따뜻한 감동 문구(`마음을 담아 전하는 새해 인사`, `당신의 한 해를 진심으로 응원합니다`)가 표시됩니다.

## URL 파라미터

| 이름 | 설명 | 범위 / 기본값 |
| --- | --- | --- |
| `from` | 보내는 사람 이름 | 최대 20자 · 없으면 미리보기 모드 |
| `to` | 받는 사람 이름 — `to=영희`처럼 이름만 쓰거나 `to=사랑하는%20영희`처럼 ‘사랑하는’을 함께 넣을 수 있음 | 최대 20자 (선택 · 비우면 ‘받는 분께’) |
| `pose` | 아기 양 포즈 | 아래 12종 중 하나 (기본 `sebae`) |
| `msg` | 새해 덕담 | 최대 140자 |
| `step` | 사용하지 않음 — 순번 없이 따뜻한 감동 문구로 표시(기존 `step` 파라미터는 무시) | — |

### 포즈 12종 (`pose` 값)

| 그룹 | `pose` 값 | 라벨 |
| --- | --- | --- |
| 한복 에디션 (8종) | `girl-saekdong` | 여아 색동 |
| | `girl-dangui` | 여아 당의 |
| | `girl-jokduri` | 여아 족두리 |
| | `boy-bokgeon` | 남아 복건 |
| | `boy-gat` | 남아 도령 |
| | `boy-kkachi` | 까치두루마기 |
| | `king` | 곤룡포 왕 |
| | `couple` | 커플 세배 (가로형) |
| 기본 설날 (4종) | `sebae` | 세배 |
| | `bokjumeoni` | 복주머니 |
| | `tteokguk` | 떡국 |
| | `gold-coin` | 금화 |

예: `?from=육하윤&pose=couple` (받는 분 이름은 열린 화면에서 바로 입력) · `?from=육하윤&to=영희&pose=couple` · `?from=육하윤&to=사랑하는%20영희&pose=couple`

## 파일

- `index.html` — 연하장 화면·전달 폼·PNG 저장 기능 전체 (외부 라이브러리 없음)
- `assets/sebae.png`, `bokjumeoni.png`, `tteokguk.png`, `gold-coin.png` — 기본 설날 아기 양 4종
- `assets/hanbok-girl-saekdong.png`, `hanbok-girl-dangui.png`, `hanbok-girl-jokduri.png`, `hanbok-boy-bokgeon.png`, `hanbok-boy-gat.png`, `hanbok-boy-kkachi.png`, `hanbok-king.png`, `hanbok-couple.png` — 한복 에디션 8종 (`hanbok-couple.png`은 가로형 640×416)
  - 전부 긴 변 640px, 256색 팔레트 + 투명도 최적화 PNG
- `assets/og-newyear-2027.jpg` — 카카오톡·SNS 링크 미리보기 이미지 (1200×630)
- `.nojekyll` — GitHub Pages Jekyll 처리 생략
