更新日志
## 1.0.7
* .优化，
* .增加分页offset，limit
## easyjdbc-spring-boot-starter 更新到 1.0.6版本
* 升级easyjdbc到1.0.7
## 1.0.6-RELEASE
* .优化,删除多余代码
* .修复bug
## easyjdbc-spring-boot-starter 更新到 1.0.5-RELEASE版本
* 升级easyjdbc到1.0.6-RELEASE
## 1.0.6-1.0.6.0
* .修复注解SqlSelectProvider统计count 返回类型支持long
* .降低JPA规范包persistence-api-1.0.2
* .代码优化
* .紧急修复1.0.6 版本因改动Example造成Example链式空指针问题
## 1.0.6-beta2
* .修复返回值Map判断造成@SqlSelect，@SqlSelectProvider注解返回类型单个Map或单对象空指针问题
## 1.0.6-beta1
* .优化整体代码
* .优化查询FindByIds，DeleteByIds
* .支持@SqlSelect，@SqlSelectProvider返回Map
* .增加新增返回主键值方法 在EasyJdbcTemplate 新增返回主键值 insertKey方法
* .增加SQL注解@SqlInsert，@SqlInsertProvider，SqlOptions，SqlUpdate，SqlUpdateProvider，SqlDelete，SqlDeleteProvider

## 1.0.6-beta
* .可自定义接口使用注解查询
* .只需继承公共查询类EasyJdbcDao<泛型>，无需继承实现类
* .增加SQL注解查询@SqlSelect，@SqlSelectProvider（参数注解@SqlParam）





1.0.4-1.0.5
* .解决Example条件or不起效问题
* .增加Example聚合函数查询 HAVING条件查询
* .增加批量删除方法deleteByIds(Iterable primaryKeyValues)根据ids;
* .增加Example条件like根据LikeType类型模糊查询andLike(String property, String value, LikeType likeType)

1.0.3
* .更换 JPA规范包并升级，使用javax.persistence-api
* .增加Example聚合函数查询
* .增加查询方法findByIds(Iterable values);

1.0.2
* 修改包路径
