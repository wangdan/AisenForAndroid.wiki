一行代码加载图片；资源可以来自网络、sdcard、assets、drawable、ContentProvider或者自定义Downloader；加载图片可以配置压缩BitmapCompress；缓存资源二级缓存管理：原始数据保存在originate目录中，压缩缓存保存在compression目录中；回调加载进度和状态；

## 示例代码
```java
BitmapLoader.display(BitmapOwner owner, String url, ImageView imageView, ImageConfig ImageConfig)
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