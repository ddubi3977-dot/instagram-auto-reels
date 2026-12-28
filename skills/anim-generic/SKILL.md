---
name: anim-generic
description: 짧은 릴스용 코드 애니메이션 4종(선 그래프 숫자 카운트, 3D 지도 경로, 3D 분해도, 흑백 미니멀 라인아트)을 만든다. 사용자가 /anim-generic 또는 "그래프 애니메이션", "지도 경로 애니메이션", "분해도 애니메이션", "미니멀 라인 애니메이션"을 직접 요청할 때만 쓴다. 웃음 컴퍼니 토끼·거북이 정기 제작(Flow 클립 + Remotion 편집)에는 쓰지 않는다.
---

# anim-generic (claude-animation-skills 중 일반 스타일 4개만)

출처: github.com/artemnovitckii/claude-animation-skills (MIT, 2026-12-28 커밋 e225238 검토). 원본의 16개 중 특정 브랜드·게임·회사·크리에이터를 흉내 내는 12개(ps2, sims, roblox, minecraft, anthropic, vox, kurzgesagt, dan-koe, zach-d-films, zach-3d-films, low-poly, stick-figure)는 넣지 않았다.

## 지켜야 할 것 (대표님 지시)
- 사용자가 따로 말할 때만 영상을 만든다. 테스트 영상을 먼저 만들지 않는다.
- PS2·심즈·로블록스·마인크래프트 같은 유명 게임, 유명 스튜디오·채널·브랜드 그림체를 흉내 내지 않는다. 요청이 와도 일반 스타일로 바꿔 제안한다.
- 유료 결제, 계정 연결, API 키 입력은 하지 않는다(ElevenLabs 등). 필요해 보이면 멈추고 알린다.
- 웃음 컴퍼니 기존 제작 방식(설정집·제작 기준·Buffer 초안 흐름)은 바꾸지 않는다.

## 쓰는 법
1. 요청에 맞는 안내서를 읽는다: `graph/GUIDE.md`, `map-route/GUIDE.md`, `breakdown/GUIDE.md`, `minimalistic-graphics/GUIDE.md` (이 스킬 폴더 기준).
2. 안내서의 "First use"에서 KIT 경로는 `KIT="<이 스킬 폴더>/kit"`로 쓴다(안내서의 `../../kit` 계산은 이 묶음에서는 틀림). 처음 한 번 `bash "$KIT/setup.sh"`가 필요하다. `--voice`는 붙이지 않는다. 이 설정은 npm(three, playwright), Playwright Chromium, cdnjs의 GSAP, npx hyperframes를 내려받는다. 시작 전에 사용자에게 다운로드가 있다고 한 줄 알린다.
3. 각 build.py는 `<이 스킬 폴더>/kit`을 자동으로 찾는다. 결과 mp4는 소리가 없다.
4. 한글 글자는 번들 글꼴에 없어서 시스템 글꼴(Noto Sans CJK 등)로 보인다.
