# Service Design

## API 명세서

### Base URL

- `https://api.eello.site`

### JWT 발급/재발급

| HTTP Method   | POST                                                                                            |
| ------------- | ----------------------------------------------------------------------------------------------- |
| URL           | /oauth2/token                                                                                   |
| Description   | 서비스 이용을 위한 액세스, 리프레시 토큰 발급<br>또는 리프레시 토큰을 사용한 액세스 토큰 재발급 |
| Authorization | 액세스, 리프레시 토큰 발급: X<br>액세스 토큰 재발급: O                                          |

#### REQ: Headers

| 항목          | 설명                      | 필수                               | 예시                  |
| ------------- | ------------------------- | ---------------------------------- | --------------------- |
| Authorization | Bearer 타입의 액세스 토큰 | **액세스 토큰 재발급 시에만 필수** | Bearer {access_token} |

#### REQ: credentials

- `include`

#### REQ: Body

| 필드         | 타입     | 설명                                                                                 | 필수                                      | 예시                                |
| ------------ | -------- | ------------------------------------------------------------------------------------ | ----------------------------------------- | ----------------------------------- |
| `grant_type` | `string` | 액세스/리프레시 토큰 발급 - authorization_code<br>액세스 토큰 재발급 - refresh_token | O                                         | authorization_code<br>refresh_token |
| `code`       | `string` | Oauth2 로그인 시 Cognito로 부터 제공된 인증 코드                                     | **액세스/리프레시 토큰 발급 시에만 필수** | 1 이상의 정수                       |

**예시 Reqest Body**

```json
// 액세스/리프레시 토큰 발급
{
	"grant_type": "authorization_code",
	"code": "Cognito로부터 제공된 인증 코드"
}

// 액세스 토큰 재발급
{
	"grant_type": "refresh_token"
}
```

#### RES: Headers

| 이름                             | 설명                                                   | 예시                                                                                        |
| -------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Set-Cookie                       | 리프레시 토큰을 저장하는 쿠키로 이후 요청 시 자동 전송 | refresh_token={refresh_token}; Path=/; HttpOnly; Domain=.eello.site; Secure; SameSite=None; |
| Access-Control-Allow-Origin      | CORS 설정                                              | https://saa.eello.site                                                                      |
| Access-Control-Allow-Methods     | CORS 설정                                              | POST,OPTIONS                                                                                |
| Access-Control-Allow-Headers     | CORS 설정                                              | Content-Type,Authorization                                                                  |
| Access-Control-Allow-Credentials | CORS 설정                                              | true                                                                                        |

#### RES: Body

| 필드           | 타입     | 설명             |
| -------------- | -------- | ---------------- |
| `access_token` | `string` | 액세스 토큰      |
| `expires_in`   | `number` | 토큰 유효 시간   |
| `token_type`   | `string` | Bearer 토큰 타입 |

**예시 Response**

```json
{
  "access_token": "eyJraWQiOiJoZzAxd0dUT0VlNEJ4dU9KQU...",
  "expires_in": 10800,
  "token_type": "Bearer"
}
```

### 사용자 정보 조회

| HTTP Method   | GET                                                        |
| ------------- | ---------------------------------------------------------- |
| URL           | /saa/user                                                  |
| Description   | Authorization 헤더에 포함된 토큰에 해당하는 회원 정보 조회 |
| Authorization | O                                                          |

#### REQ: Headers

| 항목          | 설명                      | 필수 | 예시                  |
| ------------- | ------------------------- | ---- | --------------------- |
| Authorization | Bearer 타입의 액세스 토큰 | O    | Bearer {access_token} |

#### RES: Body

| 필드                      | 타입            | 설명                               |
| ------------------------- | --------------- | ---------------------------------- |
| `id`                      | `number`        | 사용자 고유 식별자                 |
| `email`                   | `string`        | 로그인된 사용자 이메일             |
| `bookmarked_question_ids` | `array<number>` | 북마크된 문제의 고유 식별자 리스트 |

**예시 Response**

