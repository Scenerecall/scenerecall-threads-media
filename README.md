# SceneRecall — Threads 영상 창고

`@scenerecall_music` 인스타그램 릴스를 **스레드(@scenerecall_music)에 자동 게시**하기 위한 공개 영상 호스팅 저장소입니다.

- 스레드 Graph API는 인스타 CDN(`scontent-*.cdninstagram.com`)의 mp4를 받아가지 못합니다(실측: 컨테이너 즉시 `ERROR / UNKNOWN`).
- 이 저장소의 `raw.githubusercontent.com` URL은 스레드가 정상적으로 받아갑니다(실측: `IN_PROGRESS` → `FINISHED`, 20~30초).

## 파일 규칙

- 경로: `reels/<인스타 shortcode>.mp4` (예: `reels/DgfTzmnhXcy.mp4`)
- 직링크: `https://raw.githubusercontent.com/Scenerecall/scenerecall-threads-media/main/reels/<shortcode>.mp4`
- 파일 크기는 100MB 미만이어야 합니다(GitHub 하드 리밋). 대부분 2~20MB입니다.

## 운영 원칙

- 스레드 게시가 끝난 릴스의 mp4는 이 저장소에서 정리(삭제)합니다. 인스타 원본이 남아 있으므로 다시 필요해지면 재업로드하면 됩니다.
- 한 번에 보관하는 파일은 최근 3개 이하로 유지합니다(용량 관리).
- 이 저장소에는 영상과 이 안내문 외의 개인 자료를 올리지 않습니다.
