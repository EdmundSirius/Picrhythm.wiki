# Picrhythm
<div align="left"><img src="https://raw.githubusercontent.com/wiki/EdmundSirius/Picrhythm/WX20191222-222844@2x.png" width = "158" height =
"212" /></div>
## 功能概述
Picrhythm 可以上传到相册浏览图片以及根据图片分析出标签搜索下载相关的歌曲在播放器中播放

## 使用程序方式
运行程序，将进入相册界面，相册使用瀑布流形式呈现，向下滑动浏览，点击右上角的相册和摄像头图标可以分别从相册中读入图片以及现场拍摄图片。
<div align="left"><img src="https://raw.githubusercontent.com/wiki/EdmundSirius/Picrhythm/WX20191222-222809@2x.png" width = "222" height =
"458" /></div>
点击相册中的一张图片可以进入播放器界面，所选图片将被单独呈现在这个界面中，程序会分析图片并根据分析结果搜索歌曲，搜索完成后会有提示以及下载按钮，点击下载歌曲。

下载完成后将呈现出完整的播放器以及歌曲名歌手名。播放器可以点击开始播放音乐，暂停音乐，回到音乐开头，倒退5秒，向前5秒，以及随机切换一首新的歌曲。
<div align="left"><img src="https://raw.githubusercontent.com/wiki/EdmundSirius/Picrhythm/WX20191222-222240@2x.png" width = "222" height =
"458" /></div>
点击返回可以返回到相册界面，继续浏览、添加照片。

## 程序基本运行过程
1.程序中选用了60余张示例图片，放在 Sample.xcassets 资源文件中，并在 Samples.plist 当中给出示例图片 id 到预定义好的标签的映射

2.程序启动后会对示例图片进行一系列操作，获取一组像素灰度的平均值pHashValues，这组值会在接下来被用于“感知哈希算法”中

3.在相册界面使用UIImagePickerController通过读取系统相册和相机两种方式新增图片，新增图片在生成Photo对象时，其tag参数会通过一个
PhotoAnalysis服务类来进行分析获取

4.传入PhotoAnalysis类的数据除了需要进行分析的UIImage以外还有之前获取一组示例图片的灰度平均值pHashValues，分析过程分为两步：

  4.1同样获取待分析图像的灰度平均值，然后与一组pHashValues进行一一对比得出一组哈希值diffs，取其中的最小值及其对应的tag，若最小值小于阈值7，则返回该tag作为待分析图像的tag

  4.2若上一步的最小哈希值大于阈值7，则通过基于MobileNetV2训练模型的机器学习（CoreML）过程对图像内容进行识别，将识别结果中可能性最大的结果作为tag返回

5.生成 Photo 对象，该对象表示图片及其对应标签，封装有一个 UIImage 对象以及代表标签的一个 String

6.播放器 PlayerViewController 加载完成之后设置图片以及标签，之后调用 QueryService 查询到结果保存为 Track 对象的数组保存，在下载时调用 DownloadService 下载歌曲后初始化播放器 PlayerService ，就可以开始播放，若要切换歌曲，当前歌曲由 PlayerService 当中的一个当前歌曲在搜索结果中的下标和 url 维护，若新的歌曲已经下载过，对 playerService 稍加设置即可，若没有下载过，开始新的下载任务
