<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.78.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.78.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.78.0/Maple-Income-Setup-2.78.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.78.0)

<details>
<summary><strong>v2.78.0 주요 변경 사항 (7건)</strong></summary>

#### 신규 기능

- **통합 검색(`Ctrl+K`) 및 상단 제목 표시줄 개선** — 창 맨 위 제목 표시줄이 사이드바와 이어진 L자 틀로 바뀌어 테마 색에 맞게 자연스럽게 어우러집니다. 상단 검색창을 누르거나 `Ctrl+K`를 눌러 화면·설정 탭·등록된 캐릭터로 바로 이동할 수 있습니다
- **착용 장비 메모 세팅 비교** — 노트 > 착용 장비 메모에서 `[세팅 비교]`로 저장해 둔 두 세팅을 나란히 비교할 수 있습니다. 바뀐 장비 목록과 스타포스·메소 획득량·아이템 드롭률·잠재능력·익셉셔널 강화 차이를 한눈에 확인합니다

#### 개선

- **페이지 제목·탭 목록 카드 통일** — 모든 화면의 상단 제목을 카드 형태로 통일하고, 설정·보스·노트·캐릭터 스펙·새소식 등의 페이지 탭 목록과 필터 툴바도 흰 카드로 정리해 바탕에 묻히지 않고 선명하게 보이도록 다듬었습니다
- **설정 페이지 화면 크기 대응** — 설정 화면도 다른 화면처럼 창 폭에 맞춰 펼쳐지며, 넓은 창에서는 목표·시세 카드, 테마 선택, 업적 카테고리가 여러 열로 깔끔하게 배치됩니다
- **밝은 테마 바탕 구분 및 대시보드 요약 카드 그림자** — 세이지·코랄 민트·린넨·커스텀 밝은 테마에서 앱 바탕과 카드 안 옅은 바탕을 구분했고, 화이트 테마는 밝은 화이트 계열 바탕을 유지하면서 대시보드 상단 요약 카드 4종에 은은한 그림자를 더했습니다
- **활동 달력 캐릭터 선택창 통일** — 활동 달력의 캐릭터 선택창을 다른 화면과 같은 규격으로 맞췄습니다

#### 버그 수정

- **썬데이 메이플 공지 보기 시 배너 닫기** — 상단 썬데이 메이플 배너에서 공지 보기를 눌렀을 때 배너가 함께 닫히도록 수정했습니다

</details>
<!-- LATEST_RELEASE_END -->

---

## 화면 미리보기

<div align="center">
  <img src="./docs/screenshots/p01-dashboard-main.png" alt="Maple Income 대시보드" width="86%" />
</div>

---

## 바로가기

| 메뉴 | 설명 |
| :--- | :--- |
| **[기능별 세부 설명](https://th0079.github.io/maplestory-income-releases/#guide/p01)** | 15개 화면별 기능 안내 및 스크린샷 |
| **[최신 업데이트](https://th0079.github.io/maplestory-income-releases/#changelog)** | 최근 릴리스 변경 내역 |
| **[시작 · API 안내](https://th0079.github.io/maplestory-income-releases/#info)** | 설치·API 키 등록 3단계 및 보안 안내 |
| **[전체 릴리스](https://github.com/th0079/maplestory-income-releases/releases)** | 설치 파일(.exe) 및 버전별 배포 이력 |

---

## 보안 및 출처 안내

- **API 키 OS 암호화 보관**: NEXON Open API 키는 Electron `safeStorage`를 통해 사용자 PC 내부에만 암호화 보관됩니다.
- **로컬 SQLite 저장**: 모든 데이터는 PC 로컬 SQLite DB에 저장되며 JSON 백업·복원을 지원합니다.
- **Data based on NEXON Open API**: 본 프로그램은 NEXON Open API를 활용하여 제작된 개인 개발 애플리케이션입니다.

---

## 문의

- 이메일: [mapleincome@gmail.com](mailto:mapleincome@gmail.com)
