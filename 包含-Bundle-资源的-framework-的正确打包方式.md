很多时候我们自己打包一些库给内部用都需要用到资源，而访问资源最好的方式是 bundle 形式，不然放置的图片资源，xib 资源和 sb 资源到处都是，访问也不好！所以一般我们会把自己的库打包成 framework 形式。

## 一. Bundle 的制作

* Xcode 方式制作 Bundle，按图索骥吧！

    创建一个工程，选择 macOS 和 bundle

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle.png)

    改为 iOS 样式，默认是 macOS 样式

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle1.png)

    bundle 配置信息

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle2.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle3.png)

    添加 bundle 的资源

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle4.png)

    选择需要的资源，这里用两张图片做例子

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle5.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle6.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle7.png)

    编译 bundle 和导出 bundle

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle8.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle9.png)

* 快速创建 bundle，文件夹方法

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle10.gif)

## 二.动态 framework 的制作和访问

* 新建一个 cocoa Framework

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle11.png)

* 配置 framework

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle12.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle13.png)

* 导入 bundle

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle14.png)

* 新建自定义文件,并且用动态访问 bundle 方式

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle15.png)

* 设置暴露的头文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle16.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle17.png)

* 编译导出和验证

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle18.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle19.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle20.png)

## 三.静态 framework 的制作和访问

* 静态 framework 的配置，只需要修改 mach-O

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle21.png)

* 修改访问方式

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle22.png)

* 编译和导出静态 framework

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle23.png)

* 导入静态 framework 之后的配置，不再需要 Embedded Binaries，不过需要额外的配置

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle24.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle25.png)

* 验证我们是否加载成功

![](https://github.com/BranPeng/iOS-Project/blob/master/images/bundle26.png)

### 至此，framework 加载和访问 bundle 资源搭建完成！

