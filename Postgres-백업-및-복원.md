### 꿀팁
* cmd로 수행하면 pgadmin으로 돌리는 것보다 속도가 더 빠르고, 진행 상황이 멈추지 않고 잘 보인다고 한다
* 소유자/권한 등은 복원 시 안하는게 좋다
* 버전/OS가 같다면 data 폴더를 통채로 옮기는게 빠르다(무려 커뮤니티에서 권장하는 방법, DBA들도 추천)

### Backup
* 이외 옵션은 --help를 통해 확인할 것
* 백업은 옵션만 잘 붙여주면 순서는 상관 없다
```cmd
pg_dump.exe
--verbose
--host=[IP]
--port=[PORT]
--format=c 
--file=[생성파일경로]
--dbname=[DB명]
--username=[사용자]
```

### Restore
* 이외 옵션은 --help를 통해 확인할 것
* 리스토어는 옵션 순서가 중요하다
* --file과 --dbname을 동시에 사용할 수 없다 왜냐? 여기서 --file 옵션은 백업과 동일하게 output 파일이기 때문...(충격)
* --format 옵션도 안쓴다 왜냐? 자동이기 때문...
* 백업 파일명이 반드시 제일 마지막에 나와야 한다.
* --no-privileges 및 --no-owner 옵션을 추가하여 귀찮은 상황을 방지하는 것이 좋다.
```cmd
pg_restore.exe
--verbose
--host=[IP]
--port=[PORT]
--dbname=[DB명]
--username=[사용자]
[백업파일명]
```