Aisen框架异步线程，修改自android源码AsyncTask。所有耗时操作都使用WorkTask，ABaseFragment有内部线程ABaseTask，ARefreshFragment有分页线程PagingTask。详细信息请分别查看[ABaseFragment](https://github.com/wangdan/AisenForAndroid/wiki/五、ABaseFragment) 、[ARefreshFragment](https://github.com/wangdan/AisenForAndroid/wiki/六、ARefreshFragment)。

 * onPrepare()
  * 线程异步方法前执行，一般显示一个ProgressDialog
 * workInBackground(Params... params) throws TaskException
  * 异步方法，执行在线程中
  * 抛出TaskException，包含网络异常、WebService服务返回异常或者其他任何异常
 * onSuccess(Result result)
  * 异步线程没有抛出异常，返回Result后调用
  * Result可以为null
  * 如果在Fragment中，记得判断getActivity()是否为null
 * onFailure(TaskException exception)
  * 接收来自异常方法抛出的异常
  * 一般将错误信息显示在视图上，或者Toash反馈
 * onFinished()
  * 线程执行结束方法，一般dismiss掉一个ProgressDialog