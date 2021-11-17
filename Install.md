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



### WORKLIST 생성하기

업무 리스트 테이블 `WORKLIST`를 생성한다. 테이블 스키마는 아래와 같다.

|    컬럼     |      타입      | Nullable |    내용     |            옵션             |
| :---------: | :------------: | :------: | :---------: | :-------------------------: |
|     SEQ     |     `INT`      |          |  일련번호   | PRIMARY_KEY, AUTO_INCREMENT |
|    TYPE     | `VARCHAR(45)`  |          |  업무 타입  |                             |
|   WORKER    | `VARCHAR(45)`  |          | 업무 담당자 |                             |
| DESCRIPTION | `VARCHAR(900)` |    Y     |    설명     |                             |
|    START    |     `DATE`     |          |  시작일자   |                             |
|     END     |     `DATE`     |          |  종료일자   |                             |

MariaDB를 기준으로 한 `WORKLIST`의 `DDL`은 아래와 같다.

``` sql
-- MariaDB DDL
CREATE TABLE `WORKLIST` (
	`SEQ` int(11) NOT NULL AUTO_INCREMENT COMMENT '시퀀스',
	`TYPE` varchar(45) NOT NULL COMMENT '업무 타입',
	`WORKER` varchar(45) NOT NULL COMMENT '업무 담당자',
	`DESCRIPTION` varchar(900) DEFAULT NULL COMMENT '설명',
	`START` date NOT NULL COMMENT '시작일자',
	`END` date NOT NULL COMMENT '종료일자',
	PRIMARY KEY (`SEQ`),
	UNIQUE KEY `SEQ_UNIQUE` (`SEQ`)
);
```

위 SQL을 토대로 테이블을 생성한다. 타 DBMS의 경우 해당 SQL과 데이터 타입에 상응하도록 적절히 마이그레이션한다.



### GET_STATISTICS 생성하기

통계를 호출하기 위한 사용자 정의 함수를 생성한다.

통계의 경우 날짜와 타입, 완료 여부에 따른 다양한 조건의 데이터가 필요하기 때문에, 이를 함수로 묶어 SQL 호출 시 간단하게 활용한다.

<br />

`GET_STATISTICS`는 `DATE` 파라미터 `D`를 입력받아 해당 날짜가 포함된 주의 금요일을 기준으로 통계를 표시한다. 주말은 업무 일자에 포함되지 않으므로, 제외한다.

함수 호출 시 4개의 행이 조회되며, 각 행별로 아래의 정보를 가진다.

* 첫 번째 행: 연별 통계
* 두 번째 행: 월별 통계
* 세 번째 행: 금주별 통계
* 네 번째 행: 전주별 통계

<br />

예를 들어, `2021-11-10`일은 수요일로, `2021-11-08` ~ `2021-11-12`의 주에 포함된다. 해당 주의 금요일인 `2021-11-12`를 기준으로 통계를 출력한다.

* 첫 번째 행: `2021-01-01` ~ `2021-11-12` 사이의 통계
* 두 번째 행: `2021-11-01` ~ `2021-11-12` 사이의 통계
* 세 번째 행: `2021-11-08` ~ `2021-11-12` 사이의 통계
* 네 번째 행: `2021-11-15` ~ `2021-11-19` 사이의 통계

<br />

MariaDB를 기준으로 한 `GET_STATISTICS`의 `DDL`은 아래와 같다.

