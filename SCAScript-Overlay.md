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




# 공통
## sca_add_brush
브러시를 추가합니다.
```lua
function sca_add_brush(
    string key,
    int a,
    int r,
    int g,
    int b
)
```
<code>key</code>
브러시 이름입니다.

<code>a</code>
투명색(0 ~ 255)

<code>r</code>
빨강(0 ~ 255)

<code>g</code>
초록(0 ~ 255)

<code>b</code>
파랑(0 ~ 255)

## sca_add_object
컨트롤을 화면에 넣습니다.
```lua
function sca_add_object(
    window window,
    object control
)
```
<code>window</code>   
컨트롤을 넣을 window입니다. 최상위 화면에 추가할 꺼면 nil을 넣으면 됩니다.

<code>control</code>   
넣을 컨트롤입니다. sca_create로 생성된 컨트롤을 넣으면 됩니다.

## sca_get_object
화면에서 컨트롤을 찾아서 반환합니다.
```lua
function sca_get_object(
    window window,
    string label
)
```
<code>window</code>   
컨트롤을 찾을 window입니다. 최상위 화면에서 찾을꺼면 nil을 넣으면 됩니다.

<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.

## sca_remove_object
화면에서 컨트롤을 제거합니다.
```lua
function sca_remove_object(
    window window,
    string label
)
```
<code>window</code>   
컨트롤을 제거할 window입니다. 최상위 화면에 제거할 꺼면 nil을 넣으면 됩니다.

<code>label</code>   
컨트롤을 식별할 이름입니다. 여러 코드에 사용됩니다.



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
        float radius=10
        float stroke=3
        bool isusebrush=true
        bool isvisibility=true
        bool isenable=true
        string text=""
        string tooltip=""
        string on_click=""
        string on_mouse_move=""
        string on_mouse_down=""
        string on_mouse_up=""
        string on_drag_start=""
        string on_drag_move=""
        string on_drag_end=""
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

# Window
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
        float radius=2
        float stroke=3
        bool isfix=false
        bool isvisibility=true
        bool isenable=true
        string on_click=""
        string on_mouse_move=""
        string on_mouse_down=""
        string on_mouse_up=""
        string on_drag_start=""
        string on_drag_move=""
        string on_drag_end=""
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
        float width=100
        float height=20
        bool isfix=false
        bool isvisibility=true
        bool isenable=true
        string on_click=""
        string on_mouse_move=""
        string on_mouse_down=""
        string on_mouse_up=""
        string on_drag_start=""
        string on_drag_move=""
        string on_drag_end=""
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
        float maxwidth=2042
        bool wrap=false
        float size=12
        string forecolor="textcolor"
        string backcolor="textback"
        string font="consolas"
        bool isvisibility=true
        bool isenable=true
        string on_click=""
        string on_mouse_move=""
        string on_mouse_down=""
        string on_mouse_up=""
        string on_drag_start=""
        string on_drag_move=""
        string on_drag_end=""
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

# TextLabel
## sca_create_textbox
이미지를 생성합니다.
```lua
function sca_create_textbox(
    string label,
    table options
    {
        float x=10
        float y=10
        float width=100
        float height=20
        string layer="UI"
        string border="LeftTop"
        string text="Text"
        float maxwidth=2042
        bool wrap=false
        string borderbrush="textboxborder"
        string defaultbrush="textboxbackground"
        string hoverbrush="buttonhover"
        string clickbrush="buttonclick"
        string disablebrush="buttondisable"
        string textbrush="textboxtextcolor"
        float padding=4
        float radius=2
        float stroke=3
        string font="consolas"
        bool isvisibility=true
        bool isenable=true
        string on_click=""
        string on_mouse_move=""
        string on_mouse_down=""
        string on_mouse_up=""
        string on_drag_start=""
        string on_drag_move=""
        string on_drag_end=""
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
