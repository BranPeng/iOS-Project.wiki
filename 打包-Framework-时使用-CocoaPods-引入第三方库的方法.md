创建 Framework 工程
1. 创建打包工程
   - 打开 Xcode 新建一个工程，选择 Framework & Libray 选项中的 Cocoa Touch Framework ，这里说一下我的 Xcode 版本是 8.3.2 。
 
![image](https://upload-images.jianshu.io/upload_images/1930874-aafe55740841269b.png)

创建工程
  - 假设我的代码中要用到 MBProgressHUD 这个第三方库（比较好演示），然后使用 CocoaPods 在工程中集成 MBProgressHUD ，集成方法和普通项目一模一样。

![image](https://upload-images.jianshu.io/upload_images/1930874-e784335ac2b99cbe.png)

CocoaPods
  - 然后选择工程下的 TestFramework.xcworkspace 重新打开工程。

![image](https://upload-images.jianshu.io/upload_images/1930874-a9ab1e52442fc925.png)

重新打开工程
  - 因为要打包所需的文件，所以这里我自己创建了一个测试类，并在里面使用了 MBProgressHUD 这个库，在实际的打包过程中，直接把需要打包的所有文件拖到该工程中即可。

![image](https://upload-images.jianshu.io/upload_images/1930874-a9ab1e52442fc925.png)

2. 添加公开头文件
  - 选中 Target ，选择 Build Phases - Headers ，可以看出有三个选项，分别是 Public 、Private 、Project ，把需要公开给别人的 .h 文件拖到 Public 中，把不想公开的，即为隐藏的 .h 文件拖到 Project 中。

![image](https://upload-images.jianshu.io/upload_images/1930874-87ca9a6c8fc5f39c.png)
