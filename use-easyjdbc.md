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
~~~
EasyJdbcTemplate getEasyJdbcTemplate();

int insert(Object persistent);

int batchInsert(List<?> persistents);

<T> T getByPrimaryKey(Object primaryKeyValue);

int deleteByPrimaryKey(Object primaryKeyValue);

int deleteByIds(Iterable primaryKeyValues);

int update(Object persistent);

int batchUpdate(List<?> persistents);

<T> T getByExample(Example example);

<T> List<T> findByExample(Example example);

int countByExample(Example example) ;

<T> PageInfo<T> findByPage(Example example);

<T> List<T> findAll();

<T> PageInfo<T> findAll(PageInfo pageInfo);

<T> List<T> findByIds(Iterable values);

int count();

EasyJdbcSelector selector();

Example example();
~~~