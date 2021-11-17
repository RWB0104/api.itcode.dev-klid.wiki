# 도로명주소 업무 시스템 Backend API

이 문서는 도로명주소 업무 시스템 프로젝트 Backend 서버의 API 명세서임.

제공하는 API는 아래와 같음.

* [ListAPI](#ListAPI) `/klid/api/list` - 업무 리스트 API
* [StatisticsAPI](#StatisticsAPI) `/klid/api/statistics` - 통계 API

<br />
<br />
<br />





## ListAPI

업무 리스트 API

``` txt
/klid/api/list
```

<br />



### 연도별 리스트 API

연도별 업무 리스트를 반환한다.


#### 요청

``` txt
GET https://api.itcode.dev/klid/api/list/ym/{:year}
```

| parameter | type  | data  | required | description |
| :-------: | :---: | :---: | :------: | :---------: |
|  {:year}  | path  | `int` |    Y     | 연도 (yyyy) |


#### 응답

``` json
{
	"flag": true,
	"title": "success",
	"message": "2021 list called",
	"body": [
		{
			"seq": 123,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		},
		{
			"seq": 124,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		},
		{
			"seq": 125,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		}
	]
}
```

위 응답은 `https://api.itcode.dev/klid/api/list/ym/2021`의 예시다.

|  parameter  |    data    |      description       |
| :---------: | :--------: | :--------------------: |
|    flag     | `boolean`  |       동작 결과        |
|    title    |  `String`  |          제목          |
|   message   |  `String`  |          내용          |
|    body     | `Object[]` | 연도별 리스트 JSON Array |
|     seq     |  `number`  |        일련번호        |
|    type     |  `String`  |       업무 타입        |
|   worker    |  `String`  |      업무 담당자       |
| description |  `String`  |          내용          |
|    start    |   `long`   |        시작일자        |
|     end     |   `long`   |        종료일자        |

<br />


### 월별 리스트 API

월별 업무 리스트를 반환한다.



#### 요청

``` txt
GET https://api.itcode.dev/klid/api/list/ym/{:year}/{:month}
```

| parameter | type  | data  | required | description  |
| :-------: | :---: | :---: | :------: | :----------: |
|  {:year}  | path  | `int` |    Y     | 연도 (yyyy)  |
| {:month}  | path  | `int` |    Y     | 월 (M or MM) |


#### 응답

``` json
{
	"flag": true,
	"title": "success",
	"message": "2021.2 list called",
	"body": [
		{
			"seq": 123,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		},
		{
			"seq": 124,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		},
		{
			"seq": 125,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		}
	]
}
```

위 응답은 `https://api.itcode.dev/klid/api/list/ym/2021/02`의 예시다.

월의 경우 `2` 혹은 `02` 둘 중 하나로 표기해도 상관 없다.

|  parameter  |    data    |      description       |
| :---------: | :--------: | :--------------------: |
|    flag     | `boolean`  |       동작 결과        |
|    title    |  `String`  |          제목          |
|   message   |  `String`  |          내용          |
|    body     | `Object[]` | 월별 리스트 JSON Array |
|     seq     |  `number`  |        일련번호        |
|    type     |  `String`  |       업무 타입        |
|   worker    |  `String`  |      업무 담당자       |
| description |  `String`  |          내용          |
|    start    |   `long`   |        시작일자        |
|     end     |   `long`   |        종료일자        |

<br />



### 주별 리스트 API

주별 업무 리스트를 반환한다.


#### 요청

``` txt
GET https://api.itcode.dev/klid/api/list/wk/{:year}/{:week}
```

| parameter | type  | data  | required |                                description                                |
| :-------: | :---: | :---: | :------: | :-----------------------------------------------------------------------: |
|  {:year}  | path  | `int` |    Y     |                                연도 (yyyy)                                |
|  {:week}  | path  | `int` |    Y     | 주 번호 ([ISO 8601](https://en.wikipedia.org/wiki/ISO_week_date), 1 - 52) |


#### 응답

``` json
{
	"flag": true,
	"title": "success",
	"message": "2021.W2 list called",
	"body": [
		{
			"seq": 123,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		},
		{
			"seq": 124,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		},
		{
			"seq": 125,
			"type": "모니터링",
			"worker": "홍길동",
			"description": "000 작업 수행",
			"start": 1610377200000,
			"end": 1610377200000
		}
	]
}
```

위 응답은 `https://api.itcode.dev/klid/api/list/wk/2021/02`의 예시다.

주 번호의 경우 `2` 혹은 `02` 둘 중 하나로 표기해도 상관 없다.

|  parameter  |    data    |      description       |
| :---------: | :--------: | :--------------------: |
|    flag     | `boolean`  |       동작 결과        |
|    title    |  `String`  |          제목          |
|   message   |  `String`  |          내용          |
|    body     | `Object[]` | 주별 리스트 JSON Array |
|     seq     |  `number`  |        일련번호        |
|    type     |  `String`  |       업무 타입        |
|   worker    |  `String`  |      업무 담당자       |
| description |  `String`  |          내용          |
|    start    |   `long`   |        시작일자        |
|     end     |   `long`   |        종료일자        |

<br />



### 리스트 아이템 추가 API

업무 리스트에 데이터를 추가한다.


#### 요청

``` txt
POST https://api.itcode.dev/klid/api/list/item

{
	"type": {:type},
	"worker": {:worker},
	"description": {:description},
	"start": {:start},
	"end": {:end}
}
```

|  parameter  | type  |   data   | required | description |
| :---------: | :---: | :------: | :------: | :---------: |
|    type     | body  | `String` |    Y     |  업무 타입  |
|   worker    | body  | `String` |    Y     | 업무 담당자 |
| description | body  | `String` |          |    내용     |
|    start    | body  |  `long`  |    Y     |  시작일자   |
|     end     | body  |  `long`  |    Y     |  종료일자   |


#### 응답

``` txt
HTTP/2 201
Location: https://api.itcode.dev/api/list/item/198
```

위 응답은 `https://api.itcode.dev/klid/api/list/item`의 예시다.

| parameter |   data   |   description    |
| :-------: | :------: | :--------------: |
| Location  | `String` | 데이터 생성 위치 |

`POST` 메서드를 사용해 데이터를 생성하였으므로, `201` 응답 코드로 `Location` 헤더에 데이터의 위치를 담아 응답한다.

응답 자체의 내용은 없다.

<br />



### 리스트 아이템 갱신 API

특정 일련번호의 업무 리스트 데이터를 갱신한다.


#### 요청

``` txt
PUT https://api.itcode.dev/klid/api/list/item/{:seq}

{
	"type": {:type},
	"worker": {:worker},
	"description": {:description},
	"start": {:start},
	"end": {:end}
}
```

|   parameter    | type  |   data   | required | description |
| :------------: | :---: | :------: | :------: | :---------: |
|     {:seq}     | path  | `number` |    Y     |  일련번호   |
|    {:type}     | body  | `String` |    Y     |  업무 타입  |
|   {:worker}    | body  | `String` |    Y     | 업무 담당자 |
| {:description} | body  | `String` |          |    내용     |
|    {:start}    | body  |  `long`  |    Y     |  시작일자   |
|     {:end}     | body  |  `long`  |    Y     |  종료일자   |

요청의 body가 `POST`와 동일하지만, 갱신할 데이터를 특정하기 위해 `seq` 파라미터가 URL에 입력된다.


#### 응답

``` json
{
	"flag": true,
	"title": "success",
	"message": "123 item updated",
	"body": {
		"seq": 123,
		"type": "모니터링",
		"worker": "홍길동",
		"description": "000 작업 수행",
		"start": 1610377200000,
		"end": 1610377200000
	}
}
```

위 응답은 `https://api.itcode.dev/klid/api/list/item/123`의 예시다.

|  parameter  |   data    |    description     |
| :---------: | :-------: | :----------------: |
|    flag     | `boolean` |     동작 결과      |
|    title    | `String`  |        제목        |
|   message   | `String`  |        내용        |
|    body     | `Object`  | 갱신된 데이터 JSON |
|     seq     | `number`  |      일련번호      |
|    type     | `String`  |     업무 타입      |
|   worker    | `String`  |    업무 담당자     |
| description | `String`  |        내용        |
|    start    |  `long`   |      시작일자      |
|     end     |  `long`   |      종료일자      |

응답 JSON의 `body`에 수정한 데이터를 그대로 담아 응답한다.

<br />



### 리스트 아이템 삭제 API

특정 일련번호의 업무 리스트 데이터를 삭제한다.


#### 요청

``` txt
DELETE https://api.itcode.dev/klid/api/list/item/{:seq}
```

| parameter | type  |   data   | required | description |
| :-------: | :---: | :------: | :------: | :---------: |
|  {:seq}   | path  | `number` |    Y     |  일련번호   |


#### 응답

``` txt
HTTP/2 204
```

`204` 응답 코드를 반환하므로, 응답 내용은 없다.

<br />
<br />
<br />





## StatisticsAPI

통계 API

``` txt
/klid/api/statistics
```



### 통계 API

주 번호 기준의 통계 데이터를 반환한다.


#### 요청

``` txt
GET https://api.itcode.dev/klid/api/statistics/${:year}/${:week}
```

| parameter | type  | data  | required |                                description                                |
| :-------: | :---: | :---: | :------: | :-----------------------------------------------------------------------: |
|  {:year}  | path  | `int` |    Y     |                                연도 (yyyy)                                |
|  {:week}  | path  | `int` |    Y     | 주 번호 ([ISO 8601](https://en.wikipedia.org/wiki/ISO_week_date), 1 - 52) |


#### 응답

``` json
{
    "flag": true,
    "title": "success",
    "message": "2021.W38 statistics called",
    "body": [
        {
            "meta": {
                "start_date": 1609426800000,
                "end_date": 1632409200000
            },
            "all": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "done": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "fail": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            }
        },
        {
            "meta": {
                "start_date": 1630422000000,
                "end_date": 1632927600000
            },
            "all": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "done": {
                "total": 0,
                "monitor": 8,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "fail": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            }
        },
        {
            "meta": {
                "start_date": 1632063600000,
                "end_date": 1632409200000
            },
            "all": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "done": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "fail": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            }
        },
        {
            "meta": {
                "start_date": 1631458800000,
                "end_date": 1631804400000
            },
            "all": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "done": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            },
            "fail": {
                "total": 0,
                "monitor": 0,
                "kais": 0,
                "city": 0,
                "check": 0,
                "develope": 0,
                "educate": 0
            }
        }
    ]
}
```

위 응답은 `https://api.itcode.dev/klid/api/statistics/2021/38`의 예시다.

| parameter |    data    |   description   |
| :-------: | :--------: | :-------------: |
|   flag    | `boolean`  |    동작 결과    |
|   title   |  `String`  |      제목       |
|  message  |  `String`  |      내용       |
|   body    | `Object[]` | 통계 JSON Array |

`body` 배열 요소별 정의

* `body[0]`: 연도별 통계
* `body[1]`: 월별 통계
* `body[2]`: 금주별 통계
* `body[3]`: 전주별 통계

`body` 배열 요소값 정의

* `meta`: 통계 메타 데이터
* `all`: 전체 통계
* `done`: 성공한 통계
* `fail`: 진행 중인 통계

| parameter |   data   |    description     |
| :-------: | :------: | :----------------: |
|   total   | `number` |    총 업무 횟수    |
|  monitor  | `number` | 모니터링 업무 횟수 |
|   kais    | `number` |   KAIS 업무 횟수   |
|   city    | `number` | 자치단체 업무 횟수 |
|   check   | `number` | 정기점검 업무 횟수 |
| develope  | `number` | 중점점검 업무 횟수 |
|  educate  | `number` |   교육 업무 횟수   |