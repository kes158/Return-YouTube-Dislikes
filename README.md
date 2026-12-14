# Return-YouTube-Dislikes

An iOS tweak that brings back dislikes on YouTube app, sideloadable.

## How it works

The tweak accesses the [Return YouTube Dislike](https://www.returnyoutubedislike.com) database. The 11-digit identifier of videos and shorts you watch will be shared with the Return YouTube Dislike server in order to retrieve dislike count data and have that replaced the "Dislike" text with the actual number.

The tweak also provides an option to submit your like/dislike data to their RYD database, along with your uniquely generated anonymous ID and the video identifier. Head over to Settings > "Return YouTube Dislike" and you will see "Enable vote submission" option near the bottom. This option is disabled by default.

## Building

- Clone this project (of course).
- Use latest [Theos](https://github.com/theos/theos).
- Clone [YouTubeHeader](https://github.com/PoomSmart/YouTubeHeader) to `$THEOS/include/YouTubeHeader`.
- Run `make` or `make package FINALPACKAGE=1` or `make package FINALPACKAGE=1 THEOS_PACKAGE_SCHEME=rootless` in your Terminal.

## GitHub Actions에서 deb 만들기

1. 이 포크 저장소의 **Actions → Build RYD deb → Run workflow**를 엽니다. 포크의 Actions가 비활성화되어 있으면 먼저 활성화합니다.
2. **Use workflow from**은 `main`으로 둡니다. **source_ref**에 빌드할 소스를 입력합니다.
   - `main`: 이 포크의 현재 소스. 원본 저장소의 새 커밋은 **Sync fork**로 가져온 뒤 빌드합니다.
   - `234c638bc28db088cb2e7cef428ab7baff60c5cf`: 이전 **1.14.2** 소스. 최근 숏츠 변경 전 버전과 비교할 때 사용합니다.
3. 완료된 실행의 **Artifacts**에서 ZIP을 내려받아 풉니다. rootless `.deb`와 소스 커밋·SHA-256을 기록한 `build-source.txt`가 들어 있습니다.

워크플로는 수동 실행만 지원합니다. 이 작업은 deb만 생성하며, YouTube-IPA 저장소의 주입 소스를 자동으로 바꾸지 않습니다. 이전 버전에서 버벅임이 해결되는지는 같은 YouTube 버전과 설정으로 기기에서 비교해야 합니다.

## Credits

Vote submission code is ported to Objective-C, from https://github.com/Anarios/return-youtube-dislike
