<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.79.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.79.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.79.0/Maple-Income-Setup-2.79.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.79.0)
[![코드 저장소](https://img.shields.io/badge/%EC%BD%94%EB%93%9C%20%EC%A0%80%EC%9E%A5%EC%86%8C-maple--income-0f172a?style=for-the-badge&logo=github)](https://github.com/th0079/maple-income)

<details>
<summary><strong>v2.79.0 주요 변경 사항 (15건)</strong></summary>

#### 새 기능

- **시즌 보스 메이린·카이** — 기존 시즌 보스를 메이린으로 바꾸고 전 시즌 보스 카이를 추가했습니다(각 노멀·하드, 1인 전용). 시즌 보스 결정 가격을 보스마다 따로 정할 수 있고, 보스 설정에서는 캐릭터당 시즌 보스를 1종만 고를 수 있습니다. 기존에 설정해 둔 시즌 보스 가격과 기록은 메이린으로 그대로 이어집니다
- **이색·히든 업적 46종 추가** — 시간대, 보스 에피소드, 득템·운, 강화·소비, 사냥, 모험가 스타일 등 재미있는 업적이 추가되었습니다(히든 업적 10종 포함, 총 389개)
- **프로필 배경 16종 추가** — 레트로 픽셀, 심해 산호, 프리즘 홀로그램, 벚꽃 흩날림, 네온 시티, 은하 성운 등 업적·계정 레벨 보상으로 열 수 있는 새 프로필 배경이 추가되었습니다
- **큐브 가격 등록** — 강화 기록과 가계부 빠른 등록 창에서 큐브 가격을 등록할 수 있습니다. 등록한 가격은 큐브 기록의 비용, 가계부 빠른 등록, 기댓값 계산에 함께 반영됩니다
- **프라임 큐브 기댓값 계산** — 잠재능력 기댓값 계산기에서 프라임 큐브·프라임 에디셔널 큐브를 고를 수 있습니다. 결과에는 기댓값을 큐브 비용과 감정 비용으로 나눠 보여 줍니다
- **줄별 옵션 목표** — 잠재능력·큐브·소울 기댓값 계산기에서 옵션 목표를 `합계` 외에 `줄별 선택`으로 1·2·3번째 줄 옵션을 직접 골라 계산할 수 있습니다
- **소울 증폭 성공률로 실패 횟수 계산** — 소울 기댓값 계산기에 현재 성공률 칸이 추가되어, 게임에 보이는 성공 확률을 넣으면 실패 횟수를 바로 맞춰 줍니다
- **목표 자산 현재 금액 보정** — 대시보드 목표 자산 카드의 `현재` 금액을 눌러 실제 보유 메소를 입력할 수 있습니다. 차이는 가계부에 `자산 보정` 수입·지출로 자동 기록됩니다

#### 개선

- **마을·펫 디자인 개편** — 메이플월드 13개 마을 배경을 실제 맵 분위기에 맞게 새로 그렸고, 28종 펫의 디자인을 바꾸고 펫마다 고유한 움직임을 넣었습니다
- **업적 화면 개편** — 달성률 표시, 업적 검색, 달성·히든 필터와 정렬, 분야별 진행 막대, 바로 칭호 장착이 추가되었습니다. 프로필 칭호 글씨는 업적 희귀도(일반·희귀·영웅·전설·히든) 색으로 표시됩니다
- **보스 설정 화면 개편** — 보스 검색(초성 지원)·선택한 보스만 보기·정렬, 파티 인원 바로 조절, 오른쪽 선택 요약(주간 결정 한도·예상 수익·한 달 예상)이 추가되었습니다. 프리셋 화면에서는 검색, 바로 이름 바꾸기, 삭제 후 되돌리기를 할 수 있습니다
- **캐릭터 카드 수익 현황 세분화** — 대시보드 캐릭터 카드 오른쪽 수익 칸에 주간·일간·월간 보스별 진행 막대와 처치 수, 수익을 한 줄씩 보여 줍니다. 판매 한도를 넘어 수익에서 빠진 몫은 막대에 주황색으로 따로 표시되고, 위쪽에 `한도 제외` 금액을 함께 알려 줍니다
- **판매 한도 초과 보스 표시 정리** — 판매 한도를 넘어 수익에 들어가지 않는 보스 아이콘에 오른쪽 아래 작은 주황 금지 아이콘을 붙여 한눈에 알아볼 수 있게 했습니다

#### 버그 수정

- **주황버섯 펫 반점 위치 수정** — 주황버섯 펫의 갓 무늬가 갓 바깥으로 삐져나오던 문제를 수정했습니다
- **대시보드 배경 빈틈 수정** — 창 크기를 빠르게 늘리거나 줄일 때 대시보드 마을 배경에 빈틈이 보이던 문제를 수정했습니다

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
