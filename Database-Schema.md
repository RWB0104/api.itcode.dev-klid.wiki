# 도로명주소 업무 시스템 데이터베이스 스키마

이 문서는 도로명주소 업무 시스템의 테이블 스키마를 기술함.

데이터베이스는 MariaDB를 기준으로 하며, 타 데이터베이스의 경우 각 DB의 설정이나 데이터 형식에 따라 적절한 마이그레이션이 요구될 수 있음.

<br />
<br />
<br />










# 테이블

구현 대상 테이블은 아래와 같다.

* WORKLIST

<br />
<br />





## WORKLIST

업무 데이터를 관리하는 시스템의 유일한 테이블.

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

<br />
<br />
<br />










# Stored Procedures

구현 대상 함수는 아래와 같다.

* GET_STATISTICS

ORACLE에선 FUNCTION, MariaDB에선 Stored Procedures로 통한다.

<br />
<br />





## GET_STATISTICS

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