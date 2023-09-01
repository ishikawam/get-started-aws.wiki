下記をrootアカウントで作業します。

## MFAの設定

https://us-east-1.console.aws.amazon.com/iamv2/home

## 請求コンソールへのアクセス権の付与

初期ではrootアカウントでしかBillingを見れないので、これから作るadministratorでも見れるようにします。

<img width="445" alt="image" src="https://github.com/ishikawam/get-started-aws/assets/1132355/4c44285c-697c-47b0-bfd3-39b510710891">

https://console.aws.amazon.com/billing/home?#/account

`IAM user and role access to Billing information`
で
`Activate IAM Access`
にチェック。

## IAM Identity Center で administratorグループの作成

### Group を作成

administrator

### AWS account を作成

選択して `Assign users or groups`

### Permission sets

Session duration を設定

### Settings

Maximum session duration を設定

## administrator ユーザーの作成
