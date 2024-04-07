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
    table table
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
버튼을 생성합니다.
```lua
function sca_create_button(
    string label,
    table options
    {
        float x=10
        float y=10
        float width=100
        float height=20
        string layer="UI"
        string border="LeftTop"
        string borderbrush="buttonborder"
        string defaultbrush="buttonbackground"
        string hoverbrush="buttonhover"
        string clickbrush="buttonclick"
        string disablebrush="buttondisable"
        string textbrush="textcolor"
        string defaultimage="blank"
        string hoverimage="blank"
        string clickimage="blank"
        string disableimage="blank"
        bool isusebrush=true
        bool isvisibility=true
        bool isenable=true
        string text=""
        string tooltip=""
    }
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

<code>options</code>   
컨트롤의 속성입니다.
| 키 | 값 |
|---|---|
| text | 버튼에 적혀있는 텍스트입니다. |
| tooltip | 버튼에 마우스에 가져 갔을 때 나오는 텍스트입니다. |
| textbrush | 텍스트의 브러시입니다. |
| x | 생성될 x위치입니다. |
| y | 생성될 Y위치입니다. |
| width | 가로 크기입니다. |
| height | 세로 크기입니다. |
| layer | [Tile,UI] |
| border | [LeftTop, RightTop, LeftBottom, RightBottom, Center, Mouse, Map] |
| borderbrush | 외곽선 브러시입니다. |
| defaultbrush | 기본 브러시입니다. |
| hoverbrush | 마우스가 있을 때의 브러시입니다. |
| clickbrush | 클릭 했을 때의 브러시입니다. |
| disablebrush | 비활성화 되었을 때의 브러시입니다. |
| defaultimage | 기본 이미지입니다. |
| hoverimage | 마우스가 있을 때의 이미지입니다. |
| clickimage | 클릭 했을 때의 이미지입니다. |
| disableimage | 비활성화 되었을 때의 이미지입니다. |
| isusebrush | 이미지를 사용해 그릴지 브러시를 사용해 그릴지 설정합니다. |
| isvisibility | 컨트롤이 보일지 결정합니다. |
| isenable | 컨트롤을 활성화 할지 선택합니다. |

## sca_add_button
버튼을 화면에 넣습니다.
```lua
function sca_add_button(
    button inGameButton
)
```
<code>inGameButton</code>   
넣을 버튼입니다. sca_create_button로 생성된 버튼을 넣으면 됩니다.

## sca_get_button
화면에서 버튼을 찾아서 반환합니다.
```lua
function sca_get_button(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

## sca_remove_button
화면에서 버튼을 제거합니다.
```lua
function sca_remove_button(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

# Window
| 키 | 값 |
|---|---|
| textlabels | textlabel이 들어 있는 table입니다. |
| images | image가 들어 있는 table입니다. |
| buttons | button가 들어 있는 table입니다. |

## sca_create_window
창을 생성하여 반환합니다. 여려가지 컨트롤러들을 담을 수 있고,
드래그로 이동 할 수 있습니다.
```lua
function sca_create_window(
    string label,
    table options
    {
        float x=10
        float y=10
        float width=100
        float height=100
        string layer="UI"
        string border="LeftTop"
        string borderbrush="windowborder"
        string fillbrush="windowbackground"
        bool isfix=false
        bool isvisibility=true
        bool isenable=true
    }
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

<code>options</code>   
컨트롤의 속성입니다.
| 키 | 값 |
|---|---|
| x | 생성될 x위치입니다. |
| y | 생성될 Y위치입니다. |
| width | 가로 크기입니다. |
| height | 세로 크기입니다. |
| layer | [Tile,UI] |
| border | [LeftTop, RightTop, LeftBottom, RightBottom, Center, Mouse, Map] |
| borderbrush | 외곽선 브러시입니다. |
| fillbrush | 배경 브러시입니다. |
| isfix | 드래그로 이동 할 수 있을지 결정합니다. |
| isvisibility | 컨트롤이 보일지 결정합니다. |
| isenable | 컨트롤을 활성화 할지 선택합니다. |

## sca_add_window
창을 화면에 넣습니다.
```lua
function sca_add_window(
    window inGameWindow
)
```
<code>inGameWindow</code>   
넣을 입니다. sca_create_window로 생성된 창을 넣으면 됩니다.

## sca_get_window
화면에서 창을 찾아서 반환합니다.
```lua
function sca_get_window(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

## sca_remove_window
화면에서 창을 제거합니다.
```lua
function sca_remove_window(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

# Image
## sca_create_image
이미지를 생성합니다.
```lua
function sca_create_image(
    string label,
    table options
    {
        float x=10
        float y=10
        string layer="UI"
        string border="LeftTop"
        string image="blank"
        bool isvisibility=true
        bool isenable=true
    }
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

<code>options</code>   
컨트롤의 속성입니다.
| 키 | 값 |
|---|---|
| x | 생성될 x위치입니다. |
| y | 생성될 Y위치입니다. |
| layer | [Tile,UI] |
| border | [LeftTop, RightTop, LeftBottom, RightBottom, Center, Mouse, Map] |
| image| 표시할 이미지 입니다. |
| isvisibility | 컨트롤이 보일지 결정합니다. |
| isenable | 컨트롤을 활성화 할지 선택합니다. |

## sca_add_image
이미지를 화면에 넣습니다.
```lua
function sca_add_image(
    image inGameImage
)
```
<code>inGameImage</code>   
넣을 이미지입니다. sca_create_image로 생성된 이미지를 넣으면 됩니다.

## sca_get_image
화면에서 텍를 찾아서 반환합니다.
```lua
function sca_get_image(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

## sca_remove_image
화면에서 이미지를 제거합니다.
```lua
function sca_remove_image(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

# TextLabel
## sca_create_textlabel
이미지를 생성합니다.
```lua
function sca_create_textlabel(
    string label,
    table options
    {
        float x=10
        float y=10
        string layer="UI"
        string border="LeftTop"
        string text="Text"
        float maxwidth="Text"
        bool wrap=false
        float size=12
        string forecolor="textcolor"
        string backcolor="textback"
        string font="consolas"
        bool isvisibility=true
        bool isenable=true
    }
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

<code>options</code>   
컨트롤의 속성입니다.
| 키 | 값 |
|---|---|
| x | 생성될 x위치입니다. |
| y | 생성될 Y위치입니다. |
| layer | [Tile,UI] |
| border | [LeftTop, RightTop, LeftBottom, RightBottom, Center, Mouse, Map] |
| text | 표시할 텍스트 입니다. |
| size | 글자의 크기입니다. |
| maxwidth | 박스의 최대 길이입니다. |
| wrap | 텍스트 줄 넘김 여부입니다. |
| forecolor | 글자색 입니다. |
| backcolor | 글자의 배경색 입니다. |
| font| 폰트입니다. |
| isvisibility | 컨트롤이 보일지 결정합니다. |
| isenable | 컨트롤을 활성화 할지 선택합니다. |

## sca_add_textlabel
텍스트를 화면에 넣습니다.
```lua
function sca_add_textlabel(
    text inGameText
)
```
<code>inGameText</code>   
넣을 텍스트 입니다. sca_create_textlabel로 생성된 텍스트를 넣으면 됩니다.

## sca_get_textlabel
화면에서 텍스트를 찾아서 반환합니다.
```lua
function sca_get_textlabel(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

## sca_remove_textlabel
화면에서 텍스트를 제거합니다.
```lua
function sca_remove_textlabel(
    string label
)
```
<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

