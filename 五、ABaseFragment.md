
## 功能
 * 维护线程，Fragment销毁会停止ABaseTask
 * 基本视图流程控制
  * Content视图，用于显示当前界面的内容数据，例如一个ListView或者其他
  * Loading视图，用于显示一个加载中状态视图，在界面初次加载的时候显示
  * Failure视图，用于显示一个错误信息（网络异常、业务异常或者其他）界面视图，一般包含一个重新加载button
  * Empty视图，用于显示一个空视图

**认准这4个id**

```java
<!-- 点击这个视图，重新加载数据 -->
	<!-- 加载数据时，悬浮状态显示Loading视图 -->
	<item name="layoutLoading" type="id"></item>
	<!-- 加载数据失败时，显示这个视图 -->
	<item name="layoutLoadFailed" type="id"></item>
	<!-- 加载数据为空时，显示这个视图 -->
	<item name="layoutEmpty" type="id"></item>
	<!-- 加载数据成功且不为空，显示这个视图 -->
	<item name="layoutContent" type="id"></item>
```

在layout中如果存在这四个视图，会根据ABaseTask的状态自动切换视图状态
 
## 说明
一个界面只有一个主线程ABaseTask用来回调界面，例如初次进入界面，默认调用requestData()方法，就会开启一个ABaseTask，在onPrepare()时，显示Loading视图，当workInBackground(Params... params)执行完毕后，如果是onSuccess(Result result)，就回调显示Content视图，虽然是onSuccess，但是加载数据为空时，显示Empty视图。如果是onFailure(TaskException exception)，就回调显示Failure视图。大致流程是这样，流程图，再补上吧。

 * 一个主线程ABaseTask都具有一个id，开启一个线程后，会停止掉正在运行的具有相同id的其他线程
 * 主线程ABaseTask运行后会计数，每运行一次计数+1，线程计数通过getTaskCount(String taskId)获得
 * getTaskCacheMode(WorkTask)方法，根据判断这个task的计数，如果是1，就代表第一次执行线程，当然缓存模式就是CacheMode.auto。(auto就是如果有缓存就返回缓存，如果没有缓存就加载网络数据)

## ABaseTask
根据WorkTask的各个回调方法，判断当前的视图状态，用来控制4种视图的visiable属性.

## 注意
ABaseFragment不具体关心4种视图分别是什么，只保留4个视图的id引用
```java
	@ViewInject(idStr = "layoutLoading")
	View loadingLayout;// 加载中视图
	@ViewInject(idStr = "layoutLoadFailed")
	View loadFailureLayout;// 加载失败视图
	@ViewInject(idStr = "layoutContent")
	View contentLayout;// 内容视图
	@ViewInject(idStr = "layoutEmpty")
	View emptyLayout;// 空视图

```
所以，layout可以随意配置。