## 功能
 * 维护线程，Fragment销毁会停止ABaseTask
 * 基本视图流程控制
  * Content视图，用于显示当前界面的内容数据，例如一个ListView或者其他
  * Loading视图，用于显示一个加载中状态视图，在界面初次加载的时候显示
  * Failure视图，用于显示一个错误信息（网络异常、业务异常或者其他）界面视图，一般包含一个重新加载button
  * Empty视图，用于显示一个空视图

>示例comm_lay_swiperefreshlist.xml

**认准这4个id**

```java
	<!-- 加载时 -->
	<item name="layoutLoading" type="id"></item>
	<!-- 加载失败时 -->
	<item name="layoutLoadFailed" type="id"></item>
	<!-- 加载为空时 -->
	<item name="layoutEmpty" type="id"></item>
	<!-- 加载成功时 -->
	<item name="layoutContent" type="id"></item>
```

在layout中如果存在这四个视图，会根据ABaseTask的状态自动切换视图状态

**ABaseTask**
根据WorkTask的回调方法，根据当前的状态，切换4种视图的visiable属性.

## 效果图

## 流程图