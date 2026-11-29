# mcc_desk_direct

> **mcc_desk 직접 도입 채널** — 제조기술팀·연구소를 위한 제품·서비스 안내

산업용 데스크톱 모션 플랫폼 **mcc_desk**의 직접 도입 채널 공개 홍보 사이트입니다.

> 본 사이트의 콘텐츠는 데모 단계의 **가상 홍보 자료**입니다. 서비스·상품은 준비 중이며, 오픈 시 스펙 및 서비스 내용은 변경될 수 있습니다.

## 사이트

- 발행 URL: https://hjwise.github.io/mcc_desk_direct/
- 발행 방식: **GitHub Pages** (Source: `main` 브랜치 / `/docs` 폴더, 정적 HTML)
- 통합 허브: https://hjwise.github.io/mcc_desk_solution/

## 저장소 구조 (EMVision식 정적 사이트)

```
docs/
├── .nojekyll
├── index.html            # 직접 도입 제품·서비스 상세 랜딩
└── assets/
    ├── css/mcc2.css       # 공통 디자인 v2 (원본: 루트 저장소 design_system)
    ├── js/mcc.js
    └── img/
```

## 로컬 미리보기

```
cd docs
python -m http.server 8000
```

## 문의

에이치제이와이즈 (HJwise) — hongjinwise@gmail.com
