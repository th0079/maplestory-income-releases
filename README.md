<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.77.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.77.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.77.0/Maple-Income-Setup-2.77.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.77.0)

<details>
<summary><strong>v2.77.0 주요 변경 사항 (6건)</strong></summary>

#### 신규 기능

- **시세 스샷 여러 줄 한 번에 반영** — 드롭 아이템 시세 스샷에 여러 줄이 찍히면 반영할 줄을 체크하고 `[선택한 N건 시세 반영]`으로 한 번에 시세를 갱신합니다. 같은 아이템은 한 줄만 고를 수 있습니다
- **아이템 직접 등록 스샷 입력** — `아이템 직접 등록`의 `[스샷 입력]`에 경매장 스샷을 넣으면 목록에 없는 아이템도 이름과 개당 시세가 입력란에 채워집니다

#### 개선

- **빠른 등록 카드마다 시세 스샷** — 시세 빠른 등록 카드마다 `[시세 스샷]`이 생겨, 위로 올라가지 않고 카드 옆에서 바로 시세 스샷 창을 엽니다
- **칠흑·광휘 카드 분리** — 칠흑의 보스 세트와 광휘의 보스 세트 빠른 등록이 카드 두 개로 나뉘었습니다
- **스샷 창 단추 이름 정리** — 입력란만 채우는 단추는 `[입력란 채우기]`, 시세를 바로 기록하는 단추는 `[시세 반영]`으로 이름을 맞췄습니다. 여러 줄을 한 번에 처리하는 단추가 있으면 그 단추가 강조됩니다

#### 버그 수정

- **아이템 등록 시 빨간 안내 깜빡임** — 드롭 아이템을 직접 등록할 때 `이미 등록된 아이템입니다.`가 잠깐 떴다 사라지던 문제를 고쳤습니다. 저장하지 못하면 오른쪽 아래 알림으로 알려 줍니다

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
