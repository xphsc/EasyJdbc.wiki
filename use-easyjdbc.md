## bean注入方式
~~~
 @Autowired
    private EasyJdbcTemplate easyJdbcTemplate;
~~~
## 集成接口和实现类（EasyJdbcDao<泛型>,SimpleJdbcDao<泛型>）
~~~
public  interface  UserDao extends EasyJdbcDao<User> {

    
}
@Repository
public  class UserDaoImpl extends SimpleJdbcDao<User> implements UserDao {

    
}
~~~