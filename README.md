# Coloring Templates

이 저장소는 AI Coloring Book 앱이 원격으로 가져오는 색칠공부 템플릿 카탈로그입니다.

- jsDelivr URL: `https://cdn.jsdelivr.net/gh/liveasfilm/coloring-templates@main/manifest.json`
- 총 42개 템플릿
- 카테고리: 이탈리안 브레인롯

## 추가 방법
1. `images/`에 라인아트 파일 추가
2. `thumbs/`에 400px JPEG 썸네일 추가 (`sips -s format jpeg -Z 400 ...`)
3. `manifest.json`의 `templates` 배열에 항목 추가
4. push → jsDelivr이 몇 분 내 캐시 갱신
