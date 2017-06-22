欢迎
===
### 2017-6-22 polyv-android-sdk-2.0-demo v2.0.2
### 新增功能
* 下载增加vid判断，并增加一个错误类型。

### 功能完善&bug修复
* 增加视频播放兼容性。
* 修复android6.0以下倍速播放声音变调的问题。
* 修复PolyvVideoView的release方法并发引发崩溃的问题。
* 修复连续切换视频会导致崩溃的问题。
* 修复1.0版本的视频下载文件，无法兼容播放的问题。
* 修复了一个字幕功能会产生内存溢出的问题。
* 下载增加文件是否已经下载完成判断。如果已经存在了视频文件，则马上进行进度回调（进度回调中的进度为1，总进度也是1）。然后马上进行下载完成回调。

### 升级jar包
* polyvPlayer2.0.1.jar -> polyvPlayer2.0.2.jar
* polyvSub2.0.1.jar -> polyvSub2.0.2.jar
* polyvDownload2.0.1.jar -> polyvDownload2.0.2.jar
* polyvUpload2.0.1.jar -> polyvUpload2.0.2.jar
* polyvWidget0.5.1.4.jar -> polyvWidget0.5.1.5.jar
* ijkplayer-exo-0.7.7.1.jar -> ijkplayer-exo-0.8.0.1.jar
* ijkplayer-java-0.7.7.1.jar -> ijkplayer-java-0.8.0.1.jar

### 升级源码包
* polyvDownloadSources2.0.1.jar -> polyvDownloadSources2.0.2.jar
* polyvPlayerSources2.0.1.jar -> polyvPlayerSources2.0.2.jar
* polyvUploadSources2.0.1.jar -> polyvUploadSources2.0.2.jar

API文档请看[v2.0.2 API](http://demo.polyv.net/polyv/android/sdk/2.0.2/api/index.html)
***
##### 欢迎来到Polyv-android-sdk-2.0-demo的Wiki。
##### 文档内容中的代码都可以从项目中找到。
##### 如果本内容与代码不符，以代码为准。
##### 如果发现内容不符，请好心的提醒我们，我们将马上修改，thanks。