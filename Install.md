# 도로명주소 업무 시스템 Backend 설치하기

이 문서는 도로명주소 업무 시스템 Backend를 설치하는 방법에 대한 내용을 기술함.

<br />
<br />
<br />










# 준비물

* JDK 1.8 이상
* Tomcat 10 이상 혹은 Servlet 5.0을 지원하는 WAS
* RDBMS(ORACLE, MariaDB 등)

Jersey 3가 Servlet 5.0만을 지원하므로, 이를 지원하는 WAS가 반드시 필요하다. 만약 해당 WAS가 Servlet 5.0을 지원하지 않을 경우 API 호출 시 `404` 오류가 출력된다.

RDBMS는 어느 것을 써도 크게 지장은 없겠으나, DBMS의 내장함수를 사용하므로 각 DBMS별로 SQL에 차이가 있을 수 있다.

이 문서에서는 `MariaDB`를 기준으로 기술한다.

<br />
<br />
<br />










# 설치

설치 과정은 아래와 같이 진행된다.

1. 데이터베이스 구축
2. CORS 설정
3. 소스 컴파일
4. 배포
5. 데이터베이스 properties 설정
6. 테스트

<br />
<br />





## 1. 데이터베이스 구축

데이터베이스를 구축한다. 대상 목록은 아래와 같다.

|       이름       |    구분    |            설명            |
| :--------------: | :--------: | :------------------------: |
|    `WORKLIST`    |  `TABLE`   |     업무 리스트 테이블     |
| `GET_STATISTICS` | `FUNCTION` | 통계 호출 사용자 정의 함수 |

DBMS에 따라서 `FUNCTION` 혹은 `PROCEDURE`가 될 수도 있다.

데이터베이스 구축 및 스키마는 해당 위키의 [Database Schema](https://github.com/RWB0104/api.itcode.dev-klid/wiki/Database-Schema)를 참조한다.

<br />





## 2. CORS 설정

도로명주소 업무 시스템은 Frontend와 Backend가 완전히 분리되어있는 구조다. 시스템 구조에 따라 도메인이 달라질 경우, CORS 설정을 따로 지정해야한다.

`main.java.global.module` 패키지의 `CorsFilter.java` 파일의 내용을 수정하여 특정 도메인은 CORS 설정을 해제하도록 구성한다.

현재 설정은 `itcode.dev`와 `localhost`만 허용하도록 설정되어있으며, `itcode.dev`로 설정된 부분을 원하는 도메인으로 변경하면 된다.

<br />





## 3. 소스 컴파일

소스를 컴파일한다.



### 원격 배포 작업 제거하기

개빌 편의 상 자동배포를 위한 설정이 존재한다. 서버 정보가 담긴 파일은 보안을 위해 Repository에 올라가지 않으므로, **그냥 컴파일 할 경우 오류가 발생**한다.

`build.gradle`에서 아래의 항목을 삭제하여 자동배포 코드를 제거한다.

* `plugins`의 `id 'org.hidetake.ssh' version '2.10.1'` 삭제
* `remotes` 삭제
* `task deploy(dependsOn: ':war')` 삭제

해당 코드를 삭제하고 컴파일을 수행하면 정상적으로 동작한다. 해당 과정을 수행하면 `gradle:deploy` 작업이 제거된다.



### 원하는 JDK 지정하기

`api.itcode.dev`의 소스는 JDK 16 버전으로 컴파일된 WAR로 동작한다. 실제 RELEASE된 WAR 역시 JDK 16 버전이지만, 반드시 JDK 16을 사용할 필요는 없다.

해당 소스는 JDK 1.8에서의 구동이 확인되었으므로, JDK 1.8 이상의 버전 중 원하는 버전을 선택하여 컴파일하자.

``` groovy
plugins {
	id 'java'
	// 다른 plugins
}

sourceCompatibility = 1.8
targetCompatibility = 1.8


// ...
// 아래로 기존의 build.gradle 설정
// ...
```

`buid.gradle`에 `sourceCompatibility`, `targetCompatibility` 옵션을 통해 원하는 JDK 버전을 지정할 수 있다. 위 파일은 JDK 1.8로 컴파일하도록 지정한 예시다.

해당 옵션이 없을 경우, IDE가 사용 중인 JDK 버전으로 빌드한다.



### WAR 생성하기

아래의 두 `task` 중 하나를 선택하여 WAR를 생성한다.

기본적으로 WAR는 `klid.war`로 생성된다. WAR의 이름은 `build.gradle`의 `warName` 변수를 통해 변경할 수 있다.

* `build - gradle:war`: `./build/libs`의 경로에 WAR를 생성한다.
* `other - gradle:exploded`: `./build/libs`의 경로에 WAR를 생성하고, 해당 WAR를 `./build/exploded`의 경로에 압축 해제한다.

WAR만 필요하다면 `gradle:war`를, WAR를 특정 경로에 압축 해제하여 해당 경로를 바로 배포하고 싶을 경우 `gradle:exploded`를 사용하면 된다.

<br />

`gradle:war`는 빌드 기능이라 `build` 하위에 위치하나, `gradle:exploded`은 사용자 지정 작업이므로 `other` 하위에 위치한다.

`build.gradle`에서 `gradle:exploded` 작업을 커스터마이징할 수 있다.

<br />





## 4. 배포

컴파일한 결과물을 배포하자.

WAS는 반드시 Servlet 5.0을 지원해야한다. Tomcat의 경우 최소 Tomcat 10 버전 이상을 사용해야한다.

<br />

톰캣이 설치된 경로에서 `webapps` 폴더의 하위에 WAR 또는 `gradle:exploded`로 생성된 폴더를 넣으면 된다.

`database.properties`가 제대로 설정되지 않으면 기동 시 오류가 뜨므로, 아래의 작업을 수행하면 된다.

<br />





## 5. 데이터베이스 properties 설정

데이터베이스 정보가 하드코딩되는 것을 막기 위해 파일 시스템 상에서 정보를 관리한다.

이를 통해 컴파일 없이도 데이터베이스 정보를 갱신할 수 있다.

단, 한 번 할당된 데이터베이스 정보는 변경되지 않으므로, **데이터베이스 정보 변경 시 반드시 재기동을 수행**해야한다.

<br />

`WEB-INF` 하위의 `sample.properties`를 복사하여 `database.properties` 설정파일을 하나 생성한다.

`database.properties` 설정파일에 아래의 정보를 입력한다.

|   구분   |     내용      |
| :------: | :-----------: |
|  class   | JDBC 클래스명 |
|   url    | DBMS 접속 URL |
|    id    |  DBMS 계정명  |
| password | DBMS 비밀번호 |

<br />

예를 들어, MariaDB를 기준으로 `database.properties`를 작성하면 아래와 같다.

* MariaDB

``` properties
# MariaDB
class=org.mariadb.jdbc.Driver
url=jdbc:mariadb://localhost:3306/test
id=test
password=test0000
```

<br />

* ORACLE

``` properties
# ORACLE
class=oracle.jdbc.driver.OracleDriver
url=jdbc:oracle:thin:@localhost:1521:test
id=test
password=test0000
```

DB별 설정파일의 예시는 위와 같다.

<br />





## 6. 테스트

API를 호출하여 동작 여부를 확인하자.

[API Documents](https://github.com/RWB0104/api.itcode.dev-klid/wiki/API-Documents)에서 API 명세를 확인할 수 있다.