# WEB領収証発行予約システム

## デモ
[公開デモ](https://kvitanco.github.io/customer_publish_sample/)で、利用約款への同意から入力、確認、完了まで試せます。デモの入力内容はブラウザー内で処理し、領収証の発行やメール送信は行いません。

## 利用について
実際に領収証を発行するには、[Kvitanco Invoice](https://invoice.kvitanco.biz/)への登録が必要です。

- **サービス概要**: https://kvitanco.biz/services/kvitanco-invoice
- **登録ページ**: https://invoice.kvitanco.biz/
- **利用料金**: 無料

Kvitanco Invoiceは無料で利用できるWEB領収証発行サービスです。ぜひご活用ください。

## 概要
お客様がWEB上からセルフで領収証発行を予約できる静的Webアプリです。

- TypeScript + Vite構成（静的ファイルをそのままレンタルサーバーへ配置可能）
- 合計のみを入力し、税額/小計はクライアントで自動計算
- 利用場所・宛名・メールアドレス・取引日時の全項目を必須入力
- 電話番号は取得せず、メールアドレスを基軸に受付
- 利用約款は `public/terms.md` のMarkdownをレンダリングして表示
- 店舗IDやAPIキーはViteの環境変数経由で注入し、リポジトリには平文を残さない

## 開発・ビルド方法

```sh
cp .env.example .env.local   # 環境変数を設定（ファイルはgitignore済み）
npm install
npm run dev                  # ローカル確認
npm run build                # 静的ファイルを生成（dist/）
```

`dist/`配下に静的ファイルが出力されます。`npm run preview` で最終確認も可能です。

## 環境変数の設定

`.env.local`（Gitにコミットされません）に以下を設定してください。雛形は `.env.example` を参照します。

```dotenv
VITE_API_ENDPOINT=https://...
VITE_SHOP_ID=your-shop-id # loginのメールアドレス
VITE_API_KEY=your-api-key #管理画面から出力できるAPIキー
VITE_TAX_MODE=inclusive   # inclusive | exclusive | none
VITE_TAX_RATE=10
```

Vite の `VITE_` 変数は配信する JavaScript から閲覧できます。実発行用の API キーを公開サイトで使う場合は、キーをサーバー側で管理し、ブラウザーからはそのサーバーを経由して発行をリクエストしてください。

## GitHub Pages へのデプロイ例

`vite.config.ts` の `base: './'` により、リポジトリ配下（`https://<user>.github.io/<repo>/`）でも相対パスで動作します。GitHub Pages の公開ビルドは `VITE_DEMO_MODE=true` で動作し、API キーは不要です。設定手順は [GitHub Pages デプロイ設定ガイド](.github/GITHUB_PAGES.md) を参照してください。

```yaml
name: Deploy
on:
  push:
    branches: [ master ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
        env:
          VITE_DEMO_MODE: 'true'
          VITE_TAX_RATE: '0'
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

  ## S3 + CloudFront へのデプロイ（CloudFormation）

  SPA一式をAmazon S3/CloudFrontで配信するためのテンプレートを [infra/cloudfront-s3-stack.yaml](infra/cloudfront-s3-stack.yaml) に用意しています。既存バケットがなくてもスタック作成時に自動的にS3/CloudFrontを作成します。

  1. ビルド
    ```sh
    npm run build
    ```
  2. CloudFormationスタックの作成／更新（`SiteBucketName` や `LogsBucketName` は空欄にするとAWS側で一意の名前が採番されます）
    ```sh
    aws cloudformation deploy \
      --stack-name kvitanco-receipt-hosting \
      --template-file infra/cloudfront-s3-stack.yaml \
      --capabilities CAPABILITY_NAMED_IAM \
      --parameter-overrides SiteBucketName="" LogsBucketName="" PriceClass=PriceClass_100 CertificateArn=""
    ```
  3. 成功後、Outputsに表示される `SiteBucketNameOutput` を使って静的ファイルをアップロードします。
    ```sh
    aws s3 sync dist/ s3://<SiteBucketNameOutput>/ --delete
    ```
  4. 変更を即時反映したい場合はCloudFrontディストリビューションを無効化せず、Invalidationを発行します。
    ```sh
    aws cloudfront create-invalidation \
      --distribution-id <CloudFrontDistributionId> \
      --paths "/*"
    ```

  テンプレートにはCloudFront Origin Access Identity、S3バケットポリシー、ログ保存バケット、SPA向けの 403/404 → index.html リダイレクトなどが含まれています。バケットや証明書を既存のものに合わせたい場合はパラメーターを指定してください。

## ディレクトリ構成（抜粋）

- `index.html`
- `src/main.ts`
- `src/env.ts`
- `src/style.css`
  - `infra/cloudfront-s3-stack.yaml`
- `public/terms.md`
- `.env.example`

本番用の `.env.local` はコミットしないように注意してください。
