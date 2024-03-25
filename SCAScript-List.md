

기본
sca_logprint(logtext)
Logtext : 로그
sca프로그램에 적힐 로그

sys_returnval	funcnum	returnindex	table
	로그 출력용 함수 번호	반환될 때 찾아 가기 	넘길 값입니다.
	참고용이므로 아무값 가능	위한 인덱스 입니다.
값을 반환하는 함수. 맵에서 호출시 자동으로 사용되며 함수 내부에 사용도 가능.
	• 반환 조건
	배열, 문자열, 숫자를 반환할 수 있으며 반환 값은 10개를 넘길 수 없습니다.
	배열안에 배열이 들어가는 이중 배열 구조는 반환 할 수 없습니다.


sca_onStartScript	
	
Sca가 첫 연결될때 자동 호출되는 함수


오버레이
sca_overlayStart	
	
오버레이를 시작하기 위해 실행해야 합니다.

sca_overlayStop	
	
오버레이를 종료합니다.

Button

sca_CreateButton		


sca_AddButton		

sca_CreateButtonWithImage		

sca_GetButton		

sca_RemoveButton		

Event
sca_onButtonClick	key
	클릭된 버튼의 이름
버튼 클릭시 호출되는 함수. 선언하면 자동으로 호출됩니다.


Image
sca_AddImage		

sca_CreateImage		

sca_GetImage		

sca_RemoveImage		


Text
sca_AddText		

sca_CreateText		

sca_GetText		

sca_RemoveText		


Window
sca_AddWindow		

sca_CreateWindow		

sca_GetWindow		

sca_RemoveWindow		





세이브 로드
sca_Save	slot	data
	저장할 slot	저장할 데이터. luatable형태로 key와 값을 이어준다
데이터를 저장한다.

sca_Load	slot	datakey
	불러올 slot	불러올 데이터. luatable형태로 key값을 넘겨준다.
데이터를 불러온다. 공유화는 직접 해야한다.

sca_GlobaLload	index
	불러올 인덱스
글로벌 데이터를 불러온다

sca_TimeLoad	
시간을 불러온다

sca_GetScoreBoard	
순위표를 가져온다. 
return :  scaid list

sca_GetUserData	slot	scaid	
SCAID에 해당하는 유저의 데이터를 모두 가져온다.


근접 유저 관련
sca_GetRoomSCAID	
같이 플레이 하고 있는 유저들의 정보


사운드
sca_seplayer	soundname	mapX	mapY	radius
효과음을 재생한다.

sca_meplayer	soundname	mapX	mapY	radius
주목 효과음을 재생한다. BGM의 소리를 잠시 줄인다.

sca_bgsplayer	soundname	tag	playtype	volumn	mapX	mapY	radius
배경 사운드를 재생한다. BGM과 겹치지 않는다. 재생하던 음원은 유지된다.
종료하기 위해서는 tag값을 사용한다.

sca_bgscontrol	tag	playcontrol	volumn	mapX	mapY	radius
재생되고 있는 bgs를 제어한다.

sca_bgmplayer	soundname	playtype	volumn
BGM을 재생한다. 기존에 재생하던 음원은 종료된다.

sca_bgmcontrol	playcontrol	volumn
재생되고 있는 bgm을 제어한다.

*
playtype
단일 재생
반복 재생
*

*
playcontrol
일시정지
재개
처음부터
중지
*

외부파일 접근
sca_WriteFile	filename	Isencryption
	생성될 파일 이름	암호화 여부
파일 명에 특수문자 불가능. 내문서에 생성

sca_ReadFile	filename	Isencryption
	생성될 파일 이름	암호화 여부
파일 명에 특수문자 불가능. 내문서에 생성

소켓통신
특정 유저와 데이터를 통신한다.



















































d