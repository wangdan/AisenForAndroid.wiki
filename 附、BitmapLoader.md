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
if (large)
	config.setId("status_" + large + "_" + AppSettings.getPicLargeMode());
else 
	config.setId("status_thumb");
config.setLoadfaildBitmapRes(R.drawable.bg_timeline_loading);
config.setLoadingBitmapRes(R.drawable.bg_timeline_loading);
config.setMaxWidth(imgRect.right - imgRect.left);
config.setMaxHeight(imgRect.bottom - imgRect.top);
if (url.equals(picUrls[i].getThumbnail_pic()))
	config.setBitmapCompress(TimelineThumbBitmapCompress.class);
else if (AppSettings.getPicLargeMode() == 0)
	config.setBitmapCompress(Timeline9ggBitmapCompress.class);
else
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