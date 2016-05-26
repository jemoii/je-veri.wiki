#####说明

1. 所有请求参数，除特别指出外均为必须；
2. 对于请求方法为`POST`的接口，需要`timestamp`、`sign`两个公共参数；
3. timestamp参数为系统时间，格式为`yyyy-MM-dd HH:mm:ss`；
4. sign参数为签名，计算方法如下：

以`发送验证邮件或验证短信`接口为例，将请求参数（包括timestamp，不包括sign）按名称字典序排列，拼接上密钥（这里密钥为secretkey）：

`businessType=1&callback=http://duapp.voler.me/&identity=name@example.com&timestamp=2016-05-26 22:46:32secretkey`

取上述字符串的MD5值即为请求参数sign的值。

#####1、发送验证邮件或验证短信

请求地址：`/delivery.json`，请求方法：`POST`

| 名称       	| 描述          |
| ------------- |:-------------:|
| businessType  | 业务类型，1：注册；2：登录；3：重置密码 |
| identity    	| 邮箱地址或手机号，为邮箱地址时，向该邮箱发送验证邮件；为手机号时，向该手机发送验证短信|
| callback 	| 业务回调链接，邮箱验证成功时回调该链接，identity为邮箱地址时，不可为空|

#####2、检查短信验证码是否正确

请求地址：`/matching.json`，请求方法：`GET`

| 名称       	| 描述        |
| ------------- |:----------: |
| identity    	| 手机号       |
| token 	| 短信验证码   |

#####3、缓存（SET）

请求地址：`/cache/post.json`，请求方法：`POST`

| 名称       	| 描述          |
| ------------- |:-------------:|
| key           | 键（字符串类型） |
| value    	| 值（字符串类型）|
| expireTime 	| 缓存有效时间（以秒为单位），缺省时为300s|

#####4、缓存（GET）

请求地址：`/cache/get.json`，请求方法：`GET`

| 名称       	| 描述          |
| ------------- |:-------------:|
| key           | 键（字符串类型） |