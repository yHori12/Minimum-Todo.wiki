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
```
@GET("(default)/documents/{user}")
suspend fun fetchTasks(
    @Path("user") uid: String,
    @HeaderMap token: Map<String, String>
): Response<FirebaseApiResponseDocuments>
```


```
@POST("(default)/documents/{user}/")
suspend fun postTask(
    @Path("user") uid: String,
    @HeaderMap token: Map<String, String>,
    @Body task: FirebaseApiResponseDocument
): Response<FirebaseApiResponseDocument>
```

```
@PATCH("(default)/documents/{user}/{taskId}")
suspend fun patchTask(
    @Path("user") uid: String,
    @Path("taskId") taskId: String,
    @HeaderMap token: Map<String, String>,
    @Body task: FirebaseApiResponseDocument
): Response<FirebaseApiResponseDocument>}
```