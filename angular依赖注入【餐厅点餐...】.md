1.降低代码的耦合度：

 依赖注入允许程序设计遵从依赖倒置原则（简单的说就是要求对抽象进行编程，不要对实现进行编程，这样就降低了客户与实现模块间的耦合） 调用者(client)只需知道服务的接口，具体服务的查找和创建由注入者(injector)负责处理并提供给client，这样就分离了服务和调用者的依赖，符合低耦合的程序设计原则。

2. 实现：两个版本

[第一个=>对象实现](http://www.cnblogs.com/leonwang/p/5178551.html)

[第二个=>字符串实现](https://www.cnblogs.com/etoah/p/5460441.html)

3. controller[客人] inject[菜名] injector[注入器]