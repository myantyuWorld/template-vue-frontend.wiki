## AWSコンソール(コンテナ）から、バケットを作成する
```
$ docker-compose run --rm aws-cli-container /bin/bash
$ aws s3 mb s3://bucket-name
```
## バケットポリシー設定
- 読み取りだけ、許可する
- バケットポリシージェネレータで作成可能
```
{
    "Version": "2012-10-17",
    "Id": "Policy1673238767769",
    "Statement": [
        {
            "Sid": "hogehogehogehoge",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::{HOGEHOGE}/*"
        }
    ]
}
```

## frontendコンテナに入り、App buildする
```
$ yarn build // app build
```

## S3 upload
```
$ aws s3 cp frontend/vite_fast/dist s3://{HOGEHOGE}/ --recursive
```