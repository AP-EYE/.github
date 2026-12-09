<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/ap-eye-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/ap-eye-banner-light.png">
    <img src="./assets/ap-eye-banner-light.png" width="100%" alt="AP-EYE · API Security Research · CCIT-2">
  </picture>
</p>

<h1 align="center">누가 이 API의 데이터를 볼 수 있는가?</h1>

<p align="center">
  AP-EYE는 API 트래픽에서 <strong>요청자·객체·접근 정책</strong>의 근거를 연결하는<br>
  CCIT-2의 공개 캡스톤 연구 프로젝트입니다. 현재 집중 범위는 <strong>읽기 BOLA</strong>입니다.
</p>

<p align="center">
  <a href="https://github.com/AP-EYE/workspace"><strong>프로젝트 코드</strong></a> ·
  <a href="https://github.com/AP-EYE/workspace/blob/develop/arch/architecture.md">아키텍처</a> ·
  <a href="https://github.com/AP-EYE/workspace/blob/develop/docs/service-guide.md">통합 데모</a> ·
  <a href="https://github.com/AP-EYE/workspace/issues">이슈</a>
</p>

---

## AP-EYE가 보는 것

API가 `200 OK`를 반환했다는 사실만으로는 권한 위반을 판단할 수 없습니다.
실제로 반환된 객체를 **누가 요청했고, 어떤 조건에서 볼 수 있는지** 확인해야 합니다.

1. **수집 · 목록화**: 관측된 API 요청·응답을 정리하고, 관련 요청을 세션으로 연결합니다.
2. **1차 선별**: 규칙과 모델로 추가 검토할 요청을 추립니다. **후보 선별은 취약점 확정이 아닙니다.**
3. **2차 근거 검토**: 요청자·객체 소유자·액세스 정책을 대조합니다. 근거가 부족하면 정상으로 넘기지 않고 보류합니다.

## 어디서 시작할까요?

| 궁금한 것 | 바로가기 |
| --- | --- |
| 코드를 보거나 개발에 참여하고 싶어요 | [workspace 저장소](https://github.com/AP-EYE/workspace) · [기여 가이드](https://github.com/AP-EYE/workspace/blob/develop/CONTRIBUTING.md) |
| 구성 요소가 어떻게 연결되는지 보고 싶어요 | [아키텍처 문서](https://github.com/AP-EYE/workspace/blob/develop/arch/architecture.md) |
| 시연 환경과 확인 범위를 알고 싶어요 | [통합 서비스 가이드](https://github.com/AP-EYE/workspace/blob/develop/docs/service-guide.md) |
| 연구 결과와 한계를 확인하고 싶어요 | [연구 문서 색인](https://github.com/AP-EYE/workspace/tree/develop/docs) · [VulnShop 독립 평가 기록](https://github.com/AP-EYE/workspace/blob/develop/docs/research/2026-11-27-vulnshop-ml-evaluation/README.md) |

> **연구 프로젝트입니다.** 통제된 시나리오에서 나온 결과는 실제 운영 환경이나 여러 앱에서의 성능을 보장하지 않습니다.

## Project Team

중부대학교 정보보호학전공 캡스톤 팀 **CCIT-2**. [GitHub 기여 내역](https://github.com/AP-EYE/workspace/graphs/contributors)
