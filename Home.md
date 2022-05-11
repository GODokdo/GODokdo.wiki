# Table of Contents #
1. Authentication
   1. [Login](#login)
   1. [Login](#login)

# 문서 관리 #

이 프로젝트에서 문서는 '표기 오류를 포함할 가능성이 있는 문서' 이고 서버가 처리해야할 대상입니다.
문서는 총 4개의 상태를 가지고 있습니다.
1. `registered`
    - 이미지나 URL을 등록했을 때 초기 상태입니다.
    - 서버는 문서의 이미지나 URL로부터 텍스트를 추출하고 다음 state 로 변경시킵니다.
1. `collected`
    - 문서의 Text는 모두 읽었지만 아직 에러 검출이 진행되지 않은 상태입니다.
    - 서버는 이 문서에 대해 표기 오류 검출을 진행하고 다음 state로 변경시킵니다.
1. `labeled`
    - 문서에 대해 표기 오류를 검출한 상태입니다.
    - 해당 문서에는 표기 오류가 없을 수도 있습니다.
    - 사용자는 이 상태의 문서의 표기 오류를 제거하거나 추가할 수 있습니다.
    - 해당 문서는 검출 결과에 대한 검증이 이루어지지 않았기 때문에 인공지능이 성능 개선의 목적으로 활용할 수 없습니다.
1. `verified`
    - 사용자가 직접 표기 오류를 확인한 문서입니다.
    - 이 문서는 주기적으로 인공지능으로 전달되어 표기 오류 검출 성능을 개선합니다.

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