``` sql
-- MariaDB DDL
CREATE PROCEDURE `GET_STATISTICS`(D DATE)
BEGIN
	-- 연별 통계 변수
	DECLARE REF1 DATE;
    DECLARE REF2 DATE;
    
    -- 월별 통계 변수
    DECLARE REF3 DATE;
    DECLARE REF4 DATE;
    
    -- 금주별 통계 변수
    DECLARE REF5 DATE;
    DECLARE REF6 DATE;
    
    -- 전주별 통계 변수
    DECLARE REF7 DATE;
    DECLARE REF8 DATE;
    
    SET REF1 = DATE_FORMAT(D, '%Y-01-01');
    SET REF2 = DATE_ADD(D, INTERVAL (6 - DAYOFWEEK(D)) DAY);
    
    SET REF3 = DATE_FORMAT(D, '%Y-%m-01');
    SET REF4 = LAST_DAY(D);
    
    SET REF5 = DATE_SUB(D, INTERVAL (DAYOFWEEK(D) - 2) DAY);
    SET REF6 = DATE_ADD(D, INTERVAL (6 - DAYOFWEEK(D)) DAY);
    
    SET REF7 = DATE_SUB(REF5, INTERVAL 1 WEEK);
    SET REF8 = DATE_SUB(REF6, INTERVAL 1 WEEK);

	-- 연별 통계 ========================================================================================================================================
	SELECT
		(SELECT REF1) AS "START_DATE",
        (SELECT REF2) AS "END_DATE",
        -- 전체
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2) AS "TOTAL",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2 AND TYPE = "모니터링") AS "MONITOR",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2 AND TYPE = "KAIS 기술지원") AS "KAIS",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2 AND TYPE = "자치단체 기술지원") AS "CITY",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2 AND TYPE = "정기점검") AS "CHECK",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2 AND TYPE = "중점개선") AS "DEVELOPE",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND END <= REF2 AND TYPE = "교육") AS "EDUCATE",
        -- 처리
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2) AS "TOTAL_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2 AND TYPE = "모니터링") AS "MONITOR_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2 AND TYPE = "KAIS 기술지원") AS "KAIS_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2 AND TYPE = "자치단체 기술지원") AS "CITY_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2 AND TYPE = "정기점검") AS "CHECK_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2 AND TYPE = "중점개선") AS "DEVELOPE_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF1 AND END <= REF2 AND TYPE = "교육") AS "EDUCATE_W",
        -- 처리중
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL)) AS "TOTAL_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL) AND TYPE = "모니터링") AS "MONITOR_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL) AND TYPE = "KAIS 기술지원") AS "KAIS_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL) AND TYPE = "자치단체 기술지원") AS "CITY_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL) AND TYPE = "정기점검") AS "CHECK_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL) AND TYPE = "중점개선") AS "DEVELOPE_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF1 AND START <= REF2 AND (END > REF2 OR END IS NULL) AND TYPE = "교육") AS "EDUCATE_F"
        
    -- 월별 통계 ========================================================================================================================================
    UNION ALL SELECT
		(SELECT REF3) AS "START_DATE",
        (SELECT REF4) AS "END_DATE",
        -- 전체
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4) AS "TOTAL",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4 AND TYPE = "모니터링") AS "MONITOR",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4 AND TYPE = "KAIS 기술지원") AS "KAIS",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4 AND TYPE = "자치단체 기술지원") AS "CITY",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4 AND TYPE = "정기점검") AS "CHECK",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4 AND TYPE = "중점개선") AS "DEVELOPE",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND END <= REF4 AND TYPE = "교육") AS "EDUCATE",
        -- 처리
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4) AS "TOTAL_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4 AND TYPE = "모니터링") AS "MONITOR_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4 AND TYPE = "KAIS 기술지원") AS "KAIS_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4 AND TYPE = "자치단체 기술지원") AS "CITY_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4 AND TYPE = "정기점검") AS "CHECK_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4 AND TYPE = "중점개선") AS "DEVELOPE_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF3 AND END <= REF4 AND TYPE = "교육") AS "EDUCATE_W",
        -- 처리중
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL)) AS "TOTAL_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL) AND TYPE = "모니터링") AS "MONITOR_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL) AND TYPE = "KAIS 기술지원") AS "KAIS_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL) AND TYPE = "자치단체 기술지원") AS "CITY_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL) AND TYPE = "정기점검") AS "CHECK_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL) AND TYPE = "중점개선") AS "DEVELOPE_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF3 AND START <= REF4 AND (END > REF4 OR END IS NULL) AND TYPE = "교육") AS "EDUCATE_F"
        
    -- 금주 통계 ========================================================================================================================================
    UNION ALL SELECT
		(SELECT REF5) AS "START_DATE",
        (SELECT REF6) AS "END_DATE",
        -- 전체
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6) AS "TOTAL",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6 AND TYPE = "모니터링") AS "MONITOR",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6 AND TYPE = "KAIS 기술지원") AS "KAIS",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6 AND TYPE = "자치단체 기술지원") AS "CITY",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6 AND TYPE = "정기점검") AS "CHECK",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6 AND TYPE = "중점개선") AS "DEVELOPE",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND END <= REF6 AND TYPE = "교육") AS "EDUCATE",
        -- 처리
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6) AS "TOTAL_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6 AND TYPE = "모니터링") AS "MONITOR_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6 AND TYPE = "KAIS 기술지원") AS "KAIS_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6 AND TYPE = "자치단체 기술지원") AS "CITY_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6 AND TYPE = "정기점검") AS "CHECK_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6 AND TYPE = "중점개선") AS "DEVELOPE_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF5 AND END <= REF6 AND TYPE = "교육") AS "EDUCATE_W",
        -- 처리중
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL)) AS "TOTAL_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL) AND TYPE = "모니터링") AS "MONITOR_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL) AND TYPE = "KAIS 기술지원") AS "KAIS_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL) AND TYPE = "자치단체 기술지원") AS "CITY_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL) AND TYPE = "정기점검") AS "CHECK_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL) AND TYPE = "중점개선") AS "DEVELOPE_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF5 AND START <= REF6 AND (END > REF6 OR END IS NULL) AND TYPE = "교육") AS "EDUCATE_F"
        
    -- 전주 통계 ========================================================================================================================================
    UNION ALL SELECT
		(SELECT REF7) AS "START_DATE",
        (SELECT REF8) AS "END_DATE",
        -- 전체
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8) AS "TOTAL",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8 AND TYPE = "모니터링") AS "MONITOR",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8 AND TYPE = "KAIS 기술지원") AS "KAIS",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8 AND TYPE = "자치단체 기술지원") AS "CITY",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8 AND TYPE = "정기점검") AS "CHECK",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8 AND TYPE = "중점개선") AS "DEVELOPE",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND END <= REF8 AND TYPE = "교육") AS "EDUCATE",
        -- 처리
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8) AS "TOTAL_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8 AND TYPE = "모니터링") AS "MONITOR_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8 AND TYPE = "KAIS 기술지원") AS "KAIS_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8 AND TYPE = "자치단체 기술지원") AS "CITY_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8 AND TYPE = "정기점검") AS "CHECK_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8 AND TYPE = "중점개선") AS "DEVELOPE_W",
        (SELECT COUNT(*) FROM WORKLIST WHERE END >= REF7 AND END <= REF8 AND TYPE = "교육") AS "EDUCATE_W",
        -- 처리중
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL)) AS "TOTAL_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL) AND TYPE = "모니터링") AS "MONITOR_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL) AND TYPE = "KAIS 기술지원") AS "KAIS_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL) AND TYPE = "자치단체 기술지원") AS "CITY_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL) AND TYPE = "정기점검") AS "CHECK_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL) AND TYPE = "중점개선") AS "DEVELOPE_F",
        (SELECT COUNT(*) FROM WORKLIST WHERE START >= REF7 AND START <= REF8 AND (END > REF8 OR END IS NULL) AND TYPE = "교육") AS "EDUCATE_F"
    ;
END
```

`REF1`부터 `REF8` 까지는 날짜 변수이며, 나머지 SQL은 날짜만 변경될 뿐 동일하다.

총 4개의 `SELECT`문을 `UNION`하여 4개 행을 출력한다.

위에서 설명한 예시를 `REF`로 치환하면 아래와 같이 설명할 수 있다.

* 첫 번째 행: `REF1` ~ `REF2` 사이의 통계
* 두 번째 행: `REF3` ~ `REF4` 사이의 통계
* 세 번째 행: `REF5` ~ `REF6` 사이의 통계
* 네 번째 행: `REF7` ~ `REF8` 사이의 통계

ORACLE이나 기타 DB의 경우 적절한 마이그레이션이 필요하다.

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