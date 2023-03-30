# 用語

- コンテンツ: 懐かしいもののこと。

# API

## サインアップAPI

`POST /signup`
※AWS Cognitoとの連携のときに作ります。

## ログインAPI (スタブ実装)
`POST /signin`

スタブで利用するデータ

|アカウント|email|password|
|-|-|-|
|ユーザー1|user1@example.com|pass|
|ユーザー2|user2@example.com|pass|
|管理者|admin@example.com|pass|


リクエスト例
```json
{
  "email": "user@example.com",
  "password": "password",
}
```

レスポンス例
```json
{
  "token": "ABCDEF1234567890"
}
```

## ログアウトAPI (スタブ実装)

`POST /signout`

リクエスト例

```text
Authorization: Bearer ABCDEF1234567890
```

```json
{}
```

レスポンス例
```json
{}
```

## 承認要求一覧API （スタブ実装）

`GET /request`

権限があったら ステータスコード 200

権限がなかったら ステータスコード 403

を返すだけです。

## コンテンツ取得API

`GET /content`

コンテンツの一覧を取得する。

ロール
- guest

リクエスト例

```json
{}
```

レスポンス例

```json
[
  {
    "id": 1,
    "name": "懐かしいお菓子",
    "description": "もう今は駄菓子屋に売ってないお菓子です。",
    "imageUrl": "https://2.bp.blogspot.com/-a0bsl5IPfEs/VMoLItjwfoI/AAAAAAAArOk/gr1g14dobz4/s800/animal_fukurou.png",
    "score": 3
  },
  {
    "id": 2,
    "name": "懐かしい公園",
    "description": "あのとききれいだった遊具もこんなにさびちゃって",
    "imageUrl": "https://2.bp.blogspot.com/-t8-webWBL94/UZB7jgDTpVI/AAAAAAAASFk/qkmgqebrJnw/s800/tatemono_kouen.png",
    "score": 10
  }
]
```

## コンテンツ投稿API

`POST /content`

コンテンツを投稿する

ロール
- user

リクエスト例

```json
{
  "name": "懐かしいページ",
  "description": "もう今はアーカイブでしかみれません",
  "imageUrl": "https://placehold.jp/150x150.png"
}
```

レスポンス例

```json
{
  "id": 3,
  "name": "懐かしいページ",
  "description": "もう今はアーカイブでしかみれません",
  "imageUrl": "https://placehold.jp/150x150.png",
  "score": 0
}
```

## コンテンツ評価送信API

`POST /score`

評価をつける

※今はuserIdは存在しないので0などを入れておけば良い。
contentIdはContentに紐付いたIDのこと。

ロール
- user

リクエスト例
```json
{
  "userId": 0,
  "contentId": 2
}
```

レスポンス例
```json
{
  "contentId": 2,
  "total": 13
}
```

## リクエストコンテンツ取得API

コンテンツリクエストの一覧を取得する。

ロール
- admin

リクエスト例

```json
{}
```

レスポンス例

```json
{
  "contents": [
    {
      "id": 1,
      "name": "懐かしいお菓子",
      "description": "もう今は駄菓子屋に売ってないお菓子です。",
      "imageUrl": "https://2.bp.blogspot.com/-a0bsl5IPfEs/VMoLItjwfoI/AAAAAAAArOk/gr1g14dobz4/s800/animal_fukurou.png",
      "score": 3
    },
    {
      "id": 2,
      "name": "懐かしい公園",
      "description": "あのとききれいだった遊具もこんなにさびちゃって",
      "imageUrl": "https://2.bp.blogspot.com/-t8-webWBL94/UZB7jgDTpVI/AAAAAAAASFk/qkmgqebrJnw/s800/tatemono_kouen.png",
      "score": 10
    }
  ]
}
```