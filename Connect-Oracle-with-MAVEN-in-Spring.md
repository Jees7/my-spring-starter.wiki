# SQLPLUS 실행
## 계정 생성하고 권한 부여
- `SQL> create user [id] identified by [passwd]`
- `SQL> grant connect, resource to [id]`

## 명령 프롬프트창에서 생성된 계정으로 접속
- `cmd> sqlplus [id]/[passwd]`

## 기본적인 SQL 명령어
- `SQL> create table [table_name] ([column_name] [type]);` 테이블 생성
- `SQL> select * from tab;` 테이블 검색
- `SQL> insert into [table_name] ([column_name]...) values ([data]...);` 레코드 추가
- `SQL> select [column_name] from [table_name];` 레코드 검색
- `SQL> delete from [table_name] where name='[data]';` 레코드 삭제
- `SQL> update [table_name] set [column_name]='[data]' where [column_name]='[data]';` 데이터 변경
- `SQL> drop table [table_name];` 테이블 삭제