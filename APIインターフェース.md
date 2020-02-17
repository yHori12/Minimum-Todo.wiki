## 基本情報
FirebaseCloudfireStore REST APIを使用  
(https://firebase.google.com/docs/firestore/use-rest-api?hl=ja)

### 認証
Firebase SDKにてユーザーのFirebase IDトークンを取得する。
取得したIDトークンをリクエストヘッダーに追加する。   
例)`Authorization : Bearer {TOKEN}`

### Database構成(CloudFirestore)
![](https://user-images.githubusercontent.com/46586841/74607062-c1c1f400-5118-11ea-97d3-c4cb9ea3f215.png)
- コレクション:ユーザーid
- ドキュメント:タスクid
- フィールド :タスク情報  
`titil:String`  
`description:String`  
`dueDate:Long`  
`isCompleted:Boolean`


## 実装インターフェース
### 一覧取得API
**リクエスト**
- メソッド:`@GET`
- パス:  `{user}`

**レスポンス**
```
{
  "documents": [
    {
      "name": "projects/fir-cloudstorerealtimeexam/databases/(default)/documents/t5y1wk388ASUts0A3LV9AcLnsgu1/2dV9GstNNwEVas0A35Ux",
      "fields": {
        "due_date": {
          "integerValue": "1581896671"
        },
        "is_completed": {
          "booleanValue": false
        },
        "title": {
          "stringValue": "テスト"
        },
        "description": {
          "stringValue": ""
        }
      },
      "createTime": "2020-02-16T23:43:32.139287Z",
      "updateTime": "2020-02-16T23:43:32.139287Z"
    },
    {
      "name": "projects/fir-cloudstorerealtimeexam/databases/(default)/documents/t5y1wk388ASUts0A3LV9AcLnsgu1/kyseacQOv7AoA2Nhiihg",
      "fields": {
        "due_date": {
          "integerValue": "0"
        },
        "is_completed": {
          "booleanValue": true
        },
        "title": {
          "stringValue": "テスト"
        },
        "description": {
          "stringValue": ""
        }
      },
      "createTime": "2020-02-16T23:44:50.551964Z",
      "updateTime": "2020-02-16T23:44:59.000777Z"
    },
```
**実装**
```
@GET("(default)/documents/{user}")
suspend fun fetchTasks(
    @Path("user") uid: String,
    @HeaderMap token: Map<String, String>
): Response<FirebaseApiResponseDocuments>
```

### 作成API
**リクエスト**
- メソッド:`@POST`
- パス:  `{user}`

**レスポンス**
```
    {
      "name": "projects/fir-cloudstorerealtimeexam/databases/(default)/documents/t5y1wk388ASUts0A3LV9AcLnsgu1/2dV9GstNNwEVas0A35Ux",
      "fields": {
        "due_date": {
          "integerValue": "1581896671"
        },
        "is_completed": {
          "booleanValue": false
        },
        "title": {
          "stringValue": "テスト"
        },
        "description": {
          "stringValue": ""
        }
      },
      "createTime": "2020-02-16T23:43:32.139287Z",
      "updateTime": "2020-02-16T23:43:32.139287Z"
    }
```
**実装**
```
@POST("(default)/documents/{user}/")
suspend fun postTask(
    @Path("user") uid: String,
    @HeaderMap token: Map<String, String>,
    @Body task: FirebaseApiResponseDocument
): Response<FirebaseApiResponseDocument>
```

### 更新API
**リクエスト**
- メソッド:`@PATCH`
- パス:  `{user}/{taskId}`

**レスポンス**  
作成APIと同様

**実装**
```
@PATCH("(default)/documents/{user}/{taskId}")
suspend fun patchTask(
    @Path("user") uid: String,
    @Path("taskId") taskId: String,
    @HeaderMap token: Map<String, String>,
    @Body task: FirebaseApiResponseDocument
): Response<FirebaseApiResponseDocument>
```