```json
{
    "id": 2,
    "email": "user@email.com",
    "bookmarked_question_ids": [1, 2, 3, 4, ...]
}
```

### 퀴즈 조회

| HTTP Method   | GET                               |
| ------------- | --------------------------------- |
| URL           | /saa/quiz/{quiz_id}               |
| Description   | quiz_id에 해당하는 문제 정보 조회 |
| Authorization | O                                 |

#### REQ: Headers

| 항목          | 설명                      | 필수 | 예시                  |
| ------------- | ------------------------- | ---- | --------------------- |
| Authorization | Bearer 타입의 액세스 토큰 | O    | Bearer {access_token} |

#### REQ: Path Variable

| 필드    | 타입   | 설명               | 필수 | 예시          |
| ------- | ------ | ------------------ | ---- | ------------- |
| quiz_id | number | 문제의 고유 식별자 | O    | 1 이상의 정수 |

#### RES: Body

| 필드명                 | 타입            | 설명                                     | 비고 |
| :--------------------- | :-------------- | :--------------------------------------- | ---- |
| `id`                   | `number`        | 문제의 고유 식별자                       |      |
| `question`             | `object`        | 문제의 다국어 질문 정보                  |      |
| `question.kr`          | `string`        | 한국어 문제 문장 (마크다운 문법)         |      |
| `question.en`          | `string`        | 영어 문제 문장 (마크다운 문법)           |      |
| `choices`              | `array`         | 선택지 목록                              |      |
| `choices[].id`         | `number`        | 선택지 고유 식별자                       |      |
| `choices[].label`      | `string`        | 선택지 식별용 라벨 (예: A, B, C, D, ...) |      |
| `choices[].text`       | `object`        | 선택지의 다국어 내용                     |      |
| `choices[].text.kr`    | `string`        | 한국어 선택지 내용 (마크다운 문법)       |      |
| `choices[].text.en`    | `string`        | 영어 선택지 내용 (마크다운 문법)         |      |
| `choices[].is_correct` | `boolean`       | 정답 여부                                |      |
| `answer`               | `object`        | 정답 정보                                |      |
| `answer.choice_ids`    | `array<number>` | 정답에 해당하는 선택지 ID 목록           |      |
| `answer.labels`        | `array<string>` | 정답 선택지의 라벨 목록                  |      |
| `explanation`          | `string`        | 문제 해설 (마크다운 문법)                |      |
| `total_question_count` | `number`        | 전체 문제 수                             |      |

**예시 Response**

```json
{
  "id": 1,
  "question": {
    "kr": "한 회사가 여러 대륙의 도시에서 온도, 습도, 기압 데이터를 수집하고 있습니다. ...",
    "en": "A company collects data for temperature, humidity, and atmospheric pressure in cities across multiple continents. ..."
  },
  "choices": [
    {
      "id": 1,
      "label": "A",
      "text": {
        "kr": "대상 S3 버킷에서 **S3 Transfer Acceleration**을 활성화합니다. ...",
        "en": "Turn on S3 Transfer Acceleration on the destination S3 bucket. ..."
      },
      "is_correct": true
    },
    {
      "id": 2,
      "label": "B",
      "text": {
        "kr": "각 사이트에서 데이터를 가장 가까운 리전의 S3 버킷으로 ...",
        "en": "Upload the data from each site to an S3 bucket in the closest ..."
      },
      "is_correct": false
    },
    {
      "id": 3,
      "label": "C",
      "text": {
        "kr": "매일 **AWS Snowball Edge Storage Optimized** 장치를 사용하여 각 사이트에서 ...",
        "en": "Schedule AWS Snowball Edge Storage Optimized ..."
      },
      "is_correct": false
    },
    {
      "id": 4,
      "label": "D",
      "text": {
        "kr": "각 사이트에서 데이터를 가장 가까운 리전의 Amazon EC2 인스턴스로 ...",
        "en": "Upload the data from each site to ..."
      },
      "is_correct": false
    }
  ],
  "answer": {
    "choice_ids": [1],
    "labels": ["A"]
  },
  "explanation": "- **S3 Transfer Acceleration (TA)** 는 전 세계...",
  "total_question_count": 50
}

```

