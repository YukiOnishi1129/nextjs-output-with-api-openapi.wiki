# API仕様書の確認方法

ブラウザ上にAPI仕様を表示させる方法

- 表示するAPI仕様書のファイル
  - https://github.com/YukiOnishi1129/nextjs-output-with-api-openapi/blob/main/api-server/openapi/openapi-spec.yaml

 上記yamlファイルをdockerで起動させてブラウザ上に表示させます。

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

### 2. 下記URLにアクセスするとAPI仕様書が確認できる

http://localhost:8000

### 3. コンテナの停止方法

```
docker-compose down 

```

