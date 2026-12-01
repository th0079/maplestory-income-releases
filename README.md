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

- **잠재능력·소울 잠재능력·큐브 아이템별 보기** — 강화 기록의 잠재능력·큐브·소울 잠재능력 탭에도 `아이템별` 보기가 생겼습니다. 캐릭터·아이템마다 쓴 메소, 재설정·사용 횟수, 첫 등급 → 마지막 등급, 마지막 옵션, 등급 상승·천장 횟수, 큐브별 사용 횟수(큐브 그림)를 카드로 모아 봅니다
- **입력 초기화·필터 초기화** — 가계부 새 항목 추가, 드롭 기록 등록, 아이템 직접 등록, 새 사냥 기록 추가, 노트(보스 클리어 타임·스펙업 목표·링크·보스 파티) 입력란에 `[입력 초기화]`가 생겼습니다. 강화 기록과 노트 목록은 걸러 보고 있을 때 `[필터 초기화]`로 한 번에 전체로 돌아갑니다

#### 개선

- **아이템별 카드에서 목록으로** — 스타포스를 포함한 강화 기록 아이템별 카드를 누르면 그 캐릭터·아이템의 기록 목록으로 바로 넘어갑니다. 카드에 캐릭터 이름도 함께 보입니다
- **강화 기록 탭 순서** — `스타포스 · 잠재능력 · 큐브 · 소울 잠재능력` 순서로 바뀌었습니다
- **드롭 기록 등록 아이템 선택** — 드롭 아이템 칸이 첫 아이템으로 미리 채워지지 않고 비어 있습니다. 아이템을 고른 뒤에 등록할 수 있습니다

#### 버그 수정

- **드롭 아이템 저장 실패 시 화면 불일치** — 드롭 아이템·드롭 기록·보관함을 저장하지 못했을 때 화면에는 바뀐 내용이 남아 있던 문제를 고쳤습니다. 이제 저장 전 상태로 돌아가고 오류 알림이 뜹니다. 아이템 직접 등록이 실패하면 입력한 이름·시세가 입력란에 다시 채워집니다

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
