## easyjdbc并不生产jdbc，easyjdbc只是本地jdbc的搬运工
easyjdbc支持部分常用的JPA注解，使得经过注解的实体可以像Hibernate,jpa一样进行增、删、改和获取。SQL构造工具、SQL注解、链式API等让查询操作更为灵活。动态实体映射使得各种查询不再需要写大量的RowMapper。
## 计划
~~~
基于jdk8,9开发easyjdbc2.0版本 easyjdbc1.0 会持续维护更新
函数表达式
条件查询Example example= sysUserDao.example().
        Example.Criteria criteria=example.createCriteria();
        criteria.andEqualTo(User::getName,1);
~~~


## 
* [1.集成通用 easyjdbc](https://github.com/xphsc/easyjdbc/wiki/1.%E9%9B%86%E6%88%90%E9%80%9A%E7%94%A8easyjdbc)
    * [1.1 和 Spring 集成](https://github.com/xphsc/easyjdbc/wiki/1.1-spring)
    * [1.2 和 Spring Boot 集成](https://github.com/xphsc/easyjdbc/wiki/1.2-Spring-Boot)
* [2.使用通用 easyjdbc](https://github.com/xphsc/easyjdbc/wiki/use-easyjdbc)
* [3.对象关系映射](https://github.com/xphsc/easyjdbc/wiki/3-Object-mapping)
    * [3.1 简单示例](https://github.com/xphsc/easyjdbc/wiki/3.1-simple)
    * [3.2 单表操作Example示例](https://github.com/xphsc/easyjdbc/wiki/3.2-Example)
    * [3.3 数据库映射](https://github.com/xphsc/easyjdbc/wiki/3.3-database-mapping)

* [4.链式API](https://github.com/xphsc/easyjdbc/wiki/4-chain-API)
    * [4.1 简单示例](https://github.com/xphsc/easyjdbc/wiki/4.1-simple-chain)
    * [4.2 多表查询](https://github.com/xphsc/easyjdbc/wiki/4.2-multi-table-query)
    * [4.3 分页查询](https://github.com/xphsc/easyjdbc/wiki/4.3-page-query)

* [5.动态映射](https://github.com/xphsc/easyjdbc/wiki/5-dynamic-mapping)
* [6.SQL注解](https://github.com/xphsc/easyjdbc/wiki/3.4-SQL-annotation)

* [7.更新日志](https://github.com/xphsc/easyjdbc/wiki/changelog)
  
