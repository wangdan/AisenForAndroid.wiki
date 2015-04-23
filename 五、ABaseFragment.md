## 示例

**代码**

[ABaseSample.java](https://github.com/wangdan/AisenForAndroid/blob/master/AisenSample/src/com/example/aisensample/ui/fragment/ABaseSample.java)

**布局**

[ui_a_base.xml](https://github.com/wangdan/AisenForAndroid/blob/master/AisenSample/res/layout/ui_a_base.xml)

**效果图**

![](https://github.com/wangdan/AisenForAndroid/raw/master/screenshots/abasesample.gif)

**流程图**


## 功能
 * 维护ABaseTask线程
  * Fragment在Destory时会停止
  * 每次执行计数加1（根据计数判断当前的页面状态，例如计数为1时表明页面是初始化加载状态）
 * 基本视图流程控制
  * Content视图，用于显示当前界面的内容数据，例如一个ListView或者其他
  * Loading视图，用于显示一个加载中状态视图，在界面初次加载的时候显示
  * Failure视图，用于显示一个错误信息（网络异常、业务异常或者其他）界面视图，一般包含一个重新加载button
  * Empty视图，用于显示一个空视图
 * 注解绑定视图，设置事件

**认准这4个id**

>示例comm_lay_swiperefreshlist.xml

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

**ABaseTask**

根据WorkTask的回调方法，根据当前的状态，切换4种视图的visiable属性。