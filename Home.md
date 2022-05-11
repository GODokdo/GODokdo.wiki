# Table of Contents #
1. Authentication
   1. [Login](#login)
   1. [Login](#login)

# 문서 관리 #

## 문서 목록 불러오기 ##

서버가 수집하거나 처리한 문서 목록을 보여줍니다.

Name: `document`

**Parameters:**

Parameter              | Type     | Description
-----------------------|----------|------------
`state` _optional_     | string   | 문서의 처리 상태
`error` _optional_     | integer  | 특정 에러를 가진 문서 목록만 출력
`limit` _optional_     | integer  | 한번에 읽어올 문서 개수
`page`  _optional_     | integer  | 페이지

Example:

```http
POST /document?state=labeled
```

**Returns:**

HTTP Status code                  | Scenario
----------------------------------|---------------------
200                               | 문서 읽기에 문제가 없음
500                               | 예기치 못한 서버 에러 발생

The response a JSON array. Each element of the array of objects (each object is the information relative to a peer) containing the following fields

Property                  | Type          | Description
--------------------------|---------------|-------------
`list`                    | array         | 문서 목록
`list` - `no`             | integer       | 문서 번호 (705, 706...)
`list` - `title`          | string        | 문서의 제목
`list` - `url`            | string        | 문서가 수집된 주소 (웹사이트에서 수집된 문서가 아닐 경우 Null을 반환)
`list` - `created_time`   | string        | 문서가 서버에 수집된 시간 혹은 입력된 시간
`list` - `errors`         | string        | 문서가 가지고 있는 에러의 목록 ("101, 101, 202")
`list` - `status`         | string        | 현재 처리 상태
`list` - `crawling`       | integer       | 자동으로 수집된 문서 표시 (0 혹은 1)
`count`                   | integer       | 읽을 수 있는 전체 문서의 개수

Example:

```json
{
    "list": [
        {
            "no": 1131,
            "title": "twitter.com - 트위터",
            "url": "http://twitter.com/share?url....",
            "created_time": 2020-11-29 11:12:39,
            "errors": "101, 202",
            "status": "verified",
            "crawling": 1
        },
        {
            "no": 1132,
            "title": "twitter.com - 트위터",
            "url": "http://twitter.com/share?url....",
            "created_time": 2020-11-29 11:12:39,
            "errors": "101, 202",
            "status": "verified",
            "crawling": 1
        }
    ],
    "count": 421
}
```

## 문서 등록 ##

이 API는 사용자가 특정 웹사이트 

Name: `document`

**Parameters:**

Parameter              | Type     | Description
-----------------------|----------|------------
`state` _optional_     | string   | 문서의 처리 상태
`error` _optional_     | integer  | 특정 에러를 가진 문서 목록만 출력
`limit` _optional_     | integer  | 한번에 읽어올 문서 개수
`page`  _optional_     | integer  | 페이지

Example:

```http
POST /document?state=labeled
```

**Returns:**

HTTP Status code                  | Scenario
----------------------------------|---------------------
200                               | 문서 읽기에 문제가 없음
500                               | 예기치 못한 서버 에러 발생

The response a JSON array. Each element of the array of objects (each object is the information relative to a peer) containing the following fields

Property                  | Type          | Description
--------------------------|---------------|-------------
`list`                    | array         | Return current status (general, drinking, exercise)
`list` - `no`             | integer       | 문서 번호 (705, 706...)
`list` - `title`          | string        | 문서의 제목
`list` - `url`            | string        | 문서가 수집된 주소 (웹사이트에서 수집된 문서가 아닐 경우 Null을 반환)
`list` - `created_time`   | string        | 문서가 서버에 수집된 시간 혹은 입력된 시간
`list` - `errors`         | string        | 문서가 가지고 있는 에러의 목록 ("101, 101, 202")
`list` - `status`         | string        | 현재 처리 상태
`list` - `crawling`       | integer       | 자동으로 수집된 문서 표시 (0 혹은 1)
`count`                   | integer       | 읽을 수 있는 전체 문서의 개수


