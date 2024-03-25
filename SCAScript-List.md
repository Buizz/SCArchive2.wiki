# 기본
## sca_log_print
SCA런처의 로그 창에 특정 텍스트를 출력합니다.
```lua
function sca_log_print(
    string logtext
)
```
<code>logtext</code>   
입력할 텍스트입니다.

## sys_return_val
값을 맵으로 반환하는 함수입니다. 맵에서 Lua 함수를 호출 시 자동으로 사용됩니다.
수동으로 호출하여 값을 여러 개 넘기는 식의 이용이 가능합니다.
반환 테이블의 인덱스가 10개를 넘길 수 없으며 배열은 사용 가능하나 이중 배열은 사용 불가능합니다.
```lua
function sys_return_val(
    int funcnum,
    int returnindex,
    luatable table
)
```
<code>funcnum</code>   
로그 출력 용 함수 번호입니다.

<code>returnindex</code>   
반환 받을 때 사용하는 index값입니다

<code>table</code>   
값을 넘길 테이블입니다.

## sca_on_start_script
SCA가 첫 연결 시 무조건 호출되는 함수입니다.
초기화를 하실 때 사용하면 됩니다.
```lua
function sca_on_start_script(

)
```

# 오버레이
## sca_overlay_start
오버레이를 시작하기 위해 실행해야 합니다.
```lua
function sca_overlay_start(

)
```

## sca_overlayStop
오버레이를 종료합니다.
```lua
function sca_overlayStop(

)
```

# Button
## sca_CreateButton
설명
```lua
function sca_CreateButton(
    string label,
    float x,
    float y,
    float width,
    float height,
    string layer,
    string border,
    string borderbrush,
    string defaultbrush,
    string hoverbrush,
    string clickbrush
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

<code>x</code>   
생성될 X위치입니다.

<code>y</code>   
생성될 Y위치입니다.

<code>width</code>   
가로 크기입니다.

<code>height</code>   
세로 크기입니다.

<code>layer</code>   
Tile,UI의 값만 가능합니다.

<code>border</code>   
LeftTop, RightTop, LeftBottom, RightBottom, Center, Mouse, Map값만 가능합니다.

<code>borderbrush</code>   
외곽선 브러시입니다. 미리 추가된 브러시 Key를 입력해야 합니다.

<code>defaultbrush</code>   
기본 브러시입니다. 미리 추가된 브러시 Key를 입력해야 합니다.

<code>hoverbrush</code>   
마우스가 올라 갔을 때 브러시입니다. 미리 추가된 브러시 Key를 입력해야 합니다.

<code>clickbrush</code>   
클릭 되었을 때 브러시입니다. 미리 추가된 브러시 Key를 입력해야 합니다.



		

sca_CreateButtonWithImage	

sca_AddButton		
	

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