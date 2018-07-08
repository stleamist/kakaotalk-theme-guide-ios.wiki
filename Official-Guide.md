# kakaotalkThemeGuide

카카오톡 사용자 테마가이드  
**IOS**

**UPDATE2018/01/03**


## STEP1 사용자테마설명 및 체크포인트
### 카카오톡 사용자 테마란?
테마는 카카오톡의 친구리스트, 대화방 말풍선, 폰트 색상 등 카카오톡의 주요화면 이미지와 색깔을 자신의 취향에 맞게 변경 할 수 있도록 하는 기능입니다.  
우리 가족의담긴 소중한 사진, 내가 만든 개성있는 캐릭터로 나만의 테마를 만들어 보세요!

### 사용자테마 제작 체크포인트!!
- 카카오톡 5.1.0 이상 부터 지원합니다.
- kakaoTalk.css 파일명은 변경불가
- 이미지는 3GS와 4이상의 레티나 사이즈로 2가지 제작
- 최종 테마 파일은 반드시 .ktheme 확장자로 저장

### 사용자테마 파일 다운로드
[kakao.com](http://kakao.com) > 서비스> 카카오톡 > 사용자테마 에서 원하시는 카카오톡 샘플테마를 다운로드 받으세요.
[https://www.kakaocorp.com/service/KakaoTalk](https://www.kakaocorp.com/service/KakaoTalk)


## STEP2 변경 가능 리소스 확인
### 테마정보
<table>
    <tr>
        <th>스타일명</th>
        <th>설명</th>
        <th>요소</th>
        <th>리소스명</th>
        <th>비고</th>
    </tr>
    <tr>
        <td rowspan="5">[[ManifestStyle]] <br/>기본정보</td>
        <td>테마 ID</td>
        <td><code>-kakaotalk-theme-id</code></td>
        <td><code>com.kakao.talk.theme.apeachios</code></td>
        <td>아이디명</td>
    </tr>
    <tr>
        <td>테마 이름</td>
        <td><code>-kakaotalk-theme-name</code></td>
        <td><code>Apeach</code></td>
        <td>름</td>
    </tr>
    <tr>
        <td>테마 버전</td>
        <td><code>-kakaotalk-theme-version</code></td>
        <td><code>6.4.0</code></td>
        <td></td>
    </tr>
    <tr>
        <td>테마 URL</td>
        <td><code>-kakaotalk-theme-url</code></td>
        <td><code>http://www.kakao.com</code></td>
        <td></td>
    </tr>
    <tr>
        <td>테마 제작자</td>
        <td><code>-kakaotalk-author-name</code></td>
        <td><code>Kakao Corp</code></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>테마 아이콘</td>
        <td></td>
        <td><code>commonIcoTheme.png</code></td>
        <td>카카오톡 앱 테마리스트 노출<br/>162px * 162px</td>
    </tr>
</table>

### 네비게이션 바
<table>
    <tr>
        <th>스타일명</th>
        <th colspan="2">설명</th>
        <th>요소</th>
        <th>리소스명</th>
        <th>비고</th>
    </tr>
    <tr>
        <td rowspan="4">[[NavigationBarStyle1-V4]]<br/>상단 타이틀 배경</td>
        <td rowspan="4">1</td>
        <td>배경색상</td>
        <td><code>background-color</code></td>
        <td><code>#FFDEDE</code></td>
        <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
    </tr>
    <tr>
        <td>배경 이미지</td>
        <td><code>-ios-background-image</code></td>
        <td><code>navibarBgImage.png</code></td>
    </tr>
    <tr>
        <td>세로 1타입</td>
        <td><code>-ios-landscape-568h-background-image</code></td>
        <td><code>navibarBgImageLandscape01.png</code></td>
        <td>배경 이미지로 제작시</td>
    </tr>
    <tr>
        <td>세로 2타입</td>
        <td><code>-ios-landscape-background-image</code></td>
        <td><code>navibarBgImageLandscape02.png</code></td>
        <td>배경 이미지로 제작시</td>
    </tr>
    <tr>
        <td rowspan="2">[[NavigationItemTitleStyle1-V4]]<br/>상단 타이틀/버튼 색상</td>
        <td rowspan="2">2</td>
        <td>타이틀<br/>좌,우 버튼색상</td>
        <td><code>-ios-text-color</code></td>
        <td><code>#000000</code></td>
        <td></td>
    </tr>
    <tr>
        <td>텍스트 투명도</td>
        <td><code>-ios-text-alpha</code></td>
        <td><code>0.85</code></td>
        <td></td>
    </tr>
</table>

### 검색 바
<table>
    <tr>
        <th>스타일명</th>
        <th colspan="2">설명</th>
        <th>요소</th>
        <th>리소스명</th>
        <th>비고</th>
    </tr>
    <tr>
        <td>[[SearchBarStyle1-V4]]<br/>검색 바</td>
        <td>1</td>
        <td>배경색상</td>
        <td><code>background-color</code></td>
        <td><code>#FFDEDE</code></td>
        <td></td>
    </tr>
</table>

### 탭 메뉴
<table>
    <tr>
        <th>스타일명</th>
        <th colspan="2">설명</th>
        <th>요소</th>
        <th>리소스명</th>
        <th>비고</th>
    </tr>
    <tr>
        <td rowspan="4">[[TabBarTitleStyle1-V4]]<br/>탭 메뉴 텍스트</td>
        <td rowspan="4">1</td>
        <td>텍스트 색상</td>
        <td><code>-ios-text-color</code></td>
        <td><code>#FEC7C7</code></td>
        <td></td>
    </tr>
    <tr>
        <td>텍스트 투명도</td>
        <td><code>-ios-text-alpha 1.0;</code></td>
        <td><code>1.0</code></td>
        <td></td>
    </tr>
    <tr>
        <td>텍스트 선택 컬러</td>
        <td><code>-ios-selected-text-color #E67373;</code></td>
        <td><code>#E67373</code></td>
        <td></td>
    </tr>
    <tr>
        <td>텍스트 선택 투명도</td>
        <td><code>-ios-selected-text-alpha 1.0;</code></td>
        <td><code>1.0</code></td>
        <td></td>
    </tr>
    <tr>
        <td rowspan="4">[[TabBarItemStyle1-V4]]<br/>탭 메뉴 아이템</td>
        <td rowspan="3">2</td>
        <td>배경 이미지</td>
        <td><code>-ios-background-image</code></td>
        <td><code>tabBgImage.png</code></td>
        <td><strong>높이 49pt 고정 (필수)</strong><br/>*stretchable image</td>
    </tr>
    <tr>
        <td>가로 1타입</td>
        <td><code>-ios-landscape-background-image</code></td>
        <td><code>tabBgImageLandscape01.png</code></td>
        <td rowspan="2">배경 이미지로 제작시</td>
    </tr>
    <tr>
        <td>가로 2타입</td>
        <td><code>-ios-landscape-568h-background-image</code></td>
        <td><code>tabBgImageLandscape02.png</code></td>
    </tr>
</table>