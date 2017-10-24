欢迎
===
### 2017-10-24 polyv-android-sdk-2.0-demo v2.0.6
### 新增功能
* 视频广告按照分类生效。

### 新增接口
* `PolyvVideoView`增加`setViewerName`设置观众名称接口。
* `PolyvVideoView`增加`setViewerParam`设置观众额外参数接口。

### 功能完善&bug修复
* 修复在视频播放界面切换视频多次后闪退的问题。
* 修复播放某些视频或者在播放视频中拖动进度会提示视频异常结束错误的问题。
* 完善播放和下载错误提示文本。增加对用户自行解决问题有帮助的文本。见`PolyvErrorMessageUtils`。

### 已知未修复bug
* 转存拼接视频无法正常播放完成。

### 升级jar包
* polyvPlayer2.0.5.jar -> polyvPlayer2.0.6.jar
* polyvSub2.0.5.jar -> polyvSub2.0.6.jar
* polyvDownload2.0.5.jar -> polyvDownload2.0.6.jar
* polyvUpload2.0.5.jar -> polyvUpload2.0.6.jar
* polyvWidget0.5.1.6.jar -> polyvWidget0.5.1.7.jar

### 移除jar包
* relinker-1.2.2.jar

### 升级so库
* libijkffmpeg.so

### 升级源码包
* polyvDownloadSources2.0.5.jar -> polyvDownloadSources2.0.6.jar
* polyvPlayerSources2.0.5.jar -> polyvPlayerSources2.0.6.jar
* polyvUploadSources2.0.5.jar -> polyvUploadSources2.0.6.jar

API文档请看[v2.0.6 API](http://demo.polyv.net/polyv/android/sdk/2.0.6/api/index.html)

### 2017-9-6 polyv-android-sdk-2.0-demo v2.0.5
### 新增功能
* 播放增加源文件播放支持。
* 下载增加队列功能。
* 下载增加源文件下载支持。
* 视频异常结束增加保存播放进度。
* demo中在线视频列表添加上拉可以加载更多数据。

### 修改功能
* 修改播放错误提示内容，并且代码移动到`PolyvErrorMessageUtils`。
* 修改下载错误提示内容，并且代码移动到`PolyvErrorMessageUtils`。
* demo中修改从课程列表下载视频时的操作逻辑。

### 新增接口
* 下载增加获取下载目录下载视频列表`getDownloadDirVideoList`，删除下载目录`deleteDownloaderDir`的工具方法，方法在`PolyvDownloaderUtils`中。
* `PolyvDownloaderManager`增加`setDownloadQueueCount`设置下载队列总数的接口。`PolyvApplication`类中有调用该接口。

### 功能完善&bug修复
* 修复seekTo到视频最后几秒会出现视频异常结束的问题。
* 修复在`PolyvVideoView`的`setOnPreparedListener`回调方法中调用`PolyvVideoView`的`seekTo`方法没有起作用的问题。
* 从设置系统亮度更改为设置当前窗口的亮度，并移除`android.permission.WRITE_SETTINGS`权限。
* 修复播放视频广告或者片头时切换其他视频，release并发引起崩溃的问题。
* 修复切换视频的时候，出现只有部分区域的图像被清除的问题。
* 完善权限提示功能。
* 修复上传功能在release apk中不能正常使用的问题。
* 修复demo中在线视频列表界面由于下载对话框未弹出时退出界面会发生崩溃的问题。

### 升级jar包
* polyvPlayer2.0.4.jar -> polyvPlayer2.0.5.jar
* polyvSub2.0.4.jar -> polyvSub2.0.5.jar
* polyvDownload2.0.4.jar -> polyvDownload2.0.5.jar
* polyvUpload2.0.4.jar -> polyvUpload2.0.5.jar
* polyvWidget0.5.1.5.jar -> polyvWidget0.5.1.6.jar

### 升级so库
* libijkffmpeg.so

### 升级源码包
* polyvDownloadSources2.0.4.jar -> polyvDownloadSources2.0.5.jar
* polyvPlayerSources2.0.4.jar -> polyvPlayerSources2.0.5.jar
* polyvUploadSources2.0.4.jar -> polyvUploadSources2.0.5.jar

API文档请看[v2.0.5 API](http://demo.polyv.net/polyv/android/sdk/2.0.5/api/index.html)

### 2017-8-15 polyv-android-sdk-2.0-demo v2.0.4
### 功能完善&bug修复
* 修复某些视频无法播放的问题。
* 修复打开视频播放，视频还在加载 loading 切换到其他界面（切换到后台），视频加载完成后在后台播放的问题。

### 升级jar包
* polyvPlayer2.0.3.jar -> polyvPlayer2.0.4.jar
* polyvSub2.0.3.jar -> polyvSub2.0.4.jar
* polyvDownload2.0.3.jar -> polyvDownload2.0.4.jar
* polyvUpload2.0.3.jar -> polyvUpload2.0.4.jar

### 升级so库
* libijkffmpeg.so

### 升级源码包
* polyvDownloadSources2.0.3.jar -> polyvDownloadSources2.0.4.jar
* polyvPlayerSources2.0.3.jar -> polyvPlayerSources2.0.4.jar
* polyvUploadSources2.0.3.jar -> polyvUploadSources2.0.4.jar

API文档请看[v2.0.4 API](http://demo.polyv.net/polyv/android/sdk/2.0.4/api/index.html)

### 2017-7-19 polyv-android-sdk-2.0-demo v2.0.3
### 修改功能
* 播放界面的错误提示从Toast改为AlertDialog，并且增加了默认提示。在`PolyvPlayerActivity`中。
* 下载界面的错误提示从Toast改为AlertDialog，并且增加了默认提示。在`PolyvDownloadListViewAdapter`中。

### 功能完善&bug修复
* 修复视频信息加载失败的问题。
* 修复PolyvVideoView中setVideoPath和release并发崩溃的问题。
* 修复视频下载完成后，去掉SDK的存储权限，播放本地视频时，会提示“本地文件损坏”的问题。修改为在播放视频的时候如果是必须从本地播放，就判断是否有读写存储设备权限。
* 修复只有片头广告，没有片头的情况下，无法播放片尾广告的问题。
* 修复android6.0以上当第一次安装app后登录，没有授予读写存储设备权限，设置的路径，和第二次已经授予app读写存储设备权限后登录设置的路径，不一致的问题。在`PolyvApplication`中。
* 修复demo中进入下载列表和进入上传列表没有请求动态权限的问题。在`PolyvMainActivity`中。
* 修复demo中下载界面点击下载全部没有判断权限的问题。在`PolyvDownloadListViewAdapter`中。
* 修改demo中下载没有权限提示：检测到拒绝写入SD卡，请先为应用程序分配权限，再重新下载 -> 检测到拒绝写入存储设备，请先为应用程序分配权限，再重新下载。在`PolyvDownloadListViewAdapter`中。
* 修改demo中从下载列表进行播放，必须从本地播放视频。在`PolyvDownloadListViewAdapter`中。
* 视频播放增加两个错误类型。在`PolyvPlayerActivity`中。
* 视频下载增加两个错误类型。在`PolyvDownloadListViewAdapter`中。

### 升级jar包
* polyvPlayer2.0.2.jar -> polyvPlayer2.0.3.jar
* polyvSub2.0.2.jar -> polyvSub2.0.3.jar
* polyvDownload2.0.2.jar -> polyvDownload2.0.3.jar
* polyvUpload2.0.2.jar -> polyvUpload2.0.3.jar

### 升级源码包
* polyvDownloadSources2.0.2.jar -> polyvDownloadSources2.0.3.jar
* polyvPlayerSources2.0.2.jar -> polyvPlayerSources2.0.3.jar
* polyvUploadSources2.0.2.jar -> polyvUploadSources2.0.3.jar

API文档请看[v2.0.3 API](http://demo.polyv.net/polyv/android/sdk/2.0.3/api/index.html)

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