## bean注入方式
~~~
 @Autowired
    private EasyJdbcTemplate easyJdbcTemplate;
~~~
## 集成接口和实现类（EasyJdbcDao<T>,SimpleJdbcDao<T>）<T>泛型类 部分方法依赖于泛型
~~~
public  interface  UserDao extends EasyJdbcDao<User> {

    
}
@Repository
public  class UserDaoImpl extends SimpleJdbcDao<User> implements UserDao {

    
}
~~~