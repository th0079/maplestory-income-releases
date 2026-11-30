<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.75.1`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.75.1-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.75.1/Maple-Income-Setup-2.75.1.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.75.1)

<details>
<summary><strong>v2.75.1 주요 변경 사항 (17건)</strong></summary>

#### 신규 기능

- **스크린샷 여러 줄 한 번에 등록** — 경매장 정산 스샷에서 여러 줄을 인식하면 줄마다 체크 상자가 생기고, 체크한 줄을 한 번에 등록할 수 있습니다
- **여러 개 판 아이템 수량만큼 등록** — 연마석·소울 에테르처럼 여러 개를 한 줄로 판 소비·기타 아이템은 개당 가격으로 판 개수만큼 기록됩니다. 스샷으로 채우면 단추가 `[수익 등록 · 5개]`처럼 바뀌고, `[보관함 등록]`도 같은 개수만큼 넣습니다
- **소울 잠재능력 기댓값 계산** — 강화 기록에 `소울 잠재능력` 탭이 따로 생겼습니다
- **드롭 분배 배율 조정** — 내 파티를 고르면 나와 파티원의 분배 배율이 보이고, 이번 드롭에서만 바꿔 등록할 수 있습니다. 0으로 두면 그 파티원은 분배에서 빠지고, 파티 설정은 그대로 남습니다
- **보스 클리어 타임 파티 연결** — 클리어 타임을 기록할 때 보스 파티를 고를 수 있고, 기록과 클리어 추이를 파티 인원별로 나눠 봅니다
- **보스 파티 내 캐릭터·길드 표시** — 파티원 중 내 캐릭터에 `내 캐릭터`가 붙고, 월드 옆에 길드가 깃발 아이콘과 함께 보입니다
- **내가 등록한 아이템 탭** — 드롭 아이템의 등록된 아이템 표가 `등록된 아이템`·`내가 등록한 아이템` 탭으로 나뉘고, 아이템 이름을 누르면 시세 기록 그래프가 펼쳐집니다

#### 개선

- **웹 경매장 스샷 인식** — 메이플스토리 홈페이지 경매장 화면 스샷도 아이템 이름·금액을 제대로 읽습니다. 가격 앞 아이콘이나 잠재 등급 표시가 이름에 섞여 들어가던 문제를 줄였습니다
- **강화된 아이템 시세 주의** — 드롭 아이템 시세 스샷에 주문서·스타포스 강화가 된 장비가 찍히면 `강화됨`으로 알려 줍니다
- **위쪽 도구 막대 정리** — 드롭 아이템(`[시세 스샷]`·`[파티 등록]`·`[분배금 계산]`), 사냥 기록(`[시세 스샷]`·`[사냥 위젯]`), 강화 기록(`[가계부 등록]`)의 위쪽 단추를 한 묶음으로 정리했습니다
- **새로고침 단추 이름 통일** — 화면마다 `조회`·`장비 조회` 등으로 달랐던 단추 이름을 `새로고침`으로 맞췄습니다
- **강화 기록 가계부 등록** — 가계부 등록 창에 아이템 이미지와 월드·캐릭터가 함께 보입니다
- **확률 비교 공식 확률표** — 강화 기록의 확률 비교에서 고른 기간에 기록이 없어도 공식 확률표를 보여 줍니다
- **스샷 유의사항** — 스샷 입력 창의 유의사항을 화면에 맞는 내용으로 나눴습니다
- **보스 클리어 타임 입력 줄 정리** — `클리어 기록 입력` 제목과 보스 파티 선택이 좁은 창에서도 줄바꿈 없이 한 줄로 유지됩니다
- **사용설명서** — 이번 기능들을 사용설명서에 반영했습니다

#### 버그 수정

- **자정 넘어 등록한 지난 날짜 기록 시각** — 스샷이나 날짜 선택으로 지난 날짜를 고르면 그날의 지금 시각으로 기록되어 순서가 뒤섞이던 문제를 고쳤습니다. 지난 날짜는 그날 23:59로 기록됩니다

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
