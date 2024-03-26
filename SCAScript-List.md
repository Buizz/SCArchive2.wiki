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

## sca_overlay_stop
오버레이를 종료합니다.
```lua
function sca_overlay_stop(

)
```
sca_add_brush

# Button
## sca_create_button
설명
```lua
function sca_create_button(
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



		

sca_create_button_with_image	

sca_add_button		
	

sca_get_button		

sca_remove_button		

Event
sca_on_button_click	key
	클릭된 버튼의 이름
버튼 클릭시 호출되는 함수. 선언하면 자동으로 호출됩니다.


Image
sca_add_image		

sca_create_image		

sca_get_image		

sca_remove_image		


Text
sca_add_text		

sca_create_text		

sca_get_text		

sca_remove_text		


Window
sca_add_window		

sca_create_window		

sca_get_window		

sca_remove_window		























d