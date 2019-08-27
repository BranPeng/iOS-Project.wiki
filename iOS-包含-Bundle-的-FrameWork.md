## 第一节，制作 Bundle

新建工程 Bundle

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework.png)

    Base SDK 改成 iOS

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework1.png)

    COMBINE_HIDPI_IMAGES 改成 NO

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework2.png)

    Installation Directory 这个貌似不用管

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework3.png)

    Skip Install 改成YES

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework4.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework5.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework6.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework7.png)

## 第二节，制作 动态 FrameWork

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework8.png)

    Build Active Architecture Only 改成NO

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework9.png)

    Mach-O Type 改为 Dynamic Library

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework10.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework11.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework12.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework13.png)

```
NSBundle *dynamicBundle = [NSBundle bundleForClass:[DynamicView class]];

NSURL *bundelURL = [dynamicBundle URLForResource:@"ResourcePackage" withExtension:@"bundle"];

NSBundle *imageBundle = [NSBundle bundleWithURL:bundelURL];

NSString *path = [imageBundle pathForResource:@"y" ofType:@"jpg"];

UIImageView *imageView = [[UIImageView alloc] initWithFrame:self.bounds];

imageView.image = [UIImage imageWithContentsOfFile:path];

```

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework14.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework15.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework16.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework17.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework18.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework19.png)

## 第三节，制作 静态 FrameWork

    Build Active Architecture Only 改成NO

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework20.png)

    Mach-O Type 改为 Static Library

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework21.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework22.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework23.png)

```
NSString *bundlePaht = [[NSBundle mainBundle] pathForResource:@"Static.framework/ResourcePackage" ofType:@"bundle"];

NSBundle *imageBundle = [NSBundle bundleWithPath:bundlePaht];

NSString *path = [imageBundle pathForResource:@"y" ofType:@"jpg"];

UIImageView *imageView = [[UIImageView alloc] initWithFrame:self.bounds];

imageView.image = [UIImage imageWithContentsOfFile:path];

```

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework24.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework25.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework26.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework27.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework28.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework29.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework30.png)

![](https://github.com/BranPeng/iOS-Project/blob/master/images/framework31.png)