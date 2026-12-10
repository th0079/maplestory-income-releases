<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.80.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.80.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.80.0/Maple-Income-Setup-2.80.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.80.0)
[![코드 저장소](https://img.shields.io/badge/%EC%BD%94%EB%93%9C%20%EC%A0%80%EC%9E%A5%EC%86%8C-maple--income-0f172a?style=for-the-badge&logo=github)](https://github.com/th0079/maple-income)

<details>
<summary><strong>v2.80.0 주요 변경 사항 (9건)</strong></summary>

#### 새 기능

- **보스 보상 말풍선** — 대시보드 보스 카드에 마우스를 잠깐 올리면 그 난이도의 주요 드롭, 고유 재료, 메멘토 큐브, 에리온의 조각, 솔 에르다의 기운을 말풍선으로 보여 줍니다
- **드롭 아이템 난이도별 불러오기** — 드롭 아이템 설정에서 보스를 고르면 난이도별로 드롭 아이템을 나눠 보고, 고른 난이도의 아이템만 한 번에 불러올 수 있습니다

#### 개선

- **보스 설정 화면 정리** — 헤더에 캐릭터 이름·레벨·직업을 한 줄로 보여 주고, 가격 수정·프리셋 단추를 헤더로 옮겼습니다. 다크 모드 화면을 조금 더 밝게 했습니다
- **보스 설정 수익 요약** — 위쪽에 선택 수와 주간(시즌 보스 포함)·월간·한달(4주) 예상 수익을 바로 보여 줍니다. 오른쪽 패널은 선택한 보스 목록만 보여 줍니다
- **자동 모드 보스 설정** — 자동 모드에서는 헤더 아래에 안내 띠가 보이고, 선택한 보스만 보기가 기본으로 켜집니다
- **시즌 보스 가격 입력** — 시즌 보스 결정 가격도 위쪽 `가격 수정`을 켜고 보스 줄에서 바로 입력합니다. 이미 입력해 둔 가격은 그대로 유지됩니다
- **대시보드 보스 아이콘 안내** — 보스 아이콘에 마우스를 올렸을 때 판매 한도 초과 안내만 보이고, 펼친 보스 카드의 자동 모드 안내 문구는 뜨지 않습니다

#### 버그 수정

- **소울 잠재능력 기댓값 표** — 증폭 단계 이름에 `증폭`이 두 번 들어가던 문제를 고쳤습니다

#### 변경

- **클라우드 계정 기능 종료** — 클라우드 계정 로그인과 동기화 기능을 없앴습니다. 기록은 지금처럼 이 PC에 저장되고, 백업 파일로 옮길 수 있습니다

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
