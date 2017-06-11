# Spring Framework에서 Oracle 연동
## MAVEN, pom.xml에서 의존성 추가
- Oracle JDBC6 repository, dependency 추가만으로는 설정이 안되서 repository 추가
```
<repositories>
    <repository>
        <id>oracle</id>
        <name>ORACLE JDBC Repository</name>
        <url>http://maven.jahia.org/maven2</url>
    </repository>
</repositories>
```

- Oracle JDBC driver dependency
```
<dependency>
    <groupId>com.oracle</groupId>
    <artifactId>ojdbc6</artifactId>
    <version>12.1.0.2</version>
</dependency>
```

- JDBC for Spring dependency
```
<dependency>
   <groupId>org.springframework</groupId>
   <artifactId>spring-jdbc</artifactId>
   <version>${org.springframework-version}</version>
</dependency>
```

- Database Connection Pool dependency
```
<dependency>
    <groupId>commons-dbcp</groupId>
    <artifactId>commons-dbcp</artifactId>
    <version>1.4</version>
</dependency>
``` 

## root-context.xml에서 DB정보 입력
- 데이터베이스 연결
```
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
  <property name="driverClassName" value="oracle.jdbc.driver.OracleDriver"/> 
  <property name="url" value="jdbc:oracle:thin:@127.0.0.1:1521:xe" /> 
  <property name="username" value="xeuser"/> <property name="password" value="xeuser"/> 
</bean>
```

## web.xml에서 DataSource 참조 설정
- Context에서 선언된 DataSource를 Web에서 사용할 수 있도록 JNDI 또는 참조 설정
```
<resource-ref>
	<description>My SQL Resource</description> <!-- 리소스 설명 -->
	<res-ref-name>jdbc/myconn</res-ref-name> <!-- 리소스 이름(JNDI명) -->
	<res-type>javax.sql.DataSource</res-type> <!-- 리턴 Type -->
	<res-auth>Container</res-auth> <!-- 관리 계층 -->
</resource-ref>
```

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