# Blender로 만드는 첫 버튜버 아바타

의자 하나를 만드는 연습에서 시작해 나만의 캐릭터를 모델링하고, 표정과 움직임을 더해 Unity에서 VRM 아바타로 내보내는 학습 프로젝트입니다. Blender를 처음 쓰는 사람을 위해 화면에서 찾을 메뉴와 도구는 영어로, 사용 목적은 한국어로 적습니다.

<p align="center">
  <a href="docs/readme/front.png"><img src="docs/readme/front.png" width="250" alt="의자 정면"></a>
  <a href="docs/readme/preview.png"><img src="docs/readme/preview.png" width="250" alt="좌판과 등받이"></a>
  <a href="docs/readme/rear.png"><img src="docs/readme/rear.png" width="250" alt="의자 뒷면"></a>
</p>

2교시 실습 파일 chair.blend를 정면, 앞쪽 대각선, 뒤쪽 위에서 렌더링했습니다. 좌판과 다리가 이어지는 부분을 비교해 보세요.

## 실습 이어가기

[학습 진도표](TODO.md)에서 진행 중인 교시와 마지막으로 마친 실습을 확인하세요. 작업 파일은 Blender의 `File > Open`에서 열고, 다른 형태를 시도할 때는 `File > Save As`로 사본을 만들어 연습하세요.

| 교시 | 만들어 볼 것 | 익힐 도구 |
| --- | --- | --- |
| 0–1 | 여러 방향에서 보고 위치와 크기를 바꾼 기본 도형 | 화면 조작, `G`, `R`, `S` |
| 2 | 좌판과 다리가 있는 [의자](chair.blend) | `Edit Mode`, `Extrude`, `Loop Cut` |
| 3 | 좌우가 대칭인 얼굴과 몸통 | `Mirror`, `Subdivision Surface`, `Shade Smooth` |
| 4–5 | 머리카락과 의상, 색과 질감 | 관절 주변의 면 배치, `UV Editing`, `Texture Paint` |
| 6–7 | 움직이고 표정을 짓는 아바타 | `Armature`, `Weight Paint`, `Shape Keys`, Unity와 UniVRM |

## 3교시 실습 · 얼굴 윤곽 잡기

[지난 실습](todo_logs/todo_log_2026-12-02.md)에서 한쪽만 편집하면 반대쪽도 따라 움직이도록 설정했습니다. 로컬에 저장한 3교시 파일이 있다면 그 파일을 열고, 없다면 지난 실습의 마지막 항목을 따라 반쪽 메시를 준비하세요.

1. `Numpad 1`로 정면을 봅니다. `Mirror`의 `Clipping`이 켜져 있고 `Subdivision Surface`의 `Levels Viewport`가 2인지 확인합니다.
2. `Edit Mode`에서 키보드 위쪽 숫자 `1`을 눌러 `Vertex` 선택 모드로 전환합니다. 볼에 해당하는 점 하나를 선택하고 `G`, `X`를 차례로 눌러 얼굴 폭을 조금 바꿔 보세요.
3. `Numpad 3`으로 옆모습을 봅니다. 턱에 해당하는 점을 선택하고 `G`, `Y`로 앞뒤 위치를 조절합니다. 정면과 측면을 번갈아 보며 턱과 뒤통수의 윤곽을 확인하세요.

**확인할 점**은 한쪽 볼만 움직여도 양쪽이 함께 바뀌고 얼굴 가운데가 벌어지지 않는지입니다. 이동 중에는 `Esc`로 취소하고, 이미 확정한 수정은 `Ctrl + Z`로 되돌릴 수 있습니다. 얼굴 윤곽이 잡히면 같은 방식으로 몸통의 폭과 두께를 조절해 보세요.

## 학습 기록

- [TODO.md](TODO.md)에서 교시별 진도와 다음 실습을 확인합니다.
- [날짜별 기록](todo_logs/)에서 실습 과정과 확인한 결과를 다시 찾아볼 수 있습니다.
- [agents.md](agents.md)에 수업 진행 방식과 영어 UI 표기 기준을 정리했습니다.

## 반복 실행과 디스크 사용량

1. 개발 전과 검증 직전에 저장소 전체와 `docs/`의 파일 수와 바이트 합계를 기록한다. 숨김 파일을 포함하고 `.git`과 링크는 제외한다. 공유 캐시와 가상 디스크는 별도로 표시한다.
2. 저장소 루트에서 `& 'C:\Program Files\Blender Foundation\Blender 5.3\blender.exe' --background --factory-startup --disable-autoexec chair.blend --python-exit-code 1 --python-expr "import bpy; assert len(bpy.context.scene.objects); print('OBJECTS',len(bpy.context.scene.objects))"` 명령을 같은 조건으로 두 번 실행한다. 각 실행 후 같은 범위를 측정하고 새 경로가 계속 생기는지 확인한다. 다른 작업이 파일을 생성한다면 해당 출력도 따로 측정한다.
3. 장면 저장 없이 읽기만 한다. 렌더나 내보내기를 변경했다면 별도 출력 폴더를 지정하고 원본과 비교한다. 정리 전후 수치와 보존 이유, 재검증 결과는 날짜별 작업 로그에 남긴다.
