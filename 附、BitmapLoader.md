一行代码加载图片；资源可以来自网络、sdcard、assets、drawable、ContentProvider或者自定义Downloader；加载图片可以配置压缩BitmapCompress；缓存资源二级缓存管理：原始数据保存在originate目录中，压缩缓存保存在compression目录中；回调加载进度和状态；

具体特征如下：

 * 二级缓存
  * originate：原始图片
  * compression：压缩图片，包括配置了id、尺寸、裁剪等操作后的压缩尺寸
 * LRU算法管理
 * 配置Downloader
  * web、sdcard、assets、drawable、contentprovider或者自定义
 * Displayer
 * DownloadProcess
 * BitmapCompress
  * 尺寸配置，可以自行针对加载的图片进行压缩 


## 示例代码
```java
ImageConfig config = new ImageConfig();
// 同一张图片，根据大图或者小图模式会保存不同的压缩缓存，例如大图模式时9宫格或者自动排版时，图片的最大显示尺寸是不一样的
// 不同的二级缓存，使用id区分
if (large)
	config.setId("status_" + large + "_" + AppSettings.getPicLargeMode());
else 
	config.setId("status_thumb");
// 加载失败显示的图片
config.setLoadfaildBitmapRes(R.drawable.bg_timeline_loading);
// 加载中显示的图片
config.setLoadingBitmapRes(R.drawable.bg_timeline_loading);
// 加载的图片的最大尺寸宽度
config.setMaxWidth(imgRect.right - imgRect.left);
// 加载的图片的最大尺寸高度
config.setMaxHeight(imgRect.bottom - imgRect.top);

// 不同情况下，图片压缩方式是不一样的
if (url.equals(picUrls[i].getThumbnail_pic()))
// 小图片不需要压缩
	config.setBitmapCompress(TimelineThumbBitmapCompress.class);
else if (AppSettings.getPicLargeMode() == 1)
// 9宫格图片压缩
	config.setBitmapCompress(Timeline9ggBitmapCompress.class);
else
// 自动排版压缩
	config.setBitmapCompress(TimelineBitmapCompress.class);
					
BitmapLoader.getInstance().display(this, url, imgView, config);

```

## 配置Downloader
```java
// sdcard资源
ImageConfig config = new ImageConfig();
config.setDownloaderClass(SdcardDownloader.class);
BitmapLoader.getInstance().display(null, "/sdcard/aisen.png", imageView, config);

// assets资源
ImageConfig config = new ImageConfig();
config.setDownloaderClass(AssetsDownloader.class);
BitmapLoader.getInstance().display(null, "aisen.png", imageView, config);// 位于asstes/aisen.png


// assets资源
ImageConfig config = new ImageConfig();
config.setDownloaderClass(DrawableDownloader);
BitmapLoader.getInstance().display(null, "aisen", imageView, config);// 位于drawable/aisen.png
		
```

## 配置BitmapDownloader
```java
ImageConfig.setBitmapCompress(Timeline9ggBitmapCompress.class);
```
根据情况，自行对图片进行压缩，压缩后的图片将保留在二级缓存中

## 配置Displayer
```java
ImageConfig.setDisplayer(new FadeInDisplayer());
```

## 配置DownloadProcess
```java
ImageConfig.setProgress(new DownloadProgress());
```
回调图片加载状态，以及加载进度，具体使用请看[PictureFragment](https://github.com/wangdan/AisenWeiBo/blob/master/AisenWeiBo/src/org/aisen/weibo/sina/ui/fragment/picture/PictureFragment.java) 

## 单独下载图片
不需要显示在ImageView，加载图片数据。该方法不是异步方法，如果要获取图片数据，请通过ImageConfig.DownloadProcess回调获取。
```java
BitmapLoader.doDownload(String imageUrl, final ImageConfig config) throws Exception;
```

## 获取缓存图片文件
```java
public File getCacheFile(String url);// 原始图片文件
public File getCompressCacheFile(String url, String imageId);// 缓存图片文件
```

## 清理缓存
```java
public void clearCache();// 只会清理内存中的缓存
```

## 停止下载
// 如果ImageConfig配置了BitmapOwner，例如AbaseFragment，在AbaseFragment的onDestory方法时会调用这个方法，示意当一个界面被销毁时，清理当前界面正在加载的图片
```java
public void cancelPotentialTask(BitmapOwner owner);
```