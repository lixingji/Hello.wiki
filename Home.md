Welcome to the 花未眠汽配 wiki!

***

后台管理登录页：http://test.37service.com/index.php/Message/Index/login

***

账号：admin  密码：123456

# 1. 基础定义
##  1.1 数据类型
JSON
## 1.2 字符编码
UTF-8
## 1.3 参数命名
参数以及返回的数据统一采用“小驼峰法”

# 2. 对象定义
## 2.1 实体类定义
### 2.1.1 sl_user（用户）
名称	类型	说明
userId	String	用户ID

### 2.1.2 sl_user_detail（用户或公司详细信息）
### 2.1.3 sl_brand（车辆品牌）
### 2.1.4 sl_car_pieces（车件）
### 2.1.5 sl_access_log（用户访问记录）
# 3. 安全定义
## 3.1 名词说明
Token：由服务端生成的令牌，其中包含的信息有IMEI，用户ID，sessionID,有效期
用户无操作30分钟后会自动删除token

IMEI：用户手机设备号
## 3.2 实现说明
在请求私密数据的时候，要进行加密传输。
请求参数中，token和imei是必选参数，参数imei是在客户端进过二次运算得出的加密后imei，在服务器端，拿到token和imei两个必选参数后，先查询token中的有效期进行判断，然后将参数imei进行解密，与token的imei进行比较判断，如都审核通过，方可进行接口的访问。
请求的总参数和返回值中，都要进行端对端的加密解密运算。
## 3.3 加密方式
客户端对参数imei进行加密，运算环境用c语言完成，先查询app签名哈希值作为密钥，使用aes32位加密。
端对端加密解密运算方式，待定。
# 4. 接口定义
所有接口的前缀都是：http://test.37service.com/index.php/
## 4.1 用户
### 4.1.1 登录
接口url:Message/Login/login
***

上传参数（必填）：imei(手机串号)，username(用户名),password(密码)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{token}} 
***

返回数据说明：state等于1的时候表示成功，否则失败
### 4.1.2 注册
接口url:Message/Login/register
***

上传参数（必填）：imei(手机串号)，username(用户名),password(密码),role（角色 0普通用户，1修理厂，2汽配档口）
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{token}} 
***

返回数据说明：state等于1的时候表示成功，否则失败
### 4.1.2 注册
接口url:Message/Login/register
***

上传参数（必填）：imei(手机串号)，username(用户名),password(密码),role（角色 0普通用户，1修理厂，2汽配档口）
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{token}} 
***

返回数据说明：state等于1的时候表示成功，否则失败
### 4.1.3 更新用户信息
接口url:Message/Login/updateUserInfo
***

上传参数（必填）：imei(手机串号)，token(令牌)，nickName(昵称),trueName(真实姓名),avatar（用户头像），gender(性别)，age(年龄)，signature（个性签名），phone(手机号)
***

返回参数类型：json
***

返回数据格式：{result:{state,description}} 
***

返回数据说明：state等于1的时候表示成功，否则失败