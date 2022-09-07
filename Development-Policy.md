# 개발 철학

## 핵심 가치

1. 가독성
2. 접근성
3. 개발 지속 가능성

# 브랜치 운영

- `main`: 기능 브랜치. 직접 푸시 불가능.
- `develop`: 기능 개발 브랜치.
- `publish`: 글을 쓰는 브랜치. 직접 푸시 가능, 정기적으로 `main`에서 당겨올 것 (자동화 예정)
- `fix#xx`: xx번 이슈를 해결을 위한 브랜치. `develop`에서 따서 `develop`으로 스쿼시 머지 
- `merge-main/mmdd`: 어떤 이유로 핫픽스를 한 경우, `develop`으로 당기는 브랜치
- 참고: https://github.com/Phryxia/nuko-library-v3/issues/20