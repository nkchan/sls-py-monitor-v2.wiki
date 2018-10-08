Welcome to the sls-py-monitor-v2 wiki!

注意: 現在,sls webmonitorの監視対象のサイトを追加，削除した際に，ページが最新の状態に読み込まれない状態です．各自ページを再読み込みしていただくよう，お願いします．(LambdaのFunctionは正常に動いています)

# REAME.ME 日本語版(簡易的)
## 1. Serverlessのセットアップ
### deploy
```
$ pwd -> /home/yourname/sls-py-monitor-v2
$ cd sls-dir
$ sh requirements.sh
$ sls deploy

```

これでセットアップは終わりです．
### memo
awsのそれぞれのサービスを確認して，以下のidなどをメモしておいてください．

```
- bucket name
   - project name-bucket-stage
- api gateway
   'https://xxxxxx.execute-api.ap-northeast-1.amazonaws.com'
- Cognito
   - USER_Pool_ID
   - APP_CLIENT_ID
   - IDENTITY_POOL_ID
```
### cognito
Webアプリケーション上からログインユーザを作ることができないので，コマンドで対応

ユーザ作成
```
$ aws cognito-idp sign-up \
  --region YOUR_COGNITO_REGION \
  --client-id YOUR_COGNITO_APP_CLIENT_ID \
  --username admin@example.com \
  --password Passw0rd!
```

確認用(?)(管理者権限でsignupを許可でもしてると思います)
```
$ aws cognito-idp admin-confirm-sign-up \
  --region YOUR_COGNITO_REGION \
  --user-pool-id YOUR_COGNITO_USER_POOL_ID \
  --username admin@example.com
```
 
### SNS 
AWSのコンソールから登録してください

サーバレス編終了

## Reactの設定
### reactのbuild

```
$ pwd -> /home/yourname/sls-py-monitor-v2/react-dir
$ npm install
$ npm build  
```

### S3 bucketのポリシー変更

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::'yourbucketname'/*"
        }
    ]
}

```

### S3のCORS変更

```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <MaxAgeSeconds>3000</MaxAgeSeconds>
    <AllowedHeader>*</AllowedHeader>
</CORSRule>
</CORSConfiguration>
```

### S3 hosting設定
コンソールからお願いします

### react config書き換え

```
$ mv config.js.default config.js
```

この名前を変更したファイルの中身を変更します

```
export default {
  s3: {
    REGION: "ap-northeast-1",
    BUCKET: "zzzzz"
  },
  apiGateway: {
    REGION: "ap-northeast-1",
    URL: "https://xxxxxx.execute-api.ap-northeast-1.amazonaws.com",
    STAGE: "xxx"
  },
  cognito: {
    REGION: "ap-northeast-1",
    USER_POOL_ID: "aaaaaaaaa",
    APP_CLIENT_ID: "ccccccccccccccccccc",
    IDENTITY_POOL_ID: "ap-northeast-1:zzzzzzz-zzzzz-zzzz-zzzz-zzzzzz"
  }
};
```

### deploy

```
$ aws s3 sync build/ s3://YOUR_S3_DEPLOY_BUCKET_NAME 
```

以上です