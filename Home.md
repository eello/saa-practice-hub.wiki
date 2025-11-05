# 목차

- [Overview](#overivew)
- [[System-Architecture]]
- [[Infrastructure]]
- [[Service-Design]]
- [[Deployment]]

# Overivew

## SPH (SAA Practice Hub)

AWS Solutions Architect Associate(C03) 자격증의 한국어로 번역된 약 1010개의 문제 덤프들을 풀어볼 수 있는 서비스

## 핵심 목표

- 한글로 번역된 문제 덤프를 풀어보면서 SAA 자격증 취득을 위한 공부
- 자격증 공부를 하면서 알게된 서비스들을 최대한 활용해서 Serverless 서비스를 구현

## 주요 기능 요약

### 3가지 문제 풀이 모드

- 순서대로
- 무작위로
- 북마크만

### 문제풀이

- 선택지 클릭 시 정답 및 해설 표시
- 북마크: 틀린 문제나 복습할 문제를 저장
- 키보드 단축키
  - 선택지: A-`1`, B-`2`, C-`3`, D-`4`, E-`5`, F-`6`
  - 문제 이동: 이전문제-`Q`, 다음문제-`E`
  - 북마크 토글: `Spacebar`

### 한글/영문 문제 제공

- 기본적으로 GPT-5 한글 번역본 제공
- 정확성을 위해 영문 원문 문제도 함께 확인 가능

## 사용 기술 요약

### 프론트엔드

- 프레임워크: React
- 배포: S3 + CloudFront
- AI Agent: Codex CLI
- CI/CD: Github Actions

### AWS Serverless 백엔드

- 코드 실행: Lambda
- 인증 및 사용자 관리: Cognito
- API 배포: API Gateway REST API
- 데이터베이스: RDS MySQL
  - 자격 증명 관리: Systems Manager Parameter Store
  - 접근 관리: EC2 + Systems Manager Session Manager

### 문제 자동 배포

- Github Actions
- S3
- EventBridge
- SQS
- Lambda
- SNS
- Discord
