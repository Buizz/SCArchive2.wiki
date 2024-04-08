# 기본
## sca_is_sound_playing
key를 가진 사운드가 재생 중인지 확인합니다.
```lua
function sca_is_sound_playing(
    string key
)
```
<code>key</code>   
사운드의 key입니다.

## sca_is_sound_exist
key를 가진 사운드가 존재 중인지 확인합니다.
```lua
function sca_is_sound_exist(
    string key
)
```
<code>key</code>   
사운드의 key입니다.

## sca_set_script_volume
스크립트에서 출력하는 음량을 조절합니다.
```lua
function sca_set_script_volume(
    float volume
)
```
<code>volume</code>   
사운드 수치입니다. 0~1이 범위 입니다.

## sca_set_sound_volume
특정 사운드에서 출력하는 음량을 조절합니다.
```lua
function sca_set_sound_volume(
    string key,
    float volume
)
```
<code>key</code>   
사운드의 key입니다.

<code>volume</code>   
사운드 수치입니다. 0~1이 범위 입니다.

## sca_sound_stop
key를 가진 사운드를 중지합니다. 재생 시점이 초기화됩니다.
```lua
function sca_sound_stop(
    string key
)
```
<code>key</code>   
사운드의 key입니다.

## sca_sound_resume
key를 가진 사운드를 다시 재생합니다.
```lua
function sca_sound_resume(
    string key
)
```
<code>key</code>   
사운드의 key입니다.

## sca_sound_pause
key를 가진 사운드를 멈춥니다. 
```lua
function sca_sound_pause(
    string logtext
)
```
<code>key</code>   
사운드의 key입니다.

## sca_sound_fadein
key를 가진 서서히 킵니다.
```lua
function sca_sound_fadein(
    string key,
    int frame
)
```
<code>key</code>   
사운드의 key입니다.

<code>frame</code>   
재생까지 걸리는 프레임입니다.

## sca_sound_fadeout
key를 가진 서서히 끕니다.
```lua
function sca_sound_fadeout(
    string key,
    int frame
)
```
<code>key</code>   
사운드의 key입니다.

<code>frame</code>   
멈출 때까지 걸리는 프레임입니다.

## sca_soundplay
soundfile을 key로 재생합니다.
```lua
function sca_soundplay(
    string soundfile,
    string key,
    string type,
    float volume
)
```
<code>soundfile</code>   
사운드 파일 이름입니다.

<code>key</code>   
사운드의 key입니다.

<code>type</code>   
['se','me','bgs','bgm']

<code>volume</code>   
시작 음량 크기입니다.

## sca_soundplay_range
soundfile을 key로 재생합니다.
```lua
function sca_soundplay_range(
    string soundfile,
    string key,
    string type,
    float volume,
    table range
    {
        {
            float x,
            float y,
            float range
        },
       {
            float x,
            float y,
            float range
        },
        . . .
    }
)
```
<code>soundfile</code>   
사운드 파일 이름입니다.

<code>key</code>   
사운드의 key입니다.

<code>type</code>   
['se','me','bgs','bgm']

<code>volume</code>   
시작 음량 크기입니다.

<code>range</code>   
재생될 범위입니다. 여러개 설정 할 수 있습니다.

## sca_listenerpos
사운드를 듣는 위치를 설정합니다.
```lua
function sca_listenerpos(
    int x,
    int y
)
```
<code>x</code>   
X좌표입니다.

<code>y</code>   
Y좌표입니다.

## sca_get_rangetable
key를 가진 사운드의 rangetable을 가져옵니다.
```lua
function sca_get_rangetable(
    string key
    return table
)
```
<code>key</code>   
사운드의 key입니다.
