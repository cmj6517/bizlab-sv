# BIZLAB — Silicon Valley Edition

비즈랩(BIZLAB) 중소기업 경영컨설팅·무료 기업진단 소개 페이지의 실리콘밸리 스타일 버전입니다.
기존 `bizmap` 사이트와 별개로 운영되는 정적 사이트로, 빌드 없이 HTML·CSS·JS만으로 동작합니다.

## 구성

- `index.html` — 메인 랜딩 (히어로, 지표, 고민, 10개 서비스, 30초 자가진단, 전문위원 7인, 진행 방식, 원칙, 진행 예시, FAQ, 신청 폼, 채용)
- `privacy.html` — 개인정보처리방침
- `assets/styles.css` — 디자인 시스템 전체 (딥 다크 + 인디고/시안 + 골드 포인트)
- `assets/app.js` — 스크롤 진행 바, 카운트업, 등장 모션, 자가진단, FAQ 아코디언, 폼 검증
- `assets/icon.svg` — 파비콘

## 로컬 확인

```bash
python3 -m http.server 8080
# http://localhost:8080
```

## 배포

Vercel에 정적 사이트로 배포합니다. `vercel.json`은 프레임워크 없이 현재 디렉터리를 그대로 서빙하도록 지정되어 있습니다.

```bash
vercel --prod
# 또는 Vercel 대시보드에서 GitHub 저장소를 import
```

## 문의 폼

별도 백엔드 없이 `mailto:bizlab0525@gmail.com`으로 연결됩니다. 폼을 제출하면 입력값으로 메일 본문을 만든 뒤 이메일 앱 전송 링크를 보여 줍니다.
