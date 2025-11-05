# Infrastructure

## 📚 목차
- [[Overview]]
- [[System Architecture]]
- [[Infrastructure]]
- [[Service Design]]
- [[Deployment Pipeline]]

## Region

- ap-northeast-2(서울)

## VPC/Subnet 구조

```
VPC(default): 172.31.0.0/16
├── ap-norteast-2a
│   ├── public subnet(default) - 172.31.0.0/20
│   └── private subnet(private-subnet-a) - 172.31.64.0/20
│       ├── Lambda Functions
│       │   ├── getQuiz(HA)
│       │   ├── getuserInfoFromDB(HA)
│       │   ├── bookmarkQuizWorker(HA)
│       │   └── saveQuestion(HA)
│       ├── RDS(복제)
│       └── VPC Endpoint
│           ├── vpce-ssm-interface
│           ├── vpce-ec2messages-interface
│           ├── vpce-ssmmessages-interface
│           └── vpce-sns-interface
├── ap-norteast-2b
│   ├── public subnet(default) - 172.31.16.0/20
│   └── private subnet(private-subnet-a) - 172.31.80.0/20
│       ├── Lambda Functions
│       │   ├── getQuiz(HA)
│       │   ├── getuserInfoFromDB(HA)
│       │   ├── bookmarkQuizWorker(HA)
│       │   └── saveQuestion(HA)
│       ├── RDS
│       └── VPC Endpoint
│           ├── vpce-ssm-interface
│           ├── vpce-ec2messages-interface
│           ├── vpce-ssmmessages-interface
│           └── vpce-sns-interface
├── ap-norteast-2c
│   └── public subnet(default) - 172.31.32.0/20
└── ap-norteast-2d
    └── public subnet(default) - 172.31.48.0/20
```

## VPC Endpoint 목록 및 목적

| VPC 이름                   | 유형      | 서비스                                   | 서브넷/라우팅 테이블               | 설명                                                               |
| -------------------------- | --------- | ---------------------------------------- | ---------------------------------- | ------------------------------------------------------------------ |
| vpce-ssm-interface         | interface | com.amazonaws.ap-northeast-2.ssm         | private-subnet-a, private-subnet-b | Lambda → Systems Manager Paramter Store 조회                       |
| vpce-ec2messages-interface | interface | com.amazonaws.ap-northeast-2.ec2messages | private-subnet-a, private-subnet-b | 데이터베이스 관리용 EC2에 Systems Manager Session Manager으로 접속 |
| vpce-ssmmessages-interface | interface | com.amazonaws.ap-northeast-2.ssmmessages | private-subnet-a, private-subnet-b | 데이터베이스 관리용 EC2에 Systems Manager Session Manager으로 접속 |
| vpce-sns-interface         | interface | com.amazonaws.ap-northeast-2.sns         | private-subnet-a, private-subnet-b | Lambda에서 SNS에 알림 발행 및 소비                                 |
| vpce-s3-gateway            | gateway   | com.amazonaws.ap-northeast-2.s3          | private-rt                         | Lambda → S3 접근                                                   |

## 라우팅 테이블 구성

| 라우팅 테이블 | 서브넷                             | 목적지        | 대상            | 설명                 |
| ------------- | ---------------------------------- | ------------- | --------------- | -------------------- |
| private-rt    | private-subnet-a, private-subnet-b | pl-7...       | vpce-s3-gateway | S3 프라이빗 접근     |
|               |                                    | 172.31.0.0/16 | local           | VPC 내부 서브넷 통신 |