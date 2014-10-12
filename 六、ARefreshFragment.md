## 说明
Aisen微博中，有相当数量的刷新列表界面，写一个刷新列表界面，不管是GridView或者ListView，大致有这些业务逻辑需要处理。

 * 通过业务接口加载数据，包括缓存数据(缓存数据时效过期，自动刷新列表)
 * 根据上拉、下拉不同的刷新状态装配数据至adapter
 * 分页处理
 * 实现adapter的getView
 * 其他

针对这些需求，ARefreshFragment维护了（**failure、empty、loading、content这类逻辑是ABaseFragment中处理的逻辑**）

 * BaseAdapter
  * 列表数据
 * PagingTask
  * 分页线程
 * Paging
  * 分页配置：page页码分页、timeline时间线分页、cursor光标分页等等
 * ItemView
  * 就是adapter的getView()方法

完成一个刷新列表界面，基于ARefreshFragment，你只需要做3件事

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

在requestData(RefreshMode)方法中，调用线程
```java
	@Override
	protected void requestData(RefreshMode mode) {
		new f(mode).execute();
	}

```

### Paging配置
Paging的页码，在刷新数据时，会自动根据刷新状态RefreshMode将previousPage、nextPage设置给PagingTask

```java
	@Override
	protected IPaging<T, Ts> configPaging() {
		return new PageIndexPaging();
	}

```
如果是普通的page页码分页方式(就是从1开始页码自增方式)，可以设置[PageIndexPaging](https://github.com/wangdan/AisenForAndroid/blob/master/AisenForAndroid/src/com/m/support/paging/PageIndexPaging.java)，如果是timeline时间线分页方式，请参考Aisen微博的微博分页[TimelinePagingProcessor](https://github.com/wangdan/AisenWeiBo/blob/master/AisenWeiBo/src/org/aisen/weibo/sina/support/paging/TimelinePagingProcessor.java) ，如果是cursor分页方式，请参考Aisen微博的朋友圈分页[FriendshipPagingProcessor](https://github.com/wangdan/AisenWeiBo/blob/master/AisenWeiBo/src/org/aisen/weibo/sina/support/paging/FriendshipPagingProcessor.java)。

### ItemView配置
什么是ItemView，说起Adapter你一定很熟悉，而且你一定会写一个ViewHolder，在这里，你只需要实现newItemView()配置，就OK了。ItenView就是针对Adapter的getView方法实现的。
**ItemView中，可以使用ViewInject自动绑定视图**
```java
	@Override
	protected AbstractItemView<StatusContent> newItemView() {
		return new ItemView();
	}
```
示例
```java
// 朋友圈的关注、粉丝、互粉ItemView
class FriendshipItemView extends AbstractItemView<WeiBoUser> {

		@ViewInject(id = R.id.imgPhoto)
		ImageView imgPhoto;
		@ViewInject(id = R.id.txtName)
		TextView txtName;
		@ViewInject(id = R.id.txtRemark)
		TextView txtRemark;
		
		@Override
		public int inflateViewId() {
			return R.layout.item_friendship;
		}

		@Override
		public void bindingData(View convertView, WeiBoUser data) {
			BitmapLoader.getInstance().display(AFriendshipFragment.this, 
							AisenUtil.getUserPhoto(data), imgPhoto, ImageConfigUtils.getPhotoConfig());
			txtName.setText(AisenUtil.getUserScreenName(data));
			if (!TextUtils.isEmpty(data.getRemark())) {
				txtRemark.setVisibility(View.VISIBLE);
				
				txtRemark.setText(data.getRemark());
			}
			else {
				txtRemark.setVisibility(View.GONE);
			}
		}
		
	}
```

### 其他
 * 可以保存列表最后阅读坐标
  * 实现public String getLastReadKey()方法即可
 * 缓存数据过期，自动刷新列表
  * workInBackground返回的DTO实现[IResult](https://github.com/wangdan/AisenForAndroid/blob/master/AisenForAndroid/src/com/m/support/iclass/IResult.java)接口，而且设置expired()为true代表时效过期
 * 全部加载完了
  * workInBackground返回的DTO实现[IResult](https://github.com/wangdan/AisenForAndroid/blob/master/AisenForAndroid/src/com/m/support/iclass/IResult.java)接口，而且设置noMore()为true代表数据全部加载完了

## Sample
请参考Aisen微博朋友圈的关注、粉丝、互粉界面代码，是比较简单的刷新列表界面。[AFriendshipFragment.java](https://github.com/wangdan/AisenWeiBo/blob/master/AisenWeiBo/src/org/aisen/weibo/sina/ui/fragment/friendship/AFriendshipFragment.java)