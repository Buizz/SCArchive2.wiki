# Save&Load
## sca_save
SCA서버에 데이터를 저장합니다.
```lua
function sca_save(
    int slot,
    table data
)
```
<code>slot</code>   
저장할 슬롯입니다.

<code>data</code>   
data[key] = data:index의 형태로 저장할 값을 넘겨줍니다.
서버에 등록되지 않은 key로도 저장됩니다.
<code>local data= {}
data["SaveTag"] = "1234:0"
sca_save(0, data)</code>

## sca_load
SCA서버에서 데이터를 읽어옵니다.
```lua
function sca_load(
    int slot,
    table loadtags,
    return table
)
```
<code>slot</code>   
읽어올 슬롯입니다.

<code>loadtags</code>   
loadtags[i] = key의 형태로 저장할 값을 넘겨줍니다.
서버에 등록되지 않은 key는 읽어 올 수 없습니다.
<code>
local data= {}
data[0] = "SaveTag"
local loadtable = sca_load(0, data)
if loadtable["success"] == "true" then
	valuetextbox.text = loadtable["SaveTag"]
end
</code>

<code>return</code>   
return[key] = data 형태로 반환합니다.
배열의 경우 return[key][i]형태로 접근가능합니다.
성공할 경우 loadtable["success"]에 "true"값이 넘어옵니다.


## sca_global_load
SCA 글로벌 데이터를 로드합니다.
```lua
function sca_global_load(
    return table
)
```
<code>return</code>   
return[key] = data 형태로 반환합니다.
배열의 경우 return[key][i]형태로 접근가능합니다.

## sca_time_load
SCA 서버의 시간을 가져옵니다.
```lua
function sca_time_load(
)
```

## sca_load_from_scaid
SCA서버에서 특정 유저의 데이터를 읽어옵니다.
```lua
function sca_load_from_scaid(
    uint scaid,
    int slot,
    table loadtags,
    return table
)
```
<code>scaid</code>   
불러올 유저의 scaid입니다.

<code>slot</code>   
읽어올 슬롯입니다.

<code>loadtags</code>   
datakey[i] = key의 형태로 저장할 값을 넘겨줍니다.
서버에 등록되지 않은 key는 읽어 올 수 없습니다.

<code>return</code>   
return[key] = data 형태로 반환합니다.
배열의 경우 return[key][i]형태로 접근가능합니다.

## sca_get_scoreboard
SCA 순위표를 가져옵니다.
```lua
function sca_get_scoreboard(
    table loadtags,
    int start,
    int end,
    return table
)
```
<code>loadtags</code>   
읽어 올 tag를 설정합니다.   
datakey[i] = key의 형태입니다.

<code>start</code>   
첫 순위입니다.

<code>end</code>   
마지막 순위입니다.

<code>return</code>   
return[key] = data 형태로 반환합니다.
배열의 경우 return[key][i]형태로 접근가능합니다.

## sca_search_user
SCA 순위표를 가져옵니다.
```lua
function sca_search_user(
    table loadtags,
    string searchtag,
    int min,
    int max
)
```
<code>loadtags</code>   
읽어 올 tag를 설정합니다.   
loadtags[i] = key의 형태입니다.

<code>searchtag</code>   
검색할 기준의 값입니다.

<code>min</code>   
최소 값입니다.

<code>max</code>   
최대 값입니다.

## sca_ban
플레이 중인 현재 유저를 Ban합니다.
```lua
function sca_ban(

)
```
