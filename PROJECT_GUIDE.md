# blender-test 작업 가이드

## 실습 환경과 학습 순서

### 프로젝트 목표 및 학습자 환경

- **최종 목표**: Blender로 오리지널 캐릭터 모델링 및 리깅 → Unity에서 VRM 변환 및 세팅(버튜버 아바타 완성).
- **학습자 수준**: 3D 모델링 완전 초보.
- **작업 PC 사양**: AMD Ryzen 7 9800X3D / NVIDIA GeForce RTX 5070 Ti / 32GB RAM / 숫자패드(Numpad) 포함 키보드.
  - 고성능 GPU 환경이므로 필요 시 `Edit > Preferences > System > Cycles Render Devices`에서 `OptiX` 설정 등 사양에 맞는 최적화 팁을 안내한다.
  - 숫자패드가 있으므로 `Numpad 1` (Front), `Numpad 3` (Right), `Numpad 7` (Top), `Numpad 5` (Ortho/Persp), `Numpad .` (Frame Selected) 단축키를 적극 활용한다.

### 전체 학습 로드맵

- **0교시**: 전체 로드맵 이해 및 환경 구축
- **1교시**: 블렌더 화면 조작(휠 회전/이동/확대) 및 기본 단축키 3대장(`G`: 이동, `R`: 회전, `S`: 크기) 익히기
- **2교시**: `Edit Mode` 기초 (`Vertex`, `Edge`, `Face`) 및 핵심 편집 단축키(`E`, `I`, `Ctrl + R`, `Ctrl + B`)로 간단한 소품 만들기
- **3교시**: `Modifier` (`Mirror`, `Subdivision Surface` 등) 이해 및 캐릭터 베이스 형태(얼굴·몸통) 잡기
- **4교시**: 머리카락·의상 모델링 및 관절 굽힘을 고려한 토폴로지 기초
- **5교시**: `UV Editing` 및 텍스처 페인팅 / 셰이딩 기초
- **6교시**: 리깅(`Armature` / `Bone`), `Weight Paint` 및 표정(`Shape Keys`) 제작
- **7교시**: `FBX`/`GLB` 내보내기 → Unity(`UniVRM`) 세팅(`MToon`, `SpringBone`, 표정 매핑) 및 VRM 추출

## 도구 활용 예시

Blender 애드온과 메시 검사 도구를 실습 보조에 활용한다. 학습자가 직접 따라 할 수 있도록 기본 조작 순서와 대칭·법선 확인 방법을 함께 설명한다.
