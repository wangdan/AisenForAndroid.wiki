使用SqliteUtility，可以针对object直接进行数据库增删改查操作。
## 数据库配置
可以根据不同的key配置多个数据库，getInstanceInApp(String key, String dbName)实例化的db位于/data/data/[PACKAGE_NAME]/databases目录下，getInstanceInSdcard(String key, String dbName)获取的db位于相对于root_path的path目录下(root_path、path均为SettingUtility配置)。

## Object配置
每一个进行数据库操作的对象，都必须进行id配置。

例如像这样
```java
public class StatusContent implements Serializable {
    /**
     * 微博ID
     */
    @Id(column = "id")
    private String id;
}
```

或者像这样
```java
	<setting type="org.sina.android.bean.StatusContent">
		<extras>
			<extra type="id">
				<value>id</value>
			</extra>
		</extras>
	</setting>

```