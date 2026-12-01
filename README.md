# 관객 모션 라이브러리

[공개 카탈로그 열기](https://ira-audience-motion-library.vercel.app/)

반응형 디스플레이 실험용 합성 관객 1,027개 장면입니다. 각 장면에는 관객 6명의 90초 보행·관람 동작이 들어 있습니다. 원본은 30fps이며, 장면 번호는 첫 장면 000001부터 마지막 장면 001074 사이에 분포합니다. 카탈로그에서 장면 번호나 시드로 찾을 수 있습니다.

각 행에서 인체 모션과 바닥 궤적 영상을 함께 재생하거나, 6명 모션 NPZ·개인별 원본 NPZ·궤적 NPZ를 받을 수 있습니다. 공개된 데이터는 시뮬레이션으로 생성되었습니다. 인체 미리보기에는 SMPL-X를, 관절 동작 생성에는 MotionPersona를 사용했습니다.

## 일괄 다운로드

[데이터 릴리스](https://github.com/jaeheumra-prog/ira-audience-motion-library/releases/tag/audience-v1)에는 ZIP 66개가 있습니다. 001–065는 순환형 장면이고, 066은 파일럿·v1 예시 영상과 배열입니다. 각 ZIP의 정확한 장면 목록, 파일 크기 및 SHA-256은 [archives.json](archives.json)에 있습니다. MP4와 NPZ는 각각 압축을 풀어 독립적으로 사용할 수 있습니다.

## 모션 배열

웹에서 받은 6명 모션 NPZ에서 `quats`는 (6, 2700, 23, 4) 형태의 지역 관절 회전이며 성분 순서는 (w, x, y, z)입니다. `root`는 (6, 2700, 3) 형태이며 Y가 위쪽입니다. 바닥 궤적 NPZ의 `target_world_xy_m`과 `pelvis_world_xy_m`는 (6, 2700, 2) 형태의 미터 단위 좌표입니다. Python에서 `numpy.load(path, allow_pickle=False)`로 열 수 있습니다.