### 퀴즈 북마크

| HTTP Method   | POST                           |
| ------------- | ------------------------------ |
| URL           | /saa/quiz/{quiz_id}/bookmark   |
| Description   | quiz_id에 해당하는 문제 북마크 |
| Authorization | O                              |

#### REQ: Headers

| 항목          | 설명                      | 필수 | 예시                  |
| ------------- | ------------------------- | ---- | --------------------- |
| Authorization | Bearer 타입의 액세스 토큰 | O    | Bearer {access_token} |
| Content-Type  | 요청 본문 형식            | O    | application/json      |

#### REQ: Path Variable

| 필드    | 타입   | 설명               | 필수 | 예시          |
| ------- | ------ | ------------------ | ---- | ------------- |
| quiz_id | number | 문제의 고유 식별자 | O    | 1 이상의 정수 |

#### REQ: Body

| 필드      | 타입     | 설명                   | 필수 | 예시           |
| --------- | -------- | ---------------------- | ---- | -------------- |
| `email`   | `string` | 로그인된 사용자 이메일 | O    | user@email.com |
| `user_id` | `number` | 사용자 고유 식별자     | O    | 1 이상의 정수  |

#### RES: Body

| 필드          | 타입     | 설명                                |
| ------------- | -------- | ----------------------------------- |
| `email`       | `string` | 로그인된 사용자 이메일              |
| `user_id`     | `number` | 사용자 고유 식별자                  |
| `question_id` | `number` | 북마크 수행 대상 문제의 고유 식별자 |
| `status`      | `string` | "added" or "removed"                |

**예시 Response**

```json
{
  "status": "added",
  "question_id": 789,
  "email": "user@email.com",
  "user_id": 2
}
```

## Lambda 함수 및 레이어

### Function: getUserInfo

- **역할**: 요청 헤더에 포함된 액세스 토큰을 기준으로 Cognito 사용자 풀에서 사용자 데이터를 조회하고 데이터베이스에서 북마크 리스트를 조회한 뒤 응답
- **트리거**: API Gateway: `GET https://api.eello.site/saa/user`
- **런타임/아키텍처**: Python 3.13/arm64
- **입/출력**: [사용자 정보 조회](#사용자-정보-조회) 참조
- **관련 리소스**
  - [Lambda: getUserInfoFromCognito](#function-getuserinfofromcognito)
  - [Lambda: getUserInfoFromDB](#function-getuserinfofromdb)
- **VPC/Subnet/보안 그룹**: X
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AWSLambdaBasicExecutionRole - 고객 관리형
  - InvokeLambdaFunction - 고객 인라인(인프라 인라인 정책 생성)
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "VisualEditor0",
          "Effect": "Allow",
          "Action": "lambda:InvokeFunction",
          "Resource": [
            "arn:aws:lambda:ap-northeast-2:{계정 ID}:function:getUserInfoFromCognito",
            "arn:aws:lambda:ap-northeast-2:{계정 ID}:function:getUserInfoFromDB"
          ]
        }
      ]
    }
    ```

### Function: getUserInfoFromCognito

- **역할**: 액세스 토큰으로 Cognito 사용자 풀에서 사용자 이메일 조회
- **트리거**: [Lambda: getUserInfo](#function-getuserinfo)
- **런타임/아키텍처**: Python 3.13/arm64
- **입력**
  ```json
  {
    "access_token": "access_token_value"
  }
  ```
- **출력**
  ```json
  {
    "email": "user@email.com"
  }
  ```
- **관련 리소스**
  - Cognito
- **VPC/Subnet/보안 그룹**: X
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AmazonCognitoReadOnly - AWS 관리형(정책 연결)

### Function: getUserInfoFromDB

- **역할**: 사용자 이메일 입력받아 사용자가 데이터베이스에 등록되지 않았다면 등록, 데이터베이스 기준 북마크 리스트를 포함한 사용자 정보 리턴
- **트리거**: [Lambda: getUserInfo](#function-getuserinfo)
- **런타임/아키텍처**: Python 3.13/arm64
- **Layer**: [mysql-access-layer](#layer-mysql-access-layer)
- **입력**
  ```json
  {
    "email": "user@email.com"
  }
  ```
- **출력**
  ```json
  {
  	"id": 1, // 사용자 고유 식별자
  	"email": "user@email.com",
  	"bookmarked_question_ids": [1, 2, 3, ...], // 사용자가 지정한 북마크 문제 고유 식별자 리스트
  	"created": true // 데이터베이스에 새롭게 등록되었다면 true, 기존에 존재했으면 false
  }
  ```
- **관련 리소스**
  - RDS
  - Systems Manager Parameter Store - RDS 접속하기 위한 자격 증명 조회
- **VPC**: 기본 제공 VPC
- **Subnet**: `private-subnet-a(ap-northeast-2a)`, `private-subnet-b(ap-northeast-2b)`
- **보안 그룹**: `lambda-private`
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AmazonSSMReadOnlyAccess - AWS 관리형(정책 연결)
  - AWSLambdaVPCAccessExecutionRole - AWS 관리형(정책 연결)

### Function: getCognitoJWT

- **역할**: 요청 본문의 `grant_type`에 따라 액세스/리프레시 토큰을 발급하거나, 액세스 토큰 재발급 수행
- **트리거**: API Gateway: `POST https://api.eello.site/oauth2/token`
- **런타임/아키텍처**: Python 3.13/arm64
- **입/출력**: [JWT 발급/재발급](#jwt-발급재발급) 참조
- **관련 리소스**
  - Cognito
- **VPC/Subnet/보안 그룹**: X
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)

