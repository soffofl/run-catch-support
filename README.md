# RUN CATCH 지원 페이지

RUN CATCH 모바일 앱의 **개인정보처리방침**, **고객 지원**, **설치 안내** 페이지입니다.
Google Play와 App Store 심사에 제출하는 공개 주소로 사용합니다.

- 개인정보처리방침: https://soffofl.github.io/run-catch-support/
- 설치 안내: https://soffofl.github.io/run-catch-support/install/
- 원본: 앱 저장소의 `outputs/run-catch-mobile/1.0.0/`

이 저장소에는 앱 소스나 서명 키가 들어 있지 않습니다. 정적 페이지 두 장과 앱이 받아 가는 대회 목록 `catalog/v1.json`이 있습니다.
테스터가 받는 APK는 저장소가 아니라 [릴리스](https://github.com/soffofl/run-catch-support/releases)에 올립니다.

## 수정할 때

`index.html`이나 `install/index.html`을 고치고 커밋하면 GitHub Pages가 자동으로 다시 배포합니다.
방침 내용을 바꾸면 페이지의 시행일과 앱 안의 `assets/privacy.txt`도 같이 맞춰야 합니다.

새 APK를 배포할 때는 릴리스에 새 태그로 올리고 `install/index.html`의 내려받기 주소를 함께 고칩니다.

대회 목록은 앱 저장소의 `assets/races.json`을 고쳐 `revision`을 올리고 `flutter test`를 통과시킨 뒤 `catalog/v1.json`으로 그대로 복사합니다. 이 파일을 지우거나 주소를 바꾸면 설치된 앱이 새 목록을 받지 못합니다.
