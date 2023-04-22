# API

## user部分

```
所有接口路径均以"/api/user"开头
```

> 用户信息
>
> + id				  系统默认分配，用户没有权限修改
> + username	只能大小写字母、数字、*-_@，5-15字符
> + password    必须字母+数字，不能有其他，6-16字符
> + nickname    任意，1-14字符
> + profile      任意

### 注册

```
@bp.route('register', methods=['POST'])
def user_register():
```

+ 接收：json

  ```
  {
  	"username"    只能大小写字母、数字、*-_@
  	"password"    必须字母+数字，不能有其他
  	"nickname"    任意，不超过14字符
  }
  ```

+ 返回：json + 状态码

  ```
  {
  	"message"	
  	"userId"
  	"username"
  	"nickname"
  }
  ```

### 登陆

```
@bp.route('/login', methods=['POST'])
def login():
```

+ 接收：json

  ```
   {
    	"username" 
    	"password" 
    }
  ```

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"jwt"		此后所有访问都应在header带有Authentication字段
  	"userId"
  	"username"
  	"nickname"
  }
  ```

  

### 登出

```
@bp.route('/logout', methods=['POST'])
@login_required
def logout():
```

+ 返回：json + 状态码

  ```
  {
  	"message"
  }
  ```

  

### 修改属性

```
@bp.route('/changeattr', methods=['POST'])
@login_required
def change_attr():
```

+ 接收：json

  ```
  {
  	"username"
  	"nickname"
  	"profile"
  }
  ```

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"username"
  	"nickname"
  	"profile"
  }
  ```

  

### 获取当前登陆用户信息

```
@bp.route('/user', methods=['GET'])
@login_required
def get_user_info():
```

+ 返回：json + 状态码

  ```
  {
  	"id"
  	"username"
  	"nickname"
  	"created"
  	"profile"
  }
  ```

  

### 获取指定用户信息

```
@bp.route('/user/<int:userId>', methods=['GET'])
@login_required
def get_user_info_by_id(userId):
```

+ 接收：整形整数userId

+ 返回：json + 状态码

  ```
  {
  	"id"
  	"nickname"
  	"created"
  	"profile"
  }
  ```

  

### 重置密码

```
@bp.route('/resetpw', methods=['POST'])
def reset_password():
```

+ 接收：json

  ```
  {
  	"username"
  	"password"
  }
  ```

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"userId"
  }
  ```

  

### 上传头像

```
@bp.route('/uploadavatar', methods=['POST'])
@login_required
def upload_avatar():
```

+ 接受：formdata形式传file文件流

+ 返回：json + 状态码

  ```
  {
  	"message"
  }
  ```

  

### 获取头像

```
@bp.route('/downloadavatar', methods=['GET'])
@login_required
def download_avatar():
```

+ 接受：参数”name“，头像名字，对应该用户的id
+ 返回：.jpg文件



### 关注用户

```
@bp.route('/followuser/<int:userId>',methods=['POST'])
@login_required
def follow_user(userId):
```

+ 接受：userId

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"followed"
  }
  "followed"键对应的值是一个字典，内容如下：
  {
  	"id"
  	"user_id"			用户id
  	"followed_id"		被user_id关注的用户的id
  }
  ```



### 取消关注

```
@bp.route('/cancelfollow/<int:followId>',methods=['POST'])
@login_required
def cancel_follow(followId):
```

+ 接受：followId

+ 返回：json + 状态码

  ```
  {
  	"message"
  }
  ```

  

### 获取已关注用户列表

```
@bp.route('/getfollowedlist/<int:userId>', methods=['GET'])
@login_required
def get_followed_list(userId):
```

+ 接受：userId

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"followedList"
  	"totalNum"
  }
  "followedList"键对应的值是一个字典列表，每一个字典元素内容如下：
  {
  	"followId"
  	"followedUserId"			被关注的用户id
  	"nickname"					被关注的用户的nickname
  	"profile"					被关注的用户的profile
  }
  ```



### 获取关注我的用户列表

```
@bp.route('/getfollowerlist', methods=['GET'])
@login_required
def get_follower_list():
```

+ 接受：无

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"followerList"
  	"totalNum"
  }
  "followerList"键对应的值是一个字典列表，每一个字典元素内容如下：
  {
  	"followId"
  	"followerId"				关注我的用户id
  	"nickname"					关注我的用户的nickname
  	"profile"					关注我的用户的profile
  }
  ```



### 拉黑用户

```
@bp.route('/blockuser/<int:userId>',methods=['POST'])
@login_required
def block_user(userId):
```

+ 接受：userId

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"blocked"
  }
  "blocked"键对应的值是一个字典，内容如下：
  {
  	"id"
  	"user_id"			用户id
  	"blocked_id"		被user_id拉黑的用户的id
  }
  ```



### 取消拉黑

```
@bp.route('/cancelblock/<int:blockId>',methods=['POST'])
@login_required
def cancel_block(blockId):
```

+ 接受：blockId

+ 返回：json + 状态码

  ```
  {
  	"message"
  }
  ```



### 获取已拉黑用户列表

```
@bp.route('/getblockedlist/<int:userId>', methods=['GET'])
@login_required
def get_blocked_list(userId):
```

+ 接受：userId

+ 返回：json + 状态码

  ```
  {
  	"message"
  	"blockedList"
  	"totalNum"
  }
  "blockedList"键对应的值是一个字典列表，每一个字典元素内容如下：
  {
  	"blockId"
  	"blockedUserId"				被拉黑的用户id
  	"nickname"					被拉黑的用户的nickname
  	"profile"					被拉黑的用户的profile
  }
  ```



## post部分

```
所有接口路径均以"/api/post"开头
```
