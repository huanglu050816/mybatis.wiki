# 一级缓存（SimpleExecutor）
一级缓存是sqlSession级别的，如果sqlSession销毁colse或commit、update(insert)、rollback，缓存会清除.
 ```
public void commit(boolean required) throws SQLException {
    if (closed) {
      throw new ExecutorException("Cannot commit, transaction is already closed");
    }
    clearLocalCache();
    flushStatements();
    if (required) {
      transaction.commit();
    }
  }
 ``` 
* localCache 
* localOutputParameterCache,如果statementType是存储过程（callable）则缓存存在这个关键字里面
 # 二级缓存（CachingExecutor）
在config文件中配置
 ```
<!--开启二级缓存  -->
<settings>
    <setting name="cacheEnabled" value="true"/>
</settings>
 ```
默认不配置是true
configuration.setCacheEnabled(booleanValueOf(props.getProperty("cacheEnabled"), true));

```
<select id="save" parameterType="XX" flushCache="true" useCache="false">
``` 
* 在select的mapper节点中，flushCache的默认值是false，useCache的默认值是true，
* 相反在其他类型的节点中，flushCache的默认值是true，useCache的默认值是false。
* 存储过程不支持二级缓存。

# mybatis工作流程
SqlSessionManager入口