# Blender 학습 진도 (TODO)

- [x] 2026-12-31 [프로젝트 제작 기준과 AI 작업 절차 구분](todo_logs/todo_log_2026-12-31.md#프로젝트-제작-기준과-ai-작업-절차-구분)

- [x] 2026-12-31 [프로젝트별 지침 분리](todo_logs/todo_log_2026-12-31.md#프로젝트별-지침-분리)

- [x] 2026-12-31 [기존 검증 환경 재사용과 지침 분량 점검](todo_logs/todo_log_2026-12-31.md#기존-검증-환경-재사용과-지침-분량-점검)

- [x] 2026-12-31 [디스크 사용량 검증](README.md#반복-실행과-디스크-사용량) 절차 반영 및 기존 산출물 점검 완료 · [Blender 장면 읽기 기록](todo_logs/todo_log_2026-12-31.md#개발-산출물-정리와-반복-검증)

[공통 개발 사전 조회 지침 최신화](todo_logs/todo_log_2026-12-21.md#공통-개발-사전-조회-지침-최신화)

[프로젝트별 파일 저장 지침](todo_logs/todo_log_2026-12-18.md#프로젝트별-파일-저장-위치)

[외부 도구와 의존성 보안 지침 적용](todo_logs/todo_log_2026-12-18.md#외부-도구와-의존성-보안-지침) · [의존성 보안 점검](todo_logs/todo_log_2026-12-18.md#외부-의존성-보안-점검-결과)

[학습 안내와 3교시 실습](README.md)

## 현재 상태

- **현재 단계**: 3교시 진행 중 (`Mirror` + `Subdivision Surface` + `Shade Smooth` 적용 완료, 다음 시간 캐릭터 베이스 빚기 실습 예정)
- **최종 목표**: Blender 오리지널 캐릭터 모델링·리깅 → Unity VRM 변환 및 세팅
- **최근 실습 기록**: [3교시 대칭 모델링 준비](./todo_logs/todo_log_2026-12-02.md)

## 커리큘럼 체크리스트

- [ ] **사전 검토 · 캐릭터 베이스 실습** — 다음 실습에서 [character-3d](https://github.com/BrokenMental/dev-root-base/blob/29a0c31ec88c0cc62e22c02c614a31eba300554a/dev-knowledge-base/production-tools.md#모델링과-영상-비교-참고-자료)의 윤곽 비교만 가져와 직접 만든 베이스를 같은 거리로 회전한다. 정면과 옆면의 턱선을 확인하고 수정한 한 부위가 사선에서도 자연스러운지 본다. 셰이딩 수업에서는 [재질 검사](https://github.com/BrokenMental/dev-root-base/blob/29a0c31ec88c0cc62e22c02c614a31eba300554a/dev-knowledge-base/docs/knowledge/visual-development.md#재질의-색과-반사-구분)로 색과 반사를 분리한다. [검토 기록](todo_logs/todo_log_2027-01-02.md#개발-도구-사전-검토-항목-추가)
- [ ] **사전 검토 · 팔꿈치와 어깨의 부피** — 6교시 리깅에서 팔꿈치를 굽히고 어깨를 든 자세를 저장한다. Weight Paint만 고친 뒤에도 눌리면 보조 뼈를 시험한다. 같은 구도로 관절 양옆의 윤곽과 VRM 재생 결과를 비교한다. [검토 기록](todo_logs/todo_log_2027-01-02.md#팔꿈치와-어깨의-부피)
- [ ] **사전 검토 · 6교시 손목 리깅과 VRM 출력** — 6교시 리깅에서 [전완 회전](https://github.com/BrokenMental/dev-root-base/blob/5984f1c0edb49da5a7077149fac3b76b36346985/dev-knowledge-base/docs/knowledge/visual-development.md#손목-비틀림-분산)을 참고해 손바닥을 위아래로 돌려 본다. 손목이 가늘어지면 보조 뼈와 Weight Paint를 조정하고 같은 각도에서 손목 단면을 비교한다. VRM 출력 수업 때 재생기에서도 같은 자세가 유지되는지 본다. [arjun988 Blender Skills](https://github.com/BrokenMental/dev-root-base/blob/5984f1c0edb49da5a7077149fac3b76b36346985/dev-knowledge-base/production-tools.md#제작-단계별-참고-자료와-적용-한계)는 내보내기 순서를 확인할 때 문서만 참고한다. [검토 기록](todo_logs/todo_log_2027-01-02.md#6교시-손목-리깅과-vrm-출력)

- [x] **0교시**: 전체 로드맵 이해 및 환경 구축
- [x] **1교시**: 블렌더 화면 조작(휠 회전/이동/확대) 및 기본 단축키 3대장(`G`: 이동, `R`: 회전, `S`: 크기) 익히기
- [x] **2교시**: `Edit Mode` 기초 및 핵심 편집 단축키로 간단한 소품 만들기 (`chair.blend` 완성)
- [/] **3교시**: `Modifier` 활용 및 캐릭터 베이스 형태(얼굴·몸통) 잡기
- [ ] **4교시**: 머리카락·의상 모델링 및 토폴로지 기초
- [ ] **5교시**: `UV Editing` 및 텍스처 페인팅 / 셰이딩 기초
- [ ] **6교시**: 리깅(`Armature`), `Weight Paint`, 표정(`Shape Keys`) 제작
- [ ] **7교시**: Unity(`UniVRM`) 변환, 물리/표정 세팅 및 VRM 추출

## 상세 작업 기록

[README 화면 모음과 문서 정리](todo_logs/todo_log_2026-12-14.md#readme-gallery)

[푸시와 자동 배포 지침 정비](todo_logs/todo_log_2026-12-13.md#push-deployment-guidance)

[2026-12-13 학습 안내 작성](todo_logs/todo_log_2026-12-13.md#blender-readme)

[2026-12-13 공통 지침과 TODO 점검](todo_logs/todo_log_2026-12-13.md#project-guidance-review)

[2026-12-30 공통 사전 적용과 검증 경험 기록](todo_logs/todo_log_2026-12-30.md#공통-사전-적용과-검증-경험-기록)
