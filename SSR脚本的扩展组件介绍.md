本系统预制了 log组件 redis组件 db组件，如果还有其他需要也可以自行扩展

前面我们介绍了log组件。
组件的使用采用commmonJS的方式 先 require 进来 才可以使用

```js

let log = require('log');
let db = require('db');
let redis = require('redis');

```

### log组件


方法 | 参数 | 说明
---|--- | ---
Info(msg) | string | 记录Info级别日志
Warn(msg) | string | 记录Warn级别日志
Error(msg) | string | 记录Error级别日志
Debug(msg) | string | 记录Debug级别日志

日志采用了开源的LogDashbord 中间件解析Nlog的日志文件

![image](https://images4.c-ctrip.com/target/zb0v1d000001eoxk5A654.png)




### redis组件

前提：如上文中已提到，要在appsettings.json里面配置redisconnection连接字符串

方法 | 参数 | 说明
---|--- | ---
Get(key) | string | 根据key从redis里面读取信息
Set(key,value,senconds) | string,string,int | 根据key把value设置到redis里面,经过senconds(秒)后失效


一般做服务端渲染的脚本里面讲究的是执行快，不然服务端代码执行很慢，很严重影响用户体验！

是用上面的 **产品分享页面** 为例：事先根据productId把product的对象记录在redis里面！


![image](https://images4.c-ctrip.com/target/zb0i1d000001ecpg92A4D.png)


### db组件

前提：如上文中已提到，要在appsettings.json里面配置db的连接字符串


方法 | 参数 | 说明
---|--- | ---
Query(sql) | string | 根据sql从db里面读数据，返回db里row的jsonArry
Query(sql,param) | string，object | 根据sql从db里面读数据，返回db里row的jsonArry，和上面的区别是可以指定查询替换符，这样可以防止sql注入
Excute(sql) | string | 执行db的 insert,update,delete语句
Excute(sql,param) | string，object | 执行db的 insert,update,delete语句，和上面的区别是可以指定查询替换符，这样可以防止sql注入

是用上面的 **产品分享页面** 为例：假如db里面  有一个product表

![image](https://images4.c-ctrip.com/target/zb0t1d000001edxuo8E3E.png)

脚本可以这么写：

![image](https://images4.c-ctrip.com/target/zb0i1d000001ecpow9AA6.png)

我在实际业务中还这么用过：

先从redis里面取，如果redis没有我就从db里面取了放进redis！这样就比较灵活，而且效率也很高！！


### 全局配置功能

全局配置提供一个json编辑器，配置的json信息，可以直接在html 用 @Model.Env.XXX 的方式使用

![image](https://images4.c-ctrip.com/target/zb0n1d000001ecyi2A1A5.png)

例如：我上面配置了一个 test ： “111”

![image](https://images4.c-ctrip.com/target/zb0t1d000001edy4k6841.png)

![image](https://images4.c-ctrip.com/target/zb0a1d000001ef7zxF6A0.png)