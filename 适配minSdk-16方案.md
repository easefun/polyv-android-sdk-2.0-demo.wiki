点播项目自2.18.4开始使用android-gif-drawable:1.2.23版本，而这个版本仅支持minSDK 17+设备运行。如果开发者需求场景需要兼容到minSDK 16 设备上运行，故此提供降级方案。

## 解决方案
强制指定android-gif-drawable版本为1.2.8，然后修改minSdkVersion = 16 即可支持
```groovy
//这里举例用了android-gif-drawable 1.2.8
api ('pl.droidsonroids.gif:android-gif-drawable:1.2.8'){
	force = true
}