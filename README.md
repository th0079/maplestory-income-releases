<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.83.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.83.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.83.0/Maple-Income-Setup-2.83.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.83.0)
[![코드 저장소](https://img.shields.io/badge/%EC%BD%94%EB%93%9C%20%EC%A0%80%EC%9E%A5%EC%86%8C-maple--income-0f172a?style=for-the-badge&logo=github)](https://github.com/th0079/maple-income)

<details>
<summary><strong>v2.83.0 주요 변경 사항 (11건)</strong></summary>

#### 새 기능

- **스펙업 만렙까지 남은 비용·목표 등록** — 캐릭터 스펙의 헥사·심볼 탭에서 심볼과 헥사 코어 만렙까지 남은 비용과 솔 에르다 조각 개수를 보여 주고, `목표로 등록`으로 스펙업·대시보드 목표에 바로 등록할 수 있습니다
- **어센틱 스펙트럼 기댓값 계산** — 캐릭터 스펙의 심볼 탭에서 프라임 어센틱심볼의 어센틱 스펙트럼 스탯별 목표 레벨까지 필요한 기대 횟수·강화 비용·어센틱코어 개수(50%·90% 확률 포함)를 계산하고 목표로 등록할 수 있습니다
- **유니온 아티팩트 프리셋 보기** — 캐릭터 스펙의 유니온 탭에서 아티팩트 프리셋 1~3을 탭으로 전환해 볼 수 있습니다
- **제로 알파·베타 함께 표시** — 제로 캐릭터는 얼굴·전신·챔피언 석상·저장 이미지에 알파와 베타가 함께 나오고, 장비 확인의 캐시·뷰티 탭에서 알파와 베타의 캐시 장비를 각각 볼 수 있습니다
- **지난 월드 보기** — 지금은 캐릭터가 없고 기록에만 남은 월드를 월드 보기 메뉴의 `지난 월드`에서 골라 볼 수 있습니다

#### 개선

- **월드 리프한 주 보스 수익 분리** — 주중에 월드 리프한 캐릭터의 보스 처치는 지금 월드가 아니라 잡은 월드로 나눠 계산·결산합니다. 결정 90개 한도는 처치 시점의 월드 묶음에, 캐릭터당 주간 12개 한도는 두 월드를 합쳐 적용합니다
- **시즌 보스 수익 계산** — 시즌이 끝난 보스는 결정석 추천과 예상 수익 계산에서 빠지고 `지난 시즌`으로 구분됩니다. 명의당 주 1회만 받는 시즌 보스 보상이 여러 캐릭터나 월드 보기에서 중복으로 더해지지 않습니다
- **장비 확인 코디 프리셋** — 캐시·뷰티 탭의 `착용 중`에서 적용 중인 코디 프리셋까지 반영된 실제 모습을 보여 주고, 덮이기 전 목록은 `기본 코디` 탭으로 따로 볼 수 있습니다
- **캐릭터 이름·월드·직업 표기 통일** — 화면마다 다르던 캐릭터 표기를 두 줄(`이름` / `월드 · 직업 · Lv.`)과 한 줄(`월드 │ 이름`) 규칙으로 통일하고, 보스 수·결정 개수에 단위를 붙였습니다. 클리어 타임 추이와 수익 기여의 월드는 가장 최근 기록 기준으로 표시합니다
- **수익 결산 캐릭터 그림** — 주간·월간 결산 화면의 캐릭터 그림을 얼굴 사진으로 바꿨습니다

#### 버그 수정

- **월드 보기 결산 금액** — 월드 보기에서 연 결산 보기의 금액이 실제보다 크게 나오던 문제를 고쳤습니다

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
