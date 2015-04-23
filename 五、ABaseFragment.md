## 效果图


## 功能
 * 维护线程，Fragment销毁会停止ABaseTask
 * 基本视图流程控制
  * Content视图，用于显示当前界面的内容数据，例如一个ListView或者其他
  * Loading视图，用于显示一个加载中状态视图，在界面初次加载的时候显示
  * Failure视图，用于显示一个错误信息（网络异常、业务异常或者其他）界面视图，一般包含一个重新加载button
  * Empty视图，用于显示一个空视图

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

>示例
```java
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" android:layout_width="match_parent" android:layout_height="match_parent"
                android:orientation="vertical">

    <LinearLayout
        android:id="@+id/layoutContent" android:layout_width="match_parent" android:layout_height="match_parent" android:orientation="vertical">

        <android.support.v4.widget.SwipeRefreshLayout
            android:id="@+id/swipeRefreshLayout" android:layout_width="match_parent" android:layout_height="match_parent">

            <ListView
                android:id="@+id/listView" android:layout_width="fill_parent" android:layout_height="fill_parent" android:cacheColorHint="#00000000" android:divider="@null"
                android:dividerHeight="0dip" android:fadingEdge="none" android:fastScrollEnabled="false" android:footerDividersEnabled="false" android:headerDividersEnabled="false"
                android:smoothScrollbar="true"/>
        </android.support.v4.widget.SwipeRefreshLayout>
    </LinearLayout>

    <include
        android:id="@id/layoutLoading" layout="@layout/comm_lay_loading" android:layout_width="match_parent" android:layout_height="match_parent"
        android:visibility="gone"/>

    <include
        android:id="@id/layoutLoadFailed" layout="@layout/comm_lay_loadfailed" android:layout_width="match_parent" android:layout_height="match_parent"
        android:visibility="gone"/>

    <include
        android:id="@id/layoutEmpty" layout="@layout/comm_lay_emptyview" android:layout_width="match_parent" android:layout_height="match_parent"
        android:visibility="gone"/>
</RelativeLayout>
```

## ABaseTask
根据WorkTask的各个回调方法，判断当前的视图状态，用来控制4种视图的visiable属性.