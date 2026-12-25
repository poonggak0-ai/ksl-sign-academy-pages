# 수어 배우기 — GitHub Pages 배포본

한국수어 학습 웹앱 「수어 배우기」의 무료 정적 배포본입니다. (비용 $0 · 슬립 없음)

- 라이브: https://poonggak0-ai.github.io/ksl-sign-academy-pages/
- 원본 저장소(Render 자동 배포): `poonggak0-ai/ksl-sign-academy` → https://ksl-sign-academy.onrender.com
- 내용: 180개 단어 · **필수 20단어 1단계 AI 실사 강사 시범 영상(선학습)** + 2단계 국립국어원 공식 영상·사전 복습 · 나머지 160단어 1단계 국립국어원 한국수어사전 공식 영상 버튼 · 여성 음성 해설(0.5/1.0배속·3회 반복·수형 설명) · 2단계 사전 페이지 복습 체크 · 수형 퀴즈
- `ai-videos/`: 필수 20단어 AI 실사 강사 시범 영상 20편(1280×720 · H.264 yuv420p · +faststart · 무음 · 1편 0.53~0.81MB). 정확한 표준 수어는 2단계 국립국어원 공식 영상으로 복습합니다.
- 공식 영상 출처: 국립국어원 한국수어사전 (CC BY-NC-ND, 비영리 무료 학습용)
- `official-media.json`: 공공데이터포털 「문화체육관광부_일상생활 수어」(15105152) 공식 MP4 URL 매핑 파일

## 동기화 방법

수정은 원본 저장소 `poonggak0-ai/ksl-sign-academy`의 `main`에서 합니다.
(원본 `main`에 푸시하면 Render는 자동 배포됩니다.)

이 저장소로는 원본 저장소에서 아래 스크립트를 한 번 실행하면
`index.html`, `signs.js`, `audio-pack.js`, `official-media.json`, `audio/`, `icons/`, `ai-videos/` 가 복사·푸시되고
GitHub Pages가 1분 안에 자동 재빌드됩니다.

```bash
bash sync-pages.sh
```
