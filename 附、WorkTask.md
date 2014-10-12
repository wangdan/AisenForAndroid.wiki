Aisen框架异步线程，修改自android源码AsyncTask。所有耗时操作都使用WorkTask，ABaseFragment有内部线程ABaseTask，ARefreshFragment有分页线程PagingTask。详细信息请分别查看[ABaseFragment](https://github.com/wangdan/AisenForAndroid/wiki/五、ABaseFragment) 、[ARefreshFragment](https://github.com/wangdan/AisenForAndroid/wiki/六、ARefreshFragment)。

 * onPrepare()
 * 