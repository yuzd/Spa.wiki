本系统预制了 log组件 redis组件 db组件 http组件，如果还有其他需要也可以自行扩展

前面我们介绍了log组件。
使用方式： 

```js

//DB访问组件
var db = server.create('SQL', {
  type:'mysql',
  db:'Server=xxxxx;Port=3306;Database=xx;Uid=xxx;Pwd=ddddd;charset=utf8;SslMode=none'
});

//打印log组件
var log = server.create('LOG');

//访问redis组件
var redis = server.create('REDIS', {db:'localhost:6379'});

//访问http组件
var http = server.create('HTTP', {
  url:'https://www.baidu.com',
  header:{
    aa:1
  }
});

```

### log组件

在脚本编辑器编写代码会有智能提示，如下图

![image](https://images4.c-ctrip.com/target/zb061d000001ekghfF8F0.png)

方法 | 参数 | 说明
---|--- | ---
info(msg) | string | 记录Info级别日志
warn(msg) | string | 记录Warn级别日志
error(msg) | string | 记录Error级别日志
debug(msg) | string | 记录Debug级别日志

日志采用了开源的LogDashbord 中间件解析Nlog的日志文件

![image](https://images4.c-ctrip.com/target/zb0v1d000001eoxk5A654.png)




### redis组件

在脚本编辑器编写代码会有智能提示，如下图

![image](https://images4.c-ctrip.com/target/zb0l1d000001ek06t55B1.png)

前提：如上文中已提到，要在appsettings.json里面配置redisconnection连接字符串

方法 | 参数 | 说明
---|--- | ---
get(key) | string | 根据key从redis里面读取信息
set(key,value,senconds) | string,string,int | 根据key把value设置到redis里面,经过senconds(秒)后失效



一般做服务端渲染的脚本里面讲究的是执行快，不然服务端代码执行很慢，很严重影响用户体验！

是用上面的 **产品分享页面** 为例：事先根据productId把product的对象记录在redis里面！


![image](https://images4.c-ctrip.com/target/zb0r1d000001ei9g9FD39.png)


### db组件

前提：如上文中已提到，要在appsettings.json里面配置db的连接字符串

在脚本编辑器编写代码会有智能提示，如下图
![image](https://images4.c-ctrip.com/target/zb0w1d000001epvf0483A.png)

方法 | 参数 | 说明
---|--- | ---
query(sql) | string | 根据sql从db里面读数据，返回db里row的jsonArry
query(sql,param) | string，object | 根据sql从db里面读数据，返回db里row的jsonArry，和上面的区别是可以指定查询替换符，这样可以防止sql注入
excute(sql) | string | 执行db的 insert,update,delete语句
excute(sql,param) | string，object | 执行db的 insert,update,delete语句，和上面的区别是可以指定查询替换符，这样可以防止sql注入
insertWithIdentity(sql) | string | 执行db的 insert语句 拿到主键
insertWithIdentity(sql,param) | string，object | 执行db的 insert语句 拿到主键，和上面的区别是可以指定查询替换符，这样可以防止sql注入

是用上面的 **产品分享页面** 为例：假如db里面  有一个product表

![image](https://images4.c-ctrip.com/target/zb0t1d000001edxuo8E3E.png)

脚本可以这么写：

![image](https://images4.c-ctrip.com/target/zb031d000001elkew01DE.png)

我在实际业务中还这么用过：

先从redis里面取，如果redis没有我就从db里面取了放进redis！这样就比较灵活，而且效率也很高！！

### http组件

![image](https://images4.c-ctrip.com/target/zb0d1d000001eiczh051F.png)

### 全局配置功能

全局配置提供一个json编辑器，配置的json信息，可以直接在html 用 @Model.Env.XXX 的方式使用

![image](https://images4.c-ctrip.com/target/zb0n1d000001ecyi2A1A5.png)

例如：我上面配置了一个 test ： “111”

![image](https://images4.c-ctrip.com/target/zb0t1d000001edy4k6841.png)

![image](https://images4.c-ctrip.com/target/zb0a1d000001ef7zxF6A0.png)