# 概要
- Open APIの仕様書(ymlファイル)を元にダミーのデータを返すAPIを起動させる方法
- 元になるAPI仕様書はこちら
  - https://github.com/YukiOnishi1129/nextjs-output-with-api-openapi/blob/main/api-server/openapi/openapi-spec.yaml


## 環境構築

### 1. Open API用のコンテナを起動

```
// open api用のdocker関連のディレクトリに移動
cd open-api

// docker imageをビルド
docker-compose build


// コンテナを起動
docker-compose up -d
```

- 下記URLのポートでAPIに接続できる

http://localhost:4010

## ダミーAPIを用いたフロントエンドの環境構築
- バックエンドのAPIではなく、OpenAPIのダミーAPIを用いてフロント開発したい場合の環境構築方法

### 1. ダミーAPIを起動させる
- 上記記載のやり方

### 2. フロントエンドを起動させる

````
// web-frontのディレクトリに移動
cd web-front

// フロントアプリを起動
npm run dev:openapi

※上記コマンドでフロントエンド側のAPIのURLを「http://localhost:4010」にして起動させるようにしている
APIの向き先をダミーAPIにするコマンド
````

下記URLにアクセス
- http://localhost:3000


注: 認証チェックのダミーAPIがからなずトークンを返すようにしているので、ログイン、会員登録にはアクセスできないようになってます。
バックエンド開発のメインはTodo機能などのログイン後の機能になるので、そこの開発を想定しています。

