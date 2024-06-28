# 파일 입출력
## sca_write_file
로컬 저장 폴더에 파일을 씁니다. 내 문서의 SCArchive폴더에 저장됩니다.
```lua
function sca_write_file(
    string filename,
    table data,
    bool isencryption
)
```
<code>filename</code>   
파일 이름입니다. 특수문자는 들어 갈 수 없습니다.

<code>data</code>   
넣을 데이터 입니다.

<code>isencryption</code>   
암호화 여부입니다.

## sca_read_file
로컬 저 폴더의 파일을 읽습니다. 내 문서의 SCArchive폴더에 있는 파일을 읽습니다.
```lua
function sca_read_file(
    string filename,
    bool isencryption
)
```
<code>filename</code>   
파일 이름입니다. 특수문자는 들어 갈 수 없습니다.

<code>isencryption</code>   
암호화 여부입니다.
