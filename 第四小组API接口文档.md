作者：贾慧驰
# 博物馆信息页面

------

### 获取博物馆信息API

| 参数     | 类型 |
| -------- | ---- |
| museumID | int  |

| **返回值**   | **返回类型** |
| ------------ | ------------ |
| museumName   | varchar      |
| introduction | text         |
| opentime     | text         |
| location     | varchar      |
| telephone    | varchar      |
| link         | text         |

### 获取展览信息API

| 参数     | 类型 |
| -------- | ---- |
| museumID | int  |

| 返回值             | 返回类型 |
| ------------------ | -------- |
| exhibitionTheme    | int      |
| exhibitionID       | int      |
| exhibition_picture | text     |

### 获取藏品信息API

| 参数     | 类型 |
| -------- | ---- |
| museumID | int  |

| 返回值                 | 返回类型 |
| ---------------------- | -------- |
| CollectionID           | int      |
| collectionName         | varchar  |
| collectionIntroduction | text     |
| collectionImage        | text     |

### 上传讲解信息API

`explanationTime`数据库里的类型是int，改成时间戳是不是好点。

| 参数             | 类型               |
| ---------------- | ------------------ |
| explanationType  | int                |
| 被讲解物品ID     | int                |
| explanationName  | varchar            |
| explainerID      | int                |
| explanationTime  | int                |
| explanationState | (表里目前没这一项) |

`explanationStatue`表示讲解的状态如，已上传，审核不通过，审核通过

这一块和后台审核有关，我不知道你们打算怎么写，下面**获取用户讲解信息**也有用到

| 返回值        | 返回类型 |
| ------------- | -------- |
| explanationID | int      |

### 获取讲解信息

| 参数            | 类型                      |
| --------------- | ------------------------- |
| explanationType | int(1:博物馆2:展览3:藏品) |
| 被讲解物品ID    | int                       |

| 返回值          | 返回类型 |
| --------------- | -------- |
| explanationID   | int      |
| explanationName | varchar  |
| explainerID     | int      |
| explanationTime | int      |

### 获取讲解用户信息

| 参数   | 类型 |
| ------ | ---- |
| userID | int  |

| 返回值   | 返回类型           |
| -------- | ------------------ |
| nickName | varchar            |
| 用户头像 | (表里目前没这一项) |

# 用户信息页面

------

### 注册账户API

| 参数           | 类型     |
| -------------- | -------- |
| username(邮箱) | varchar  |
| nickname(昵称) | varchar  |
| password       | password |

| 返回值 | 返回类型 |
| ------ | -------- |
| userID | int      |

### 登录账户API

| 参数           | 类型     |
| -------------- | -------- |
| username(邮箱) | varchar  |
| password       | password |

| 返回值 | 返回类型 |
| ------ | -------- |
| userID | int      |

### 获取用户信息API

| 参数   | 类型 |
| ------ | ---- |
| userID | int  |

| 返回值    | 返回类型                                        |
| --------- | ----------------------------------------------- |
| nickname  | varchar                                         |
| 用户头像  | (表里目前没这一项)                              |
| telephone | varchar                                         |
| birthday  | (表里目前没这一项)                              |
| sex       | (表里目前没这一项)1/0/-1	1-男 0-女 -1-未选择 |

### 修改用户信息API：

| 参数      | 类型                                            |
| --------- | ----------------------------------------------- |
| userID    | int                                             |
| password  | text                                            |
| nickname  | varchar                                         |
| telephone | varchar                                         |
| 用户头像  | (表里目前没这一项)                              |
| birthday  | (表里目前没这一项)                              |
| sex       | (表里目前没这一项)1/0/-1	1-男 0-女 -1-未选择 |

| 返回值     | 返回类型 |
| ---------- | -------- |
| true/false |          |

### 获取用户讲解API

| 参数        | 类型 |
| ----------- | ---- |
| explainerID | int  |

| 返回值           | 返回类型           |
| ---------------- | ------------------ |
| explanationID    | int                |
| explanationName  | varchar            |
| explanationTime  | int                |
| explanationState | (表里目前没这一项) |

`explanationState`说明同上