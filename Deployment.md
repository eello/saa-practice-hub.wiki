# Deployment

## 배포 절차(CI/CD 파이프라인)

### Frontend

#### 파이프라인

<img width="634" alt="image" src="https://github.com/user-attachments/assets/497f1c50-78dd-4b7b-9b09-02f281df6aa6" />

#### Github Action Workflow

> 사용된 Action Secret은 [Github Repository Actions secrets and variables](#github-repository-actions-secrets-and-variables) 참조

```yml
name: Build and Deploy Frontend

on:
  push:
    branches: [main]
    paths:
      - 'saa-quiz-front/**'
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
          cache-dependency-path: saa-quiz-front/package-lock.json

      - name: Install dependencies
        working-directory: saa-quiz-front
        run: npm ci

      - name: Build frontend
        working-directory: saa-quiz-front
        env:
          VITE_COGNITO_DOMAIN: ${{ secrets.COGNITO_DOMAIN }}
          VITE_COGNITO_CLIENT_ID: ${{ secrets.COGNITO_CLIENT_ID }}
          VITE_COGNITO_REDIRECT_URI: ${{ secrets.COGNITO_REDIRECT_URI }}
          VITE_COGNITO_SCOPE: ${{ secrets.COGNITO_SCOPE }}
        run: npm run build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Upload build artifacts to S3 root
        env:
          S3_BUCKET: ${{ secrets.S3_BUCKET_NAME }}
        run: |
          aws s3 sync saa-quiz-front/dist "s3://${S3_BUCKET}/" \
            --delete \
            --exclude "question/*"

      - name: Invalidate CloudFront cache
        if: success()
        env:
          DISTRIBUTION_ID: ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }}
        run: |
          aws cloudfront create-invalidation \
            --distribution-id "$DISTRIBUTION_ID" \
            --paths '/*'
```

#### Github Action 실행을 위한 AWS 역할에 필요한 권한 정책

- AmazonS3FullAccess - AWS 관리형(정책 연결)
- AllowCloudFrontInvalidation - 고객 인라인(인라인 정책 생성)
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "VisualEditor0",
        "Effect": "Allow",
        "Action": ["cloudfront:ListInvalidations", "cloudfront:GetInvalidation", "cloudfront:CreateInvalidation"],
        "Resource": "*"
      }
    ]
  }
  ```

### 문제 업로드

#### 파이프라인

<img width="728" alt="image" src="https://github.com/user-attachments/assets/fc8b35ea-bc70-4fb3-aaa3-fc7609fdc3c1" />

1. 정해진 형식으로 정리된 문제 정리 마크다운 파일을 깃허브 레포지토리의 정해진 경로에 푸시
2. 깃허브 액션 실행 - 정해진 경로에 새로운 파일이 업로드 됐을 시 해당 파일을 Amazon S3에 업로드
3. S3에서 PutObject 이벤트 발생
4. EventBridge가 문제 저장을 위한 Lambda 트리거를 위해 SQS FIFO 큐로 이벤트 발행
5. Lambda에서 문제 정리 마크다운 파일을 S3로부터 읽어 파싱 후 Amazon RDS(MySQL)에 저장
6. 저장 결과를 SNS의 정해진 topic에 알림
7. 해당 topic을 구독하고 있는 Lambda가 Discord 웹훅으로 메시지 전달

#### Github Action Workflow

> 사용된 Action Secret은 [Github Repository Actions secrets and variables](#github-repository-actions-secrets-and-variables) 참조

```yml
name: Upload newly added SAA-C03 markdown files to S3

on:
  push:
    branches: [main]
    paths:
      - 'quiz-smrys/SAA-C03*.md'
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  upload:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Detect newly added files
        id: changed
        uses: tj-actions/changed-files@v45
        with:
          files: |
            quiz-smrys/SAA-C03*.md
          since_last_remote_commit: true
          json: true

      - name: Upload newly added files to S3
        if: steps.changed.outputs.added_files != '[]'
        run: |
          echo "🆕 Newly added files detected:"
          echo "${{ steps.changed.outputs.added_files }}" | jq -r '.[]' | while read file; do
            echo "📤 Uploading $file to S3..."
            aws s3 cp "$file" "s3://${{ secrets.S3_BUCKET_NAME }}/question/$file"
          done
```

#### Github Action 실행을 위한 AWS 역할에 필요한 권한 정책

- AmazonS3FullAccess - AWS 관리형(정책 연결)

## Secrets 관리

### Systems Manager Parameter Store

| 이름             | 유형         | 설명                                                |
| ---------------- | ------------ | --------------------------------------------------- |
| /rds/db_host     | String       | 데이터베이스 주소                                   |
| /rds/db_name     | String       | 데이터베이스 이름                                   |
| /rds/db_password | SecureString | 데이터베이스 비밀번호 - KMS 기본 AWS 관리형 키 사용 |
| /rds/db_user     | String       | 데이터베이스 접속 사용자 이름                       |

### Github Repository Actions secrets and variables

| 이름                       | 설명                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------- |
| AWS_REGION                 | 배포될 AWS 리전                                                                       |
| AWS_ROLE_ARN               | Action에서 AWS 리소스에 접근할 수 있는 AWS IAM 역할의 ARN                             |
| CLOUDFRONT_DISTRIBUTION_ID | 프론트엔드가 배포되어있는 CloudFront의 배포 ID                                        |
| COGNITO_CLIENT_ID          | 서비스가 사용하는 Cognito 사용자 풀의 앱 클라이언트 ID, React 빌드 시 환경변수로 주입 |
| COGNITO_DOMAIN             | 서비스가 사용하는 Cognito 사용자 풀의 도메인 주소, React 빌드 시 환경변수로 주입      |
| COGNITO_REDIRECT_URI       | 로그인 시 인증 코드를 전달받을 Redirect URI, React 빌드 시 환경변수로 주입            |
| COGNITO_SCOPE              | 토큰에 포함될 Scope, React 빌드 시 환경변수로 주입                                    |
| S3_BUCKET_NAME             | React 빌드 결과물과 문제 정리본이 업로드될 S3 버킷 이름                               |

## Lambda 환경 변수 목록

| 함수 이름              | 환경 변수 키              | 설명                                                                                 |
| ---------------------- | ------------------------- | ------------------------------------------------------------------------------------ |
| saveQuiz               | SAVE_RESULT_SNS_TOPIC_ARN | 문제 저장 결과를 게시할 SNS 토픽의 ARN                                               |
| alertsQuizSavingReuslt | DISCORD_WEBHOOK_URL       | 문제 저장 결과를 알릴 Discord 웹훅 URL                                               |
| getCognitoJWT          | COGNITO_CLIENT_ID         | 서비스가 사용하는 Cognito 사용자 풀의 앱 클라이언트 ID, Github Actions Secret과 동일 |
|                        | COGNITO_DOMAIN            | 서비스가 사용하는 Cognito 사용자 풀의 도메인 주소, Github Actions Secret과 동일      |
|                        | COGNITO_SCOPE             | 토큰에 포함될 Scope, Github Actions Secret과 동일                                    |
