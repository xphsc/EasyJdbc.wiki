## 1.bean注入方式
~~~
 @Autowired
    private EasyJdbcTemplate easyJdbcTemplate;
~~~
## 2.继承接口和实现类（EasyJdbcDao<泛型>,SimpleJdbcDao<泛型>）
~~~
public  interface  UserDao extends EasyJdbcDao<User> {

    
}
@Repository
public  class UserDaoImpl extends SimpleJdbcDao<User> implements UserDao {

    
}
~~~
## 继承接口方法如下：
    EasyJdbcTemplate getEasyJdbcTemplate();

    int insert(Object var1);

    int batchInsert(List<?> var1);

    <T> T getByPrimaryKey(Object var1);

    int deleteByPrimaryKey(Object var1);

    int deleteByPrimaryKey(Class<?> var1, Object var2);

    int update(Object var1);

    int batchUpdate(List<?> var1);

    <T> T getByPrimaryKey(Class<?> var1, Object var2);

    <T> T getByExample(Example var1);

    <T> List<T> findByExample(Example var1);

    int countByExample(Example var1);

    <T> PageInfo<T> findByPage(Example var1);

    <T> List<T> findAll();

    <T> List<T> findAll(Class<?> var1);

    <T> List<T> findByIds(Iterable values);

    int count();

    EasyJdbcSelector selector();

    Example example();