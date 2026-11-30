<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.76.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.76.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.76.0/Maple-Income-Setup-2.76.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.76.0)

<details>
<summary><strong>v2.76.0 주요 변경 사항 (4건)</strong></summary>

#### 개선

- **오류 안내 문구 정리** — 정보를 불러오지 못했을 때 화면에 영어 원문이나 개발용 글자 대신 `장비 정보를 불러오지 못했습니다.`처럼 무엇을 못 했는지만 짧게 보여 줍니다. 넥슨 API 점검·API 키 오류처럼 앱 전체에 영향을 주는 이유는 안내 팝업으로 알려 줍니다
- **일부만 불러오지 못했을 때** — 캐릭터 스펙에서 일부 정보만 받지 못하면 빠진 항목 이름을 주황색 안내로 알려 줍니다 (예: `일부 정보를 불러오지 못했습니다: 기타 능력치`)
- **캐릭터 검색 실패 표시** — 캐릭터 스펙·장비 확인에서 없는 캐릭터 이름을 검색하면 화면 위 오류 대신 검색 목록 안에 `캐릭터를 찾을 수 없습니다.`가 보입니다

#### 버그 수정

- **웹 가이드 캐릭터 스펙 화면** — 웹 가이드의 캐릭터 스펙 스크린샷에 오류 안내가 찍혀 있던 문제를 고쳤습니다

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
