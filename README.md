<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/readme-banner-light.png" />
    <img src="./docs/assets/readme-banner-dark.png" alt="Maple Income — 메이플스토리 수익 정산 · 보스 · 캐릭터 통합 관리" width="100%" />
  </picture>
</div>

<!-- LATEST_RELEASE_START -->
## 최신 버전 · `v2.84.0`

[![Windows 설치 파일 다운로드](https://img.shields.io/badge/Windows%20%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-v2.84.0-0284c7?style=for-the-badge)](https://github.com/th0079/maplestory-income-releases/releases/download/v2.84.0/Maple-Income-Setup-2.84.0.exe)
[![웹 가이드](https://img.shields.io/badge/%EC%9B%B9%20%EA%B0%80%EC%9D%B4%EB%93%9C-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://th0079.github.io/maplestory-income-releases/)
[![릴리스 노트](https://img.shields.io/badge/%EB%A6%B4%EB%A6%AC%EC%8A%A4%20%EB%85%B8%ED%8A%B8-GitHub-334155?style=for-the-badge&logo=github)](https://github.com/th0079/maplestory-income-releases/releases/tag/v2.84.0)
[![코드 저장소](https://img.shields.io/badge/%EC%BD%94%EB%93%9C%20%EC%A0%80%EC%9E%A5%EC%86%8C-maple--income-0f172a?style=for-the-badge&logo=github)](https://github.com/th0079/maple-income)

<details>
<summary><strong>v2.84.0 주요 변경 사항 (7건)</strong></summary>

#### 새 기능

- **보스 녹화 위젯 및 앱 내 플레이어** — 보스 화면 상단의 `녹화 위젯`으로 메이플스토리 창이나 모니터를 MP4로 녹화하고, 보스 > `녹화` 탭에서 앱 내 플레이어로 바로 재생할 수 있습니다. 화질·프레임·고압축·게임 화면만 녹화·게임 창 소리 녹음을 설정할 수 있습니다
- **보스·클리어 타임·주요 장면 자동 인식** — 녹화 중 화면의 타이머·보스 체력바·아이콘·버프를 읽어 캐릭터·보스·클리어 타임(5분 퇴장 타이머 확정 시)과 주요 장면(오리진·극딜·페이즈 전환·클리어)을 타임라인에 자동으로 기록합니다. 전 보스의 세부 페이즈(`2-1페이즈` 등)·카링 흉수·림보/발드릭스/유피테르 방 전환을 지원하며, 장면 단축키(기본 `Ctrl+Shift+F10`)로 직접 표시할 수도 있습니다
- **보스별 자동 분할·수동 분할 및 일괄 등록** — 여러 보스를 이어서 잡을 때 클리어 후 다음 보스에 입장하면 앞 영상을 자동 저장하고 새 파일로 이어서 녹화하며, `분할` 버튼이나 분할 단축키(기본 `Ctrl+Shift+F11`)로 직접 나눌 수 있습니다. 위젯에 현재 감지된 보스·페이즈·저장 건수가 실시간 표시되고, 연속 녹화 종료 후 `일괄 등록`으로 여러 보스의 클리어 타임을 한 번에 등록할 수 있습니다
- **장면 스냅샷 및 녹화 보관함 용량 관리** — 앱 내 플레이어에서 카메라 버튼(`S`)으로 현재 장면을 이미지로 복사·저장할 수 있습니다. 녹화 목록에서 영상별 잠금으로 중요 영상을 보호하고, 상단 `용량 정리`로 잠금 외 오래된 영상을 휴지통으로 정리할 수 있습니다
- **예상 수익·메이플포인트 환산 이미지 및 다크 버전** — 대시보드에서 예상 수익 카드와 메이플포인트 환산 카드도 이미지로 저장할 수 있으며, 모든 수익 공유 이미지에서 라이트·다크 테마를 전환할 수 있습니다
- **공유 이미지 클립보드 바로 복사** — 수익 이미지와 스냅샷 미리보기 창에서 `복사하기`로 파일 저장 없이 클립보드에 바로 복사해 붙여넣을 수 있습니다

#### 개선

- **공유 이미지 미리보기 전환 및 옵션 기억** — 대시보드 이미지 미리보기에서 `주간 / 예상 / 메포`를, 수익 현황 이미지 미리보기에서 `주간 / 월간`과 이전·다음 기간(`<` / `>`)을 창을 닫지 않고 바로 오갈 수 있습니다(주간↔월간 전환 시 기준 월 자동 연동). 마지막으로 고른 라이트·다크 테마와 캐릭터명 가리기 설정도 기억합니다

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
