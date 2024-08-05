![원티드 프리온보딩 인턴십 API 명세](https://github.com/user-attachments/assets/e864bda4-3b46-4dd9-a6ea-65babf49b909)

<br>

## 1. 채용공고 등록
`POST /job`
<br>

#### Request Body
```json
{
  "companyId": 1,
  "position": "백엔드 주니어 개발자",
  "reward": 1000000,
  "content": "원티드랩의 백엔드 주니어 개발자를 채용합니다.",
  "skill": "Java & Spring"
}
```

#### Response Body: 201(성공)
```json
{
  "id": 94,
  "companyName": "원티드랩",
  "position": "백엔드 주니어 개발자",
  "reward": 1000000,
  "content": "원티드랩의 백엔드 주니어 개발자를 채용합니다.",
  "skill": "Java & Spring"
}
```

#### Response Body: 406
```json
{
  "Fail": "해당 회사를 찾을 수 없습니다."
}
```
```json
{
  "Fail": "채용 보상금은 0 이상의 정수만 입력 가능합니다."
}
```

#### Response Body: 500
```json
{
  "Error": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요."
}
```
<br>

## 2. 채용공고 수정
`PUT /job/{id}`
<br>

#### Request Body
```json
{
  "position": "프론트엔드 주니어 개발자",
  "reward": 1500000,
  "content": "원티드랩의 프론트엔드 주니어 개발자를 채용합니다.",
  "skill": "React"
}
```

#### Response Body: 200(성공)
```json
{
  "id": 94,
  "companyName": "원티드랩",
  "position": "프론트엔드 주니어 개발자",
  "reward": 1500000,
  "content": "원티드랩의 프론트엔드 주니어 개발자를 채용합니다.",
  "skill": "React"
}
```

#### Response Body: 406
```json
{
  "Fail": "해당 채용공고를 찾을 수 없습니다."
}
```
<br>

## 3. 채용공고 삭제
`DELETE /job/{id}`
<br>

#### Response Body: 200(성공)
```json
{
  "SUCCESS DELETE": 94
}
```

#### Response Body: 406
```json
{
  "Fail": "해당 채용공고를 찾을 수 없습니다."
}
```
<br>

## 4-1. 채용공고 목록 조회
`GET /job/list`
<br>

#### Parameters
`/job/list?page=1&size=3 (Default: page=1&size=10)`

#### Response Body: 200(성공)
```json
{
  "dtoList": [
    {
      "id": 92,
      "companyName": "원티드랩",
      "nation": "대한민국",
      "region": "서울",
      "position": "백엔드 주니어 개발자",
      "reward": 1000000,
      "skill": "Java & Spring"
    },
    {
      "id": 91,
      "companyName": "원티드랩",
      "nation": "대한민국",
      "region": "서울",
      "position": "백엔드 주니어 개발자",
      "reward": 1000000,
      "skill": "Java & Spring"
    },
    {
      "id": 88,
      "companyName": "쿠팡",
      "nation": "대한민국",
      "region": "제주",
      "position": "프론트엔드 주니어 개발자",
      "reward": 1500000,
      "skill": "React"
    }
  ],
  "page": 1,
  "size": 3,
  "totalElement": 37,
  "totalPage": 13,
  "first": true,
  "last": false,
  "prev": false,
  "next": true
}
```

#### Response Body: 406
```json
{
  "Fail": "Page index must not be less than zero"
}
```
<br>

## 4-2. 채용공고 검색
`GET /job/serach`
<br>

#### Parameters
`/job/search?page=1&size=3&keyword=풀스택 (Default: page=1&size=10)`

#### Response Body: 200(성공)
```json
{
  "dtoList": [
    {
      "id": 91,
      "companyName": "원티드랩",
      "nation": "대한민국",
      "region": "서울",
      "position": "개발자",
      "reward": 1000000,
      "skill": "풀스택"
    },
    {
      "id": 87,
      "companyName": "라인",
      "nation": "영국",
      "region": "런던",
      "position": "풀스택 개발자",
      "reward": 1500000,
      "skill": "React, Node.js"
    },
    {
      "id": 86,
      "companyName": "카카오",
      "nation": "대한민국",
      "region": "인천",
      "position": "풀스택 개발자",
      "reward": 3000000,
      "skill": "Java & Spring"
    }
  ],
  "page": 1,
  "size": 3,
  "totalElement": 12,
  "totalPage": 4,
  "first": true,
  "last": false,
  "prev": false,
  "next": true
}
```

#### Response Body: 406
```json
{
  "Fail": "Page index must not be less than zero"
}
```
<br>

## 5. 채용공고 상세 조회
`GET /job/detail/{id}`
<br>

#### Response Body: 200(성공)
```json
{
  "id": 92,
  "companyName": "원티드랩",
  "nation": "대한민국",
  "region": "서울",
  "position": "백엔드 주니어 개발자",
  "reward": 1000000,
  "skill": "Java & Spring",
  "content": "원티드랩의 백엔드 주니어 개발자를 채용합니다.",
  "otherJobPostingIds": [
    54,
    64,
    ...
  ]
}
```

#### Response Body: 406
```json
{
  "Fail": "해당 채용공고를 찾을 수 없습니다."
}
```
<br>

## 6. 채용 지원
`POST /application`
<br>

#### Request Body
```json
{
  "jobPostingId": 83,
  "userId": 1
}
```

#### Response Body: 201(성공)
```json
{
  "id": 23,
  "userName": "사용자1",
  "jobPostingId": 83,
  "companyName": "구글"
}
```

#### Response Body: 406
```json
{
  "Fail": "해당 채용공고에 이미 지원했습니다."
}
```
```json
{
  "Fail": "해당 채용공고를 찾을 수 없습니다."
}
```
```json
{
  "Fail": "해당 유저를 찾을 수 없습니다."
}
```

#### Response Body: 500
```json
{
  "Error": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요."
}
```
<br>

## 7. 사용자의 지원내역 목록 조회
`GET /application/list/{userId}`
<br>

#### Parameters
`/application/list/3?page=1&size=3 (Default: page=1&size=10)`

#### Response Body: 200(성공)
```json
{
  "dtoList": [
    {
      "id": 23,
      "userName": "사용자3",
      "jobPostingId": 83,
      "companyName": "구글"
    },
    {
      "id": 3,
      "userName": "사용자3",
      "jobPostingId": 55,
      "companyName": "네이버"
    },
    {
      "id": 2,
      "userName": "사용자3",
      "jobPostingId": 54,
      "companyName": "원티드랩"
    }
  ],
  "page": 1,
  "size": 3,
  "totalElement": 4,
  "totalPage": 2,
  "first": true,
  "last": false,
  "prev": false,
  "next": true
}
```

#### Response Body: 406
```json
{
  "Fail": "해당 유저를 찾을 수 없습니다."
}
```
```json
{
  "Fail": "Page index must not be less than zero"
}
```