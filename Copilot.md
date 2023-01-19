# AWS Copilot の考え方
https://aws.amazon.com/jp/builders-flash/202212/apprunner-deploy-copilot-cli/?awsf.filter-name=*all
![image](https://user-images.githubusercontent.com/26809782/213391899-04cf5cc0-1966-4719-a52e-334c281c3003.png)

# Copilotを用いてデプロイした結果のAWSアーキテクチャ
https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/latest/patterns/deploy-a-clustered-application-to-amazon-ecs-by-using-aws-copilot.html
![image](https://user-images.githubusercontent.com/26809782/213385568-7a688e79-93e1-49bd-95aa-ac6de9100b25.png)

## 料金について
https://github.com/myantyuWorld/template-vue-frontend/issues/12#issue-1535928263

## AWS Copilot CLI
https://aws.github.io/copilot-cli/ja/docs/overview/

## Copilotチートシート
### init
※ 最初の１回だけでOK.  
※ 試しに作って、ローカルにcopilotディレクトリがある状態でまたやると、作成済みのmanifest.ymlを使って作成できる
```
copilot init -n {name}
```

### deploy
https://aws.github.io/copilot-cli/ja/docs/commands/svc-deploy/.   
manifest.ymlや、ソースを変更したら、これを実行することで、最新化できる
```
copilot svc deploy
```

### log
https://aws.github.io/copilot-cli/docs/commands/svc-logs/
```
copilot svc logs --follow
```



## CI/CD パイプラインを自動的に構築し、Git リポジトリへのコードのプッシュだけでデプロイできるようにする
https://qiita.com/methimo/items/bd08ec0766dfa739e922#3-codepipeline%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%A6cicd%E3%81%A3%E3%81%BD%E3%81%8F%E3%81%99%E3%82%8B

---

## AWS Copilot のご紹介
https://aws.amazon.com/jp/blogs/news/introducing-aws-copilot/

## AWS Copilot によるコンテナアプリケーションの自動デプロイ
https://aws.amazon.com/jp/blogs/news/automatically-deploying-your-container-application-with-aws-copilot/