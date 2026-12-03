# 윤오의 첫 번째 생일

윤오의 모바일 돌잔치 초대장입니다. 별도 빌드 없이 `index.html`로 작동합니다.

- [초대장 열기](https://sjg02122.github.io/yoono/)
- GitHub Pages 게시 위치는 `main` 브랜치의 루트입니다.
- 일시 2027년 1월 1일 금요일 오전 11시 30분
- 장소 63뷔페 파빌리온 용산 (서울 용산구 한강대로23길 55 아이파크몰 리빙파크 8층)

## 사진 넣기

1. 사진 파일을 `assets/` 폴더에 올립니다.
2. `index.html`의 `const photos`에서 원하는 사진 자리에 파일 경로를 입력합니다. 예를 들어 `cover: 'assets/cover.jpg'`를 넣으면 표지 사진이 표시됩니다.
3. `gallery`의 여섯 값은 화면에 보이는 순서입니다. `closing`은 마지막 감사 화면의 사진입니다. 빈 문자열로 둔 자리는 빈칸으로 표시됩니다.

공유 미리보기는 `assets/share-card.jpg`를 사용합니다. 다른 사진이나 카드를 쓰려면 `index.html`의 `og:image`에 그 이미지의 전체 HTTPS 주소를 넣고 이미지 크기와 대체 문구도 맞춥니다.

행사 일시나 장소를 바꿀 때는 초대장 HTML과 기본 캘린더용 \`yoono-first-birthday.ics\`의 일정 정보도 함께 업데이트합니다.

배경음악은 Nesrality의 [Happy Birthday – Jazz Piano Style](https://pixabay.com/music/special-occasions-happy-birthday-jazz-piano-style-117256/)입니다. [Pixabay 콘텐츠 라이선스](https://pixabay.com/service/license-summary/)에 따라 초대장 안에서 재생합니다.
