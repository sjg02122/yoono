# 윤오의 첫 번째 생일

윤오의 모바일 돌잔치 초대장입니다. 별도 빌드 없이 `index.html`로 작동합니다.

- [초대장 열기](https://sjg02122.github.io/yoono/)
- GitHub Pages 게시 위치는 `main` 브랜치의 루트입니다.
- 화면에 표시되는 일시와 장소는 예시 정보입니다.

## 사진 넣기

1. 사진 파일을 `assets/` 폴더에 올립니다.
2. `index.html`의 `const photos`에서 원하는 사진 자리에 파일 경로를 입력합니다. 예를 들어 `cover: 'assets/cover.jpg'`를 넣으면 표지 사진이 표시됩니다.
3. `gallery`의 여섯 값은 화면에 보이는 순서입니다. `closing`은 마지막 감사 화면의 사진입니다. 빈 문자열로 둔 자리는 빈칸으로 표시됩니다.

카카오톡 등에서 사용할 링크 미리보기 사진은 `index.html`의 `<head>`에 `og:image` 메타 태그를 추가하고 게시된 사진의 전체 HTTPS 주소를 넣습니다.
