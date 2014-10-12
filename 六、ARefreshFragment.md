Aisen微博中，有相当数量的刷新列表界面，不管是GridView或者ListView，共同点在于相同是adapter，相同的分页业务逻辑等。所以，ARefreshFragment，维护了
 * BaseAdapter
  * 列表数据
 * PagingTask
  * 分页线程

## 特点
写一个刷新列表界面，大致有这些业务逻辑需要处理。**failure、empty、loading、content这类逻辑是ABaseFragment中处理的逻辑**
 * 通过业务接口加载数据，包括缓存数据
 * 缓存数据时效过期，自动刷新列表
 * 根据上拉、下拉不同的刷新状态装配数据至adapter
 * 分页处理：page页面分页、timeline时间线分页、cursor光标分页等等
 * 设置ItemView，以及ItemView视图的资源重用。包括ItemView中的ImageView资源管理
 * 其他

等等以上，通过ARefreshFragment，你只需要做3件事

### 实现PagingTask
```java
	class F extends PagingTask<Void, Void, Result> {

		
		/**
		 * 将DTO数据转换成List<DTO>
		 * @param result
		 * @return
		 */
		@Override
		protected List<WeiBoUser> parseResult(Result result) {
			return null;
		}

		/**
		 * RefreshMode.refresh:下拉刷新
		 * RefreshMode.update:上拉刷新或者加载更多
		 * RefreshMode.reset:通过加载的新数据，重置当前列表数据
		 * 
		 * previousPage:上一页页码
		 * nextPage:下一页页码
		 */
		@Override
		protected Void workInBackground(RefreshMode mode, String previousPage, String nextPage, Void... params)
				throws TaskException {
			
			
			return null;
		}
		
	}

```

维护一个BaseAdapter，维护一个PagingTask分页线程，功能就是在Aisen微博中有大量的列表界面，一般的