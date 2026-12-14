<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.81.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.81.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.81.0/Maple-Income-Setup-2.81.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.81.0)
[![코드 저장소](https://img.shields.io/badge/%EC%BD%94%EB%93%9C%20%EC%A0%80%EC%9E%A5%EC%86%8C-maple--income-0f172a?style=for-the-badge&logo=github)](https://github.com/th0079/maple-income)

<details>
<summary><strong>v2.81.0 주요 변경 사항 (19건)</strong></summary>

#### 새 기능

- **분배 받은 드롭 등록** — 드롭 기록에서 `분배 받음`을 켜면 파티원이 판 아이템의 분배금을 받은 쪽에서도 수익으로 등록할 수 있습니다
- **정산 내역 탭** — 드롭 기록에서 파티 분배 정산을 한곳에 모아 보고 체크할 수 있습니다. 아직 정산하지 않은 분배는 기간과 상관없이 모두 보입니다
- **보관 중인 파티 드롭 정산** — 파티를 골라 보관함에 넣은 아이템도 파티원별 정산을 체크할 수 있고, 나중에 판매하거나 사용해도 체크한 내용이 이어집니다
- **보스 처치 자동 확인** — 자동 갱신을 켜 두면 앱을 보고 있지 않아도 잡은 보스가 자동으로 체크됩니다. 확인 간격은 설정 > 알림에서 5·10·15·30분 또는 끔으로 고를 수 있습니다
- **자정 직전 동기화** — 매일 자정 직전에 자동 모드 캐릭터를 한 번 더 확인해, 자정 전에 잡은 보스가 다음 날 처치로 남는 일을 줄였습니다
- **잠재능력 기댓값 `또는` 조건** — 잠재능력·큐브·소울 기댓값 계산에서 여러 목표를 `또는`으로 이어 하나라도 나올 확률과 기댓값을 계산할 수 있습니다. 조건 묶음마다 `합산`을 켜거나 끌 수 있습니다
- **캐릭터 카드 진행 막대 색** — 설정 > 테마에서 대시보드 캐릭터 카드의 주간·일간·월간·완료 막대 색을 직접 고를 수 있습니다

#### 개선

- **수익 이미지 새 디자인** — 이번 주 실현 수익과 주간·월간 결산 이미지를 새로 꾸몄습니다. 캐릭터 얼굴과 드롭 아이템 그림이 함께 나오고, 크기가 두 배로 커져 더 선명합니다. `캐릭터명 가리기`를 켜면 얼굴도 가려집니다
- **드롭 기록 캐릭터별 보기** — 획득 내역과 정산 내역도 수익 내역처럼 캐릭터별로 묶어 볼 수 있습니다. 획득 내역에는 `사용 내역`을 합치고 전체·보관·사용·판매로 나눠 보는 단추를 넣었습니다
- **1:1 교환액 표시** — 파티 분배에서 교환창에 보여야 하는 수수료 전 금액을 함께 보여 줍니다
- **드롭 기록 화면 정리** — `분배 제외`를 `분배 제외(독식)`으로 바꾸고, 메모와 단추 위치를 정리했습니다. 보관함으로 되돌릴 때는 확인 창이 먼저 뜹니다
- **강화 기록 필터** — 캐릭터·아이템·큐브를 이미지가 보이는 목록에서 고르고, 항목이 많으면 초성으로 검색할 수 있습니다. 캐릭터 목록에는 월드도 나옵니다
- **사냥 기록 추가 화면 정리** — 날짜·캐릭터·메모와 사냥 시간·획득량을 보기 쉽게 다시 배치했습니다
- **캐릭터 얼굴 확대** — 캐릭터 선택창, 드롭 기록, 보스 파티, 활동 달력 등에서 캐릭터 얼굴이 크게 보입니다
- **되돌리기 개선** — 그 사이 다른 기록을 바꿨어도 방금 한 동작만 골라 되돌릴 수 있습니다

#### 버그 수정

- **강화 기록 가계부 등록** — 등록한 가계부 항목의 날짜를 고치면 같은 강화 기록이 다시 나오던 문제와, 내용이 같은 새 기록이 `등록됨`으로 막히던 문제를 고쳤습니다
- **분배 제외 해제** — 드롭 기록을 수정할 때 분배 제외를 꺼도 저장되지 않던 문제를 고쳤습니다
- **판매 취소** — 판매 기록의 파티나 분배 제외를 바꾼 뒤 판매를 취소하면 획득 기록과 보관함이 맞지 않던 문제를 고쳤습니다
- **스탯 개요 소수점** — 캐릭터 스펙의 스탯 개요에서 소수점 아래 값이 빠져 보이던 문제를 고쳤습니다(예: 재사용 대기시간 미적용 7.5%가 7%로 표시)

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
