# Finisher — 논문 완독 지원 도구 프로토타입

요약 대신, 내 말로 설명할 수 있을 때까지 함께 읽는 논문 완독 지원 도구 **Finisher**의 데스크톱(1440px) 클릭형 프로토타입이에요.
2026-2학기 교육공학 창의개발랩 프로젝트.

- 프로토타입: https://happyhillll.github.io/finisher/
- 화면 흐름도: https://happyhillll.github.io/finisher/?page=flow
- 주요 컴포넌트 상태: https://happyhillll.github.io/finisher/?page=states
- UI 문구 목록: https://happyhillll.github.io/finisher/?page=copy
- 적용한 UI/UX 법칙과 설계 근거: https://happyhillll.github.io/finisher/?page=laws
- 가상 페르소나 사용성 점검: https://happyhillll.github.io/finisher/?page=personas

프로토타입 안에서는 오른쪽 위 물음표(도움말)와 사람 모양(마이페이지) 버튼으로 두 화면을 열 수 있어요.

샘플 논문: 이현웅·정수정·김예성·조영환 (2025). 생성형 AI 활용 대학교육에 대한 교수자의 인식: 활동체제 모형을 중심으로. 교육정보미디어연구, 31(6), 2541-2564.

## 구조
- `index.html` — 진입점. `?page=`로 화면을 고를 수 있어요.
- `*.dc.html` — 화면 정의 파일
- `runtime.js` — `.dc.html`을 React로 그려 주는 작은 런타임(React 번들 포함, `THIRD_PARTY_NOTICES.md` 참고)
- `fig1~3.png` — 논문 그림