### Function: getQuiz

- **역할**: PathVariable에 포함된 문제 고유 식별자(`quiz_id`)에 대한 문제 정보 조회
- **트리거**: API Gateway: `GET https://api.eello.site/saa/quiz/{quiz_id}`
- **런타임/아키텍처**: Python 3.13/arm64
- **Layer**: [mysql-access-layer](#layer-mysql-access-layer)
- **입/출력**: [퀴즈 조회](#퀴즈-조회) 참조
- **관련 리소스**
  - RDS
  - Systems Manager Parameter Store - RDS 접속하기 위한 자격 증명 조회
- **VPC**: 기본 제공 VPC
- **Subnet**: `private-subnet-a(ap-northeast-2a)`, `private-subnet-b(ap-northeast-2b)`
- **보안 그룹**: `lambda-private`
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AmazonRDSReadOnlyAccess - AWS 관리형(정책 연결)
  - AmazonSSMReadOnlyAccess - AWS 관리형(정책 연결)
  - AWSLambdaVPCAccessExecutionRole - AWS 관리형(정책 연결)

### Function: bookmarkQuiz

- **역할**: PathVariable에 포함된 문제 고유 식별자(`quiz_id`)에 대한 문제 북마크 설정/해제 요청을 워커에 전달
- **트리거**: API Gateway: `POST https://api.eello.site/saa/quiz/{quiz_id}/bookmark`
- **런타임/아키텍처**: Python 3.13/arm64
- **입/출력**: [퀴즈 북마크](#퀴즈-북마크) 참조
- **관련 리소스**
  - [Lambda: bookmarkQuizWorker](#function-bookmarkquizworker)
- **VPC/Subnet/보안 그룹**: X
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AWSLambdaVPCAccessExecutionRole - AWS 관리형(정책 연결)
  - InvokeLambdaFunction - 고객 인라인(인프라 인라인 정책 생성)
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "VisualEditor0",
          "Effect": "Allow",
          "Action": "lambda:InvokeFunction",
          "Resource": [
            "arn:aws:lambda:ap-northeast-2:{계정 ID}:function:bookmarkQuizWorker",
            "arn:aws:lambda:ap-northeast-2:{계정 ID}:function:getUserInfoFromCognito"
          ]
        }
      ]
    }
    ```

### Function: bookmarkQuizWorker

- **역할**: 사용자 지정 문제에 대한 북마크 설정/해제(토글 방식)
- **트리거**: [Lambda: bookmarkQuiz](#function-bookmarkquiz)
- **런타임/아키텍처**: Python 3.13/arm64
- **Layer**: [mysql-access-layer](#layer-mysql-access-layer)
- **입력**
  ```json
  {
    "email": "user@email.com",
    "user_id": 1, // 사용자 고유 식별자
    "quiz_id": 1 // 문제 고유 식별자
  }
  ```
- **출력**
  ```json
  {
    "question_id": 1, // 문제 고유 식별자
    "email": "user@email.com",
    "user_id": 1, // 사용자 고유 식별자,
    "status": "added" // 북마크 설정 시 added, 해제 시 removed
  }
  ```
- **관련 리소스**
  - RDS
  - Systems Manager Parameter Store - RDS 접속하기 위한 자격 증명 조회
- **Subnet**: `private-subnet-a(ap-northeast-2a)`, `private-subnet-b(ap-northeast-2b)`
- **보안 그룹**: `lambda-private`
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AmazonSSMReadOnlyAccess - AWS 관리형(정책 연결)
  - AWSLambdaVPCAccessExecutionRole - AWS 관리형(정책 연결)

### Function: saveQuiz

- **역할**: 문제 정리본(마크다운 파일)을 파싱해서 데이터베이스에 저장 후 결과 알림을 위한 SNS에 알림 생성
- **트리거**: SQS(name: `saa-question-upload-sqs.fifo`)
- **런타임/아키텍처**: Python 3.13/arm64
- **Layer**: [mysql-access-layer](#layer-mysql-access-layer)
- **입력**: S3 Put 이벤트 JSON 형식
- **출력**
  ```json
  {
    "questions": 20, // 저장된 문제 레코드 수
    "choices": 80, // 저장된 선택지 레코드 수
    "answers": 20 // 저장된 정답 레코드 수
  }
  ```
- **관련 리소스**
  - S3
  - SQS
  - RDS
  - Systems Manager Parameter Store
  - SNS
- **Subnet**: `private-subnet-a(ap-northeast-2a)`, `private-subnet-b(ap-northeast-2b)`
- **보안 그룹**: `lambda-private`
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)
  - AmazonSSMReadOnlyAccess - AWS 관리형(정책 연결)
  - AWSLambdaVPCAccessExecutionRole - AWS 관리형(정책 연결)
  - AmazonS3ReadOnlyAccess - AWS 관리형(정책 연결)
  - AmazonSNSFullAccess - AWS 관리형(정책 연결)
  - AWSLambdaSQSQueueExecutionRole - AWS 관리형(정책 연결)

### Function: alertQuizSavingResult

- **역할**: SNS의 [Lambda: saveQuiz](#function-savequiz) 결과 알림용 토픽을 구독해 저장 결과를 디스코드 웹훅으로 메시징
- **트리거**: SNS(topic: `saa-save-quiz-result-discord-alerts`)
- **런타임/아키텍처**: Python 3.13/arm64
- **입력**: SNS Topic Notification 이벤트 JSON 형식
- **출력**: none
- **관련 리소스**
  - SNS
- **VPC/Subnet/보안 그룹**: X
- **실행 역할**
  - AWSLambdaBasicExecutionRole - 고객 관리형(자동 생성)

### Layer: mysql-access-layer

- **역할**: RDS 접근을 위한 공통 PyMySQL 라이브러리
- **런타임/아키텍처**: Python 3.13/arm64

## 인증 흐름(Cognito 연동 방식)

### 자격 증명 제공자

- `Google`

### 액세스/리프레시 토큰 발급

<img width="828" alt="image" src="https://github.com/user-attachments/assets/c0fad99c-1309-4f78-8e47-caebf792f698" />

### 액세스 토큰 재발급

<img width="827" alt="image" src="https://github.com/user-attachments/assets/d2e4e5f5-a40f-4400-9004-024ba1bf6d00" />

# Database Design

## ERD 다이어그램

<img width="848" alt="image" src="https://github.com/user-attachments/assets/fae45174-e9d7-4d61-853d-67d39bdcdb64" />