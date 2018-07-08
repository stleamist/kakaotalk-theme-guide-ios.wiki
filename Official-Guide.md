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
	<thead>
	    <tr>
	        <th>스타일명</th>
	        <th>설명</th>
	        <th>요소</th>
	        <th>리소스명</th>
	        <th>비고</th>
	    </tr>
	</thead>
	<tbody>
	    <tr>
	        <td rowspan="5">[[ManifestStyle]]<br>기본정보</td>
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
	        <td>카카오톡 앱 테마리스트 노출<br>162px * 162px</td>
	    </tr>
	</tbody>
</table>

### 네비게이션 바
<table>
	<thead>
	    <tr>
	        <th>스타일명</th>
	        <th colspan="2">설명</th>
	        <th>요소</th>
	        <th>리소스명</th>
	        <th>비고</th>
	    </tr>
	</thead>
	<tbody>
	    <tr>
	        <td rowspan="4">[[NavigationBarStyle1-V4|NavigationBarStyle#navigationbarstyle1-v4]]<br>상단 타이틀 배경</td>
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
	        <td rowspan="2">[[NavigationItemTitleStyle1-V4]]<br>상단 타이틀/버튼 색상</td>
	        <td rowspan="2">2</td>
	        <td>타이틀<br>좌,우 버튼색상</td>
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
	</tbody>
</table>

### 검색 바
<table>
	<thead>
	    <tr>
	        <th>스타일명</th>
	        <th colspan="2">설명</th>
	        <th>요소</th>
	        <th>리소스명</th>
	        <th>비고</th>
	    </tr>
	</thead>
	<tbody>
	    <tr>
	        <td>[[SearchBarStyle1-V4]]<br>검색 바</td>
	        <td>1</td>
	        <td>배경색상</td>
	        <td><code>background-color</code></td>
	        <td><code>#FFDEDE</code></td>
	        <td></td>
	    </tr>
	</tbody>
</table>

### 탭 메뉴
<table>
	<thead>
	    <tr>
	        <th>스타일명</th>
	        <th colspan="2">설명</th>
	        <th>요소</th>
	        <th>리소스명</th>
	        <th>비고</th>
	    </tr>
	</thead>
	<tbody>
	    <tr>
	        <td rowspan="4">[[TabBarTitleStyle1-V4]]<br>탭 메뉴 텍스트</td>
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
	        <td rowspan="17">[[TabBarItemStyle1-V4]]<br>탭 메뉴 아이템</td>
	        <td rowspan="3">2</td>
	        <td>배경 이미지</td>
	        <td><code>-ios-background-image</code></td>
	        <td><code>tabBgImage.png</code></td>
	        <td><strong>높이 49pt 고정 (필수)</strong><br>*stretchable image</td>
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
	    <tr>
	        <td rowspan="2">3</td>
	        <td>친구 탭</td>
	        <td><code>-ios-friends-normal-icon-image</code></td>
	        <td><code>tabIcoFriends.png</code></td>
	        <td rowspan="2">아이콘 높이가 탭바 배 경보다 크지 않게 제작 권장</td>
	    </tr>
	    <tr>
	        <td>친구 탭 선택</td>
	        <td><code>-ios-friends-selected-icon-image</code></td>
	        <td><code>tabIcoFriendsSelected.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="2">4</td>
	        <td>채팅 탭</td>
	        <td><code>-ios-chats-normal-icon-image</code></td>
	        <td><code>tabIcoChats.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td>채팅 탭 선택</td>
	        <td><code>-ios-chats-selected-icon-image</code></td>
	        <td><code>tabIcoChatsSelected.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td rowspan="2">5</td>
	        <td>채널 탭</td>
	        <td><code>-ios-channel-normal-icon-image</code></td>
	        <td><code>tabIcoChannel.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td>채널 탭 선택</td>
	        <td><code>-ios-channel-selected-icon-image</code></td>
	        <td><code>tabIcoChannelSelected.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td rowspan="2">6</td>
	        <td>찾기</td>
	        <td><code>-ios-recommendees-normal-icon-image</code></td>
	        <td><code>tabIcoFind.png</code></td>
	        <td rowspan="2">글로벌 (3탭)</td>
	    </tr>
	    <tr>
	        <td>찾기 탭 선택</td>
	        <td><code>-ios-recommendees-selected-icon-image</code></td>
	        <td><code>tabIcoFindSelected.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="2">7</td>
	        <td>피코마 탭 (만화)</td>
	        <td><code>-ios-piccoma-normal-icon-image</code></td>
	        <td><code>tabIcoPiccoma.png</code></td>
	        <td rowspan="2">일본 (3탭)</td>
	    </tr>
	    <tr>
	        <td>피코마 탭 (만화) 선택</td>
	        <td><code>-ios-piccoma-selected-icon-image</code></td>
	        <td><code>tabIcoPiccomaSelected.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="2">8</td>
	        <td>게임 탭</td>
	        <td><code>-ios-game-normal-icon-image</code></td>
	        <td><code>tabIcoGamecenter.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td>게임 탭 선택</td>
	        <td><code>-ios-game-selected-icon-image</code></td>
	        <td><code>tabIcoGamecenterSelected.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td rowspan="2">9</td>
	        <td>더보기 탭</td>
	        <td><code>-ios-more-normal-icon-image</code></td>
	        <td><code>tabIcoMore.png</code></td>
	        <td></td>
	    </tr>
	    <tr>
	        <td>더보기 탭 선택</td>
	        <td><code>-ios-more-selected-icon-image</code></td>
	        <td><code>tabIcoMoreSelected.png</code></td>
	        <td></td>
	    </tr>
	</tbody>
</table>


### 프로필 이미지
<table>
	<thead>
	    <tr>
	        <th>스타일명</th>
	        <th colspan="2">설명</th>
	        <th>요소</th>
	        <th>리소스명</th>
	        <th>비고</th>
	    </tr>
	</thead>
	<tbody>
	    <tr>
	        <td rowspan="15">[[DefaultProfileStyle1-V4]]<br>프로필 썸네일 스타일</td>
	        <td rowspan="3">1</td>
	        <td rowspan="3">친구목록 프로필 & 채팅방 프로필</td>
	        <td><code>-ios-profile-small-image</code></td>
	        <td><code>profileImgFriend.png</code></td>
	        <td rowspan="3">프로필 썸네일 3타입 모두 적용시 랜덤하게 프로필에 노출 됨</td>
	    </tr>
	    <tr>
	        <td><code>-ios-profile-small-image-second</code></td>
	        <td><code>profileImgFriend01.png</code></td>
	    </tr>
	    <tr>
	        <td><code>-ios-profile-small-image-third</code></td>
	        <td><code>profileImgFriend02.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="3">2</td>
	        <td rowspan="3">채팅목록 프로필</td>
	        <td><code>-ios-chat-small-image</code></td>
	        <td><code>profileImgChat.png</code></td>
	        <td rowspan="3">프로필 썸네일 3타입 모두 적용시 랜덤하게 프로필에 노출 됨</td>
	    </tr>
	    <tr>
	        <td><code>-ios-chat-small-image-second</code></td>
	        <td><code>profileImgChat01.png</code></td>
	    </tr>
	    <tr>
	        <td><code>-ios-chat-small-image-third</code></td>
	        <td><code>profileImgChat02.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="3">3</td>
	        <td rowspan="3">미니프로필</td>
	        <td><code>-ios-profile-large-image</code></td>
	        <td><code>profileImgMini.png</code></td>
	        <td rowspan="3">프로필 썸네일 3타입 모두 적용시 랜덤하게 프로필에 노출 됨</td>
	    </tr>
	    <tr>
	        <td><code>-ios-profile-large-image-second</code></td>
	        <td><code>profileImgMini01.png</code></td>
	    </tr>
	    <tr>
	        <td><code>-ios-profile-large-image-third</code></td>
	        <td><code>profileImgMini02.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="2">4</td>
	        <td rowspan="3">그룹채팅 프로필</td>
	        <td><code>-ios-groupchat-small-image</code></td>
	        <td><code>profileImgGroupchat02.png</code></td>
	        <td rowspan="3">프로필 썸네일 3타입 모두 적용시 랜덤하게 프로필에 노출 됨<br>그룹프로필 이미지는 iPhone 4 이전 버전 만 지원</td>
	    </tr>
	    <tr>
	        <td><code>-ios-groupchat-chat-image</code></td>
	        <td><code>profileImgGroupchat01.png</code></td>
	    </tr>
	    <tr>
	        <td>5</td>
	        <td><code>-ios-groupchat-large-image</code></td>
	        <td><code>profileImgGroup.png</code></td>
	    </tr>
	    <tr>
	        <td rowspan="3">6</td>
	        <td rowspan="3">친구 그룹 프로필</td>
	        <td><code>-ios-friendgroup-image</code></td>
	        <td><code>profileImgFriendgroup.png</code></td>
	        <td rowspan="3">프로필 썸네일 3타입 모두 적용시 랜덤하게 프로필에 노출 됨</td>
	    </tr>
	    <tr>
	        <td><code>-ios-friendgroup-image-second</code></td>
	        <td><code>profileImgFriendgroup01.png</code></td>
	    </tr>
	    <tr>
	        <td><code>-ios-friendgroup-image-third</code></td>
	        <td><code>profileImgFriendgroup02.png</code></td>
	    </tr>
	</tbody>
</table>


### 친구 리스트
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="6">[[TableViewSectionHeaderStyle1-V4]]<br>친구 목록 섹션 타이틀</td>
            <td rowspan="2">1</td>
            <td>리스트 타이틀 배경 색상</td>
            <td>background-color</td>
            <td>#FFFFFF</td>
            <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
        </tr>
        <tr>
            <td>리스트 타이틀 배경 이미지</td>
            <td>-ios-background-image</td>
            <td>friendsBgSectiontitle.png</td>
        </tr>
        <tr>
            <td rowspan="2">2</td>
            <td>선 색상</td>
            <td>border-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>선 투명도</td>
            <td>border-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">3</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha 1.0;</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="16">[[TableViewCellStyle1-1-V4]]<br>친구 목록 셀</td>
            <td rowspan="2">4</td>
            <td>선 색상</td>
            <td>border-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>선 투명도</td>
            <td>border-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">5</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 선택 색상</td>
            <td>-ios-highlight-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 선택 투명도</td>
            <td>-ios-highlight-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">6</td>
            <td>리스트 배경 색상</td>
            <td>-ios-normal-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>리스트 배경 투명도</td>
            <td>-ios-normal-background-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
        <tr>
            <td>리스트 배경 선택 색상</td>
            <td>-ios-selected-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>리스트 배경 선택 투명도</td>
            <td>-ios-selected-background-alpha</td>
            <td>0.2</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">7</td>
            <td>새로운 친구 배경 색상</td>
            <td>-ios-newcomer-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>새로운 친구 배경 투명도</td>
            <td>-ios-newcomer-background-alpha</td>
            <td>0.7</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">8</td>
            <td>상태메세지 배경 이미지</td>
            <td>-ios-status-message-background-image</td>
            <td>friendsBgState.png</td>
            <td></td>
        </tr>
        <tr>
            <td>상태메세지 텍스트 색상</td>
            <td>-ios-status-message-text-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>상태메세지 텍스트 투명도</td>
            <td>-ios-status-message-text-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td>상태메세지 텍스트 위치</td>
            <td>-ios-status-message-text-edgeinsets</td>
            <td>0px 14px 0px 10px;</td>
            <td>top, left, bottom, right</td>
        </tr>
    </tbody>
</table>


### 친구&찾기 리스트
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="3">[[FriendBubbleStyle1-V4]]<br>친구 탭 플로팅 버튼</td>
            <td rowspan="3">1</td>
            <td>플로팅 버튼 배경</td>
            <td>-ios-background-image</td>
            <td>floatBgImage.png</td>
            <td>채팅/친구 플로팅 동일</td>
        </tr>
        <tr>
            <td>친구추가 이미지</td>
            <td>-ios-image</td>
            <td>floatBtnFriends.png</td>
            <td></td>
        </tr>
        <tr>
            <td>닫기 이미지</td>
            <td>-ios-close-image</td>
            <td>floatBtnClose.png</td>
            <td>채팅/친구 플로팅 동일</td>
        </tr>
        <tr>
            <td rowspan="2">[[BackgroundStyle3-V4|BackgroundStyle#backgroundstyle3-v4]]<br>배경 이미지</td>
            <td rowspan="2">2</td>
            <td>배경 색상</td>
            <td>background-color</td>
            <td>#FFDEDE</td>
            <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
        </tr>
        <tr>
            <td>배경 이미지</td>
            <td>-ios-background-image</td>
            <td>friendsBgImage.png</td>
        </tr>
    </tbody>
</table>


### 채팅 리스트
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="16">[[TableViewCellStyle2-V4]]<br>채팅 목록 셀 스타일</td>
            <td rowspan="2">1</td>
            <td>선 색상</td>
            <td>border-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>선 투명도</td>
            <td>border-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">2</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha 1.0;</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 선택 색상</td>
            <td>-ios-highlight-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 선택 투명도</td>
            <td>-ios-highlight-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">3</td>
            <td>상세 텍스트 색상</td>
            <td>-iso-detail-text-color</td>
            <td>#000000</td>
            <td rowspan="4">최근 대화</td>
        </tr>
        <tr>
            <td>상세 텍스트 투명도</td>
            <td>-ios-detail-text-alpha 0.5;</td>
            <td>0.3</td>
        </tr>
        <tr>
            <td>상세 텍스트 선택 색상</td>
            <td>-ios-detail-highlight-text-color</td>
            <td>#000000</td>
        </tr>
        <tr>
            <td>상세 텍스트 선택 투명도</td>
            <td>-ios-detail-highlight-text-alpha</td>
            <td>0.5</td>
        </tr>
        <tr>
            <td rowspan="2">4</td>
            <td>시간 텍스트 색상</td>
            <td>-ios-time-text-color</td>
            <td>#FFA3A3</td>
            <td></td>
        </tr>
        <tr>
            <td>시간 텍스트 투명도</td>
            <td>-ios-time-text-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">5</td>
            <td>리스트 배경 색상</td>
            <td>-ios-normal-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>리스트 배경 투명도</td>
            <td>-iso-normal-background-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
        <tr>
            <td>리스트 배경 선택 색상</td>
            <td>-ios-selected-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>리스트 배경 선택 투명도</td>
            <td>-ios-selected-background-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="3">[[ChatBubbleStyle1-V4]]<br>채팅 탭 플로팅 메뉴</td>
            <td rowspan="3">6</td>
            <td>플로팅 버튼 배경</td>
            <td>-ios-background-image</td>
            <td>floatBgImage.png</td>
            <td>채팅/친구 플로팅 동일</td>
        </tr>
        <tr>
            <td>채팅시작 이미지</td>
            <td>-ios-image</td>
            <td>floatBtnChats.png</td>
            <td></td>
        </tr>
        <tr>
            <td>닫기 이미지</td>
            <td>-ios-close-image</td>
            <td>floatBtnClose.png</td>
            <td>채팅/친구 플로팅 동일</td>
        </tr>
        <tr>
            <td rowspan="2">[[BackgroundStyle4-V4|BackgroundStyle#backgroundstyle4-v4]]<br>배경 이미지</td>
            <td rowspan="2">7</td>
            <td>배경 색상</td>
            <td>background-color</td>
            <td>#FFDEDE</td>
            <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
        </tr>
        <tr>
            <td>배경 이미지</td>
            <td>-ios-background-image</td>
            <td>chatsBgImage.png</td>
        </tr>
    </tbody>
</table>


### 채팅방 - 입력 바 (스펙변경 7.0.0)
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="7">[[ChatInputBarStyle-V4]]</td>
            <td>1</td>
            <td>입력창 배경</td>
            <td>background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">2</td>
            <td>전송 버튼 배경 색상</td>
            <td>-ios-send-normal-background-color</td>
            <td>#FF7F7F</td>
            <td></td>
        </tr>
        <tr>
            <td>전송 버튼 선택 배경 색상</td>
            <td>-ios-send-highlighted-background-color</td>
            <td>#F7A4A4</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">3</td>
            <td>전송 버튼 아이콘 색상</td>
            <td>-ios-send-normal-foreground-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>전송 버튼 선택 아이콘 색상</td>
            <td>-ios-send-highlighted-foreground-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">4</td>
            <td>입력창 밖 옵션 버튼 색상</td>
            <td>-ios-image</td>
            <td>#F7A4A4</td>
            <td></td>
        </tr>
        <tr>
            <td>입력창 밖 옵션 버튼 선택 색상</td>
            <td>-ios-image</td>
            <td>#FBD2D2</td>
            <td></td>
        </tr>
    </tbody>
</table>


### 채팅방
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="10">[[ChatMessageCellStyle1-V4]]<br>말풍선 스타일 보낸 메세지 발신)</td>
            <td rowspan="2">1</td>
            <td>발신 배경 이미지</td>
            <td>-ios-background-image</td>
            <td>chatroomBgBubbleMe01.png, 16px 13px;</td>
            <td></td>
        </tr>
        <tr>
            <td>발신 선택 배경 이미지</td>
            <td>-ios-selected-background-image</td>
            <td>chatroomBgBubbleMe01Selected.png, 16px 13px;</td>
            <td>롱 프레스</td>
        </tr>
        <tr>
            <td rowspan="2">2</td>
            <td>발신 연속 배경 이미지</td>
            <td>-ios-group-background-image</td>
            <td>chatroomBgBubbleMe02.png, 16px 13px;</td>
            <td></td>
        </tr>
        <tr>
            <td>발신 연속 선택 배경 이미지</td>
            <td>-ios-group-selected-background-image</td>
            <td>chatroomBgBubbleMe02Selected.png, 16px 13px;</td>
            <td>롱 프레스</td>
        </tr>
        <tr>
            <td rowspan="3">3</td>
            <td>발신 텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#FFFFFF;</td>
            <td></td>
        </tr>
        <tr>
            <td>발신 텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td>발신 텍스트 선택 색상</td>
            <td>-ios-selected-text-color</td>
            <td>#252525</td>
            <td></td>
        </tr>
        <tr>
            <td>5</td>
            <td>발신 읽음 숫자 색상</td>
            <td>-ios-unread-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">6</td>
            <td>발신 텍스트 위치</td>
            <td>-ios-title-edgeinsets</td>
            <td>8px 11px 6px 14px</td>
            <td>top, left, bottom, right</td>
        </tr>
        <tr>
            <td>발신 연속 텍스트 위치</td>
            <td>-ios-group-title-edgeinsets</td>
            <td>8px 11px 6px 14px</td>
            <td>top, left, bottom, right</td>
        </tr>
        <tr>
            <td rowspan="10">[[ChatMessageCellStyle2-V4]]<br>말풍선 스타일 받은 메세지 (수신)</td>
            <td rowspan="2">7</td>
            <td>수신 배경 이미지</td>
            <td>-ios-background-image</td>
            <td>chatroomBgBubbleRecieved01.png, 16px 15px</td>
            <td></td>
        </tr>
        <tr>
            <td>수신 선택 배경 이미지</td>
            <td>-ios-selected-background-image</td>
            <td>chatroomBgBubbleRecieved01Selected.png, 16px 15px;</td>
            <td>롱 프레스</td>
        </tr>
        <tr>
            <td rowspan="2">8</td>
            <td>수신 연속 배경 이미지</td>
            <td>-ios-group-background-image</td>
            <td>chatroomBgBubbleRecieved02.png, 16px 13px</td>
            <td></td>
        </tr>
        <tr>
            <td>수신 연속 선택 배경 이미지</td>
            <td>-ios-group-selected-background-image</td>
            <td>chatroomBgBubbleRecieved01Selected.png, 16px 13px</td>
            <td>롱 프레스</td>
        </tr>
        <tr>
            <td rowspan="3">9</td>
            <td>수신 텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>수신 텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td>수신 텍스트 선택 색상</td>
            <td>-ios-selected-text-color</td>
            <td>#252525</td>
            <td></td>
        </tr>
        <tr>
            <td>11</td>
            <td>수신 읽음 숫자 색상</td>
            <td>-ios-unread-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">12</td>
            <td>수신 텍스트 위치</td>
            <td>-ios-title-edgeinsets</td>
            <td>9px 14px 7px 11px</td>
            <td>top, left, bottom, right</td>
        </tr>
        <tr>
            <td>수신 연속 텍스트 위치</td>
            <td>-ios-group-title-edgeinsets</td>
            <td>7px 14px 6px 11px</td>
            <td>top, left, bottom, right</td>
        </tr>
        <tr>
            <td rowspan="2">[[BackgroundStyle5-V4|BackgroundStyle#backgroundstyle5-v4]]<br>배경 이미지</td>
            <td rowspan="2">13</td>
            <td>배경 색상</td>
            <td>background-color</td>
            <td>#FFDEDE</td>
            <td rowspan="2">두가지 모두 사용 하면 이미지만 사 용</td>
        </tr>
        <tr>
            <td>배경 이미지</td>
            <td>-ios-background-image</td>
            <td>chatroomBgImage.png, 0px 0px</td>
        </tr>
    </tbody>
</table>


### 더보기
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="10">[[MoreCellStyle1-V4]]<br>더보기 리스트</td>
            <td rowspan="2">1</td>
            <td>선 색상</td>
            <td>border-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>선 투명도</td>
            <td>border-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">2</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td rowspan="2">아이콘 색상 틴트</td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.85</td>
        </tr>
        <tr>
            <td rowspan="2">3</td>
            <td>상세 텍스트 색상</td>
            <td>-ios-description-text-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>상세 텍스트 투명도</td>
            <td>-ios-description-text-alpha</td>
            <td>0.5</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">4</td>
            <td>콘텐츠 박스 색상</td>
            <td>-ios-normal-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>콘텐츠 박스 투명도</td>
            <td>-ios-normal-background-alpha</td>
            <td>0.2</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">5</td>
            <td>콘텐츠 박스 선택 색상</td>
            <td>-ios-selected-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>콘텐츠 박스 선택 투명도</td>
            <td>-ios-selected-background-alpha</td>
            <td>0.5</td>
            <td></td>
        </tr>
    </tbody>
</table>


### 채널 탭
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="16">[[ChannelCellStyle1-V4]]<br>채널 탭 스타일</td>
            <td rowspan="2">1</td>
            <td>배경 색상</td>
            <td>background-color</td>
            <td>#FCBABA</td>
            <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
        </tr>
        <tr>
            <td>배경 이미지</td>
            <td>-ios-background-image</td>
            <td>channelBgImage.png</td>
        </tr>
        <tr>
            <td rowspan="2">2</td>
            <td>선 색상</td>
            <td>border-color</td>
            <td>#252525</td>
            <td></td>
        </tr>
        <tr>
            <td>선 투명도</td>
            <td>border-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">3</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#252525</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td>선택 텍스트 색상</td>
            <td>-ios-highlight-text-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>선택 텍스트 투명도</td>
            <td>-ios-highlight-text-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">4</td>
            <td>배경 색상</td>
            <td>-ios-normal-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>배경 투명도</td>
            <td>-ios-normal-background-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td>선택 배경 색상</td>
            <td>-ios-selected-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>선택 배경 투명도</td>
            <td>-ios-selected-background-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">5</td>
            <td>더보기 텍스트 색상</td>
            <td>-ios-more-text-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>더보기 텍스트 투명도</td>
            <td>-ios-more-text-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">6</td>
            <td>더보기 배경 색상</td>
            <td>-ios-more-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>더보기 선택 배경 투명도</td>
            <td>-ios-more-text-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
    </tbody>
</table>


### 찾기 *글로벌
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="6">[[TableViewCellStyle4-1-V4]]<br>친구찾기 상단 탭</td>
            <td rowspan="2">1</td>
            <td>선 색상</td>
            <td>border-color</td>
            <td>FCBABA</td>
            <td></td>
        </tr>
        <tr>
            <td>선 색상 투명도</td>
            <td>border-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="4">2</td>
            <td>탭 배경 색상</td>
            <td>-ios-normal-background-color:</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>탭 배경 투명도</td>
            <td>-ios-normal-background-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
        <tr>
            <td>탭 선택 배경 색상</td>
            <td>-ios-selected-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td>탭 선택 배경 투명도</td>
            <td>-ios-selected-background-alpha</td>
            <td>0.3</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">[[RecommendeesFriendsHeaderButt onBarIconStyle1-V4]]<br>찾기 상단 탭 이미지</td>
            <td>3</td>
            <td>찾기 아이콘</td>
            <td>-ios-idsearch-icon-image</td>
            <td>findIcoID.png</td>
            <td></td>
        </tr>
        <tr>
            <td>4</td>
            <td>QR코드 아이콘</td>
            <td>-ios-qrcode-icon-image</td>
            <td>findIcoQr.png</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="6">[[ButtonStyle6-V4|ButtonStyle#buttonstyle6-v4]]<br>친구 추가 버튼</td>
            <td rowspan="6">5</td>
            <td>버튼 배경 이미지</td>
            <td>-ios-background-image</td>
            <td>findBtnBg.png</td>
            <td></td>
        </tr>
        <tr>
            <td>버튼 아이콘</td>
            <td>-ios-image</td>
            <td>findIcoAdd.png</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#F66C6C</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 위치</td>
            <td>-ios-title-edgeinsets:</td>
            <td>1px 1px 1px 1px;</td>
            <td>top, left, bottom, right</td>
        </tr>
        <tr>
            <td>배경 위치</td>
            <td>-ios-background-edgeinsets:</td>
            <td>5px 5px 5px 5px</td>
            <td>top, left, bottom, right</td>
        </tr>
        <tr>
            <td rowspan="2">[[BackgroundStyle6-V4|BackgroundStyle#backgroundstyle6-v4]]<br>배경이미지</td>
            <td rowspan="2">6</td>
            <td>배경 색상</td>
            <td>background-color</td>
            <td>#FFDEDE</td>
            <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
        </tr>
        <tr>
            <td>배경 이미지</td>
            <td>-ios-background-image</td>
            <td>findBgImage.png</td>
        </tr>
    </tbody>
</table>


### 메세지 알림 바 > 새 메세지 알림
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td>[[MessageNotificationBarBackgroundStyle1-V4]]<br>배경 색상</td>
            <td>1</td>
            <td>새 메세지 배너 배경 색상</td>
            <td>background-color</td>
            <td>#FFDEDE</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">[[MessageNotificationBarNameLabelStyle1-V4]]<br>이름 텍스트 색상</td>
            <td rowspan="2">2</td>
            <td>이름 텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>이름 텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">[[MessageNotificationBarMessageLabelStyle1-V4]]<br>내용 텍스트 색상</td>
            <td rowspan="2">3</td>
            <td>내용 텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>내용 텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
    </tbody>
</table>


### 메세지 알림 바 > 간편전달 완료 배너
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td>[[SimpleMessageNotificationBarBack groundStyle1-V4]]<br>배경 색상</td>
            <td>1</td>
            <td>배너 배경 색상</td>
            <td>background-color</td>
            <td>#ffffff</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">[[SimpleMessageNotificationBarNam eLabelStyle1-V4]]<br>이름 텍스트 색상</td>
            <td rowspan="2">2</td>
            <td>이름 텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>이름 텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.85</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">[[SimpleMessageNotificationBarMess ageLabelStyle1-V4]]<br>내용 텍스트 색상</td>
            <td rowspan="2">3</td>
            <td>내용 텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>내용 텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.7</td>
            <td></td>
        </tr>
    </tbody>
</table>


### 잠금화면
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="2">[[PasscodeBackgroundStyle1-V4]]<br>배경 이미지</td>
            <td rowspan="2">1</td>
            <td>배경 색상</td>
            <td>background-color</td>
            <td>#FFEB00</td>
            <td rowspan="2">두가지 모두 사용하면 이미지만 사용</td>
        </tr>
        <tr>
            <td>배경 이미지</td>
            <td>-ios-background-image</td>
            <td>passlockBgImage.png</td>
        </tr>
        <tr>
            <td rowspan="5">[[PasscodeTitleLabelStyle1-V4]]<br>타이틀 텍스트</td>
            <td rowspan="5">2</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#D47B82</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 그림자 위치</td>
            <td>-ios-text-shadow-offset</td>
            <td>0px 0px</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 그림자 색상</td>
            <td>-ios-text-shadow-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 그림자 투명도</td>
            <td>-ios-text-shadow-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="5">[[PasscodeDescLabelStyle1-V4]]<br>내용 텍스트</td>
            <td rowspan="5">3</td>
            <td>텍스트 색상</td>
            <td>-ios-text-color</td>
            <td>#D47B82</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 투명도</td>
            <td>-ios-text-alpha</td>
            <td>0.8</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 그림자 위치</td>
            <td>-ios-text-shadow-offset</td>
            <td>0px 0px</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 그림자 색상</td>
            <td>-ios-text-shadow-color</td>
            <td>#000000</td>
            <td></td>
        </tr>
        <tr>
            <td>텍스트 그림자 투명도</td>
            <td>-ios-text-shadow-alpha</td>
            <td>0.0</td>
            <td></td>
        </tr>
    </tbody>
</table>


### 잠금화면 > 이미지&키패드
<table>
    <thead>
        <tr>
            <th>스타일명</th>
            <th colspan="2">설명</th>
            <th>요소</th>
            <th>리소스명</th>
            <th>비고</th>
        </tr>
    </thead>
	<tbody>
        <tr>
            <td rowspan="15">[[PasscodeBulletAndKeypadStyle1-V4]]<br>비밀번호 이미지 키패드</td>
            <td rowspan="5">1</td>
            <td rowspan="5">입력됨</td>
            <td>-ios-bullet-first-image</td>
            <td>passlockIcoImage01Selected.png</td>
            <td>일괄적용</td>
        </tr>
        <tr>
            <td>-ios-bullet-first-image</td>
            <td>passlockIcoImage01Selected.png</td>
            <td rowspan="4">개별 적용</td>
        </tr>
        <tr>
            <td>-ios-bullet-second-image</td>
            <td>passlockIcoImage02Selected.png</td>
        </tr>
        <tr>
            <td>-ios-bullet-third-image</td>
            <td>passlockIcoImage03Selected.png</td>
        </tr>
        <tr>
            <td>-ios-bullet-fourth-image</td>
            <td>passlockIcoImage04Selected.png</td>
        </tr>
        <tr>
            <td rowspan="5">2</td>
            <td rowspan="5">미입력</td>
            <td>-ios-bullet-first-normal-image</td>
            <td>passlockIcoImage01.png</td>
            <td>일괄적용</td>
        </tr>
        <tr>
            <td>-ios-bullet-first-normal-image</td>
            <td>passlockIcoImage01.png</td>
            <td rowspan="4">개별 적용</td>
        </tr>
        <tr>
            <td>-ios-bullet-second-normal-image</td>
            <td>passlockIcoImage02.png</td>
        </tr>
        <tr>
            <td>-ios-bullet-third-normal-image</td>
            <td>passlockIcoImage03.png</td>
        </tr>
        <tr>
            <td>-ios-bullet-fourth-normal-image</td>
            <td>passlockIcoImage04.png</td>
        </tr>
        <tr>
            <td>3</td>
            <td>키패드 배경 색상</td>
            <td>-ios-keypad-background-color</td>
            <td>#FFFFFF</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan="2">4</td>
            <td>숫자 색상</td>
            <td>-ios-keypad-text-normal-color</td>
            <td>#D47B82</td>
            <td></td>
        </tr>
        <tr>
            <td>키패드 숫자 투명도</td>
            <td>-ios-keypad-text-normal-alpha</td>
            <td>1.0</td>
            <td></td>
        </tr>
        <tr>
            <td>5</td>
            <td>삭제버튼</td>
            <td>-ios-keypad—delete-normal-image</td>
            <td>passlockIcoDelete.png</td>
            <td>선택프레스 36pt * 36pt</td>
        </tr>
        <tr>
            <td>6</td>
            <td>선택 배경 이미지</td>
            <td>-ios-keypad-number-highlight-image</td>
            <td>passlockBgKeypadSelected.png</td>
            <td>선택프레스 66pt * 66pt</td>
        </tr>
    </tbody>
</table>


## STEP3 리소스 수정
### 1) 테마명 변경하기
`KakaoTalk.css` 파일의 최상단에 있는 `ManifestStyle`의 요소에 테마이름, 테마 버전, 테마 URL, 제작자 이름 등 붉은색으로 표시된 부분을 자신이 제작한  테마에 맞게 수정하시면 됩니다.  
해당 요소는 카카오톡 앱의 ‘더보기>설정>테마 설정’ 화면에 그대로 표시됩니다.

``` css
ManifestStyle 
{
    -kakaotalk-theme-id: url(‘com.kakao.talk.apeach’);
    -kakaotalk-theme-name: url('Apeach');
    -kakaotalk-theme-version: url(‘7.0.0’);
    -kakaotalk-theme-url: url('http://www.kakao.com');
    -kakaotalk-author-name: url('Kakao Corp.');
}
```
참조. [STEP2 변경가능 리소스>테마정보](#테마정보)

### 2) 이미지 수정하기

상단의 변경 가능한 리소스를 참조하셔서, 변경하고자 하는 이미지를 동일한 파일명으로 교체하실 수 있습니다.  
css에 좌표를 기술할 때는 3gs크기 기준으로 기술하며, 고정으로 표시된 이미지는 사이즈 변경이 불가 합니다.  
<ol type="A">
    <li>좌표를 가로, 세로 모두 지정한 경우 : 해당 경우는 말풍선에만 해당하며, 말풍선 안에 들어가는 컨텐츠의 양에 따라서 상하좌우로 늘어납니다.</li>
    <li>좌표를 한쪽만 지정한 경우 : 보통 가로사이즈만 수치를 입력하며 세로사이즈를 0으로 입력하면 고정되므로, 이미지가 가로로만 늘어납니다.</li>
</ol>

### 3) 사파리에서 설치
1. 테마 수정이 완료되면 **CSS 파일과 이미지 폴더를 ZIP 파일로 압축**합니다. 
2. **ZIP 파일의 확장자를 ktheme**로 변경합니다. (`테마명.ktheme`) 
3. 압축된 테마 파일을 외부에서 다운로드 할 수 있는 곳에 업로드 합니다. 
4. 업로드한 URL을 사파리 주소창에 입력 or 링크를 선택하시면 **<카카오톡으로 열기> 버튼**이 활성화 됩니다.
5. **<카카오톡으로 열기>** 를 선택하시면 테마가 설치됩니다.