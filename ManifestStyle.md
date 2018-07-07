# `ManifestStyle `
카카오톡 테마의 기본 정보를 정의하는 선택자입니다. 식별자, 이름, 버전, URL, 제작자 이름을 선언할 수 있습니다.
## `-kakaotalk-theme-id`
**문법**

    -kakaotalk-theme-id: url


**예시**

    -kakaotalk-theme-id: url('com.kakao.talk.theme.ThemeName');


테마의 고유한 식별자(identifier)를 선언할 수 있는 속성입니다. 식별자의 이름은 [Reverse Domain Name Notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation)을 따라 `com.yourcompany.ThemeName`과 같이 선언되어야 합니다. 카카오에서는 `com.kakao.talk.theme.ThemeName`과 같이 선언할 것을 권장하고 있습니다.
동일한 식별자의 테마를 연이어 설치한다면, 카카오톡 앱에서는 두 테마를 동일한 테마로 간주하여 가장 마지막에 설치한 테마만 남깁니다.
## `-kakaotalk-theme-name`
## `-kakaotalk-theme-version`

**문법**

    -kakaotalk-theme-version: url

**예시**

    -kakaotalk-theme-version: url('1.2.3');

## `-kakaotalk-theme-url`
## `-kakaotalk-author-name`