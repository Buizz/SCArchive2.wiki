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

## sca_log_error_print
SCA런처의 로그 창에 에러 텍스트를 출력합니다.
```lua
function sca_log_error_print(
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

## sca_get_room_SCAID
현재 플레이중인 플레이어들의 SCAID 리스트를 불러옵니다.
```lua
function sca_get_room_SCAID(
    return luatable
)
```

## sca_write_script_variable
유즈맵에서 저장된 변수를 씁니다.
```lua
function sca_write_script_variable(
    string key,
    uint value
)
```
<code>key</code>   
변수의 이름입니다.

<code>value</code>   
저장할 값입니다.

## sca_read_script_variable
유즈맵에 저장된 변수를 값을 읽습니다.
```lua
function sca_read_script_variable(
    string key
)
```
<code>key</code>   
변수의 이름입니다.
