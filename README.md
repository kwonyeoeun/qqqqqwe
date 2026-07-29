# 고려와 조선의 나한상 — 웹 전시

> 재질·조형·의미의 비교  
> 헤리티지 큐레이터 2기 A팀 · 기획: 권여은 · 2026

---

## 📁 폴더 구조

```
nahan-exhibition/
├── index.html                    ← 메인(목록) 페이지
├── README.md
├── assets/
│   ├── css/
│   │   ├── style.css             ← 공통 스타일
│   │   ├── index.css             ← 메인 페이지 전용 스타일
│   │   └── detail.css            ← 상세 페이지 전용 스타일
│   ├── js/
│   │   ├── data.js               ← 전시 콘텐츠 데이터 (이 파일만 수정하면 전체 내용 변경)
│   │   ├── index.js              ← 메인 페이지 스크립트
│   │   └── detail.js             ← 상세 페이지 공통 스크립트 (3D 뷰어 포함)
│   ├── images/                   ← 이미지 파일 (추후 추가)
│   └── models/                   ← 3D 모델 바이너리 파일 (추후 추가)
└── pages/
    ├── detail-goryeo.html        ← 고려 청자 나한상 상세 페이지
    └── detail-heungguksa.html    ← 조선 흥국사 나한상 상세 페이지
```

---

## 🖥️ 로컬에서 보기

브라우저에서 `index.html`을 직접 열면 됩니다.  
(별도 서버 없이 `file://` 프로토콜로 동작합니다.)

---

## 🌐 GitHub Pages 배포

1. 이 폴더를 GitHub 저장소에 push합니다.
2. 저장소 **Settings → Pages** 에서 Branch를 `main`, 폴더를 `/ (root)` 로 설정합니다.
3. 배포 후 `https://{username}.github.io/{repo-name}/` 으로 접속합니다.

> **주의:** `pages/` 하위 상세 페이지는 상대 경로(`../`)로 연결되어 있으므로  
> 저장소 루트에 이 폴더 전체를 올려야 합니다.

---

## ✏️ 콘텐츠 수정 방법

`assets/js/data.js` 파일의 `EXHIBITION` 객체와 `ARTIFACTS` 배열만 수정하면  
사이트 전체 텍스트·링크·색상이 자동으로 업데이트됩니다.

### 3D 모델 연결

실제 3D 스캔 데이터가 준비되면 `ARTIFACTS` 배열의 `model` 필드에 경로를 입력하고,  
`detail.js`의 `initViewer()` 함수에서 바이너리 로드 로직을 활성화하세요.

---

## 📜 출처

- 국립중앙박물관 소장품 (museum.go.kr)
- 국가유산디지털서비스 (heritage.go.kr)

교육 목적으로 제작된 비상업적 콘텐츠입니다.
