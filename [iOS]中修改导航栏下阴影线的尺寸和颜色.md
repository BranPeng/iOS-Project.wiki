这篇文章包括两个部分，第一部分是iOS中怎么设置导航栏下的阴影线；第二部分是怎么去设置这条阴影线的尺寸和颜色。

### 1. iOS中怎么设置导航栏下的阴影线？

```
[self.navigationController.navigationBar setShadowImage:[UIImage imageNamed:@"line_opacity"]];
```

这个是系统提供的方法，当然，这里的`UIImage`可以是UI设计师给的图片。同时你也可以使用纯色来作为阴影线，但是，你需要借助以下分类来获得一张纯色图片。

具体代码如下：

```
#import "UIImage+Image.h"

@implementation UIImage (Image)
    
+ (UIImage *)imageWithColor:(UIColor *)color {
    // 描述矩形
    CGRect rect = CGRectMake(0.0f, 0.0f, 1.0f, 1.0f);
    // 开启位图上下文
    UIGraphicsBeginImageContext(rect.size);
    // 获取位图上下文
    CGContextRef context = UIGraphicsGetCurrentContext();
    // 使用color演示填充上下文
    CGContextSetFillColorWithColor(context, [color CGColor]);
    // 渲染上下文
    CGContextFillRect(context, rect);
    // 从上下文中获取图片
    UIImage *theImage = UIGraphicsGetImageFromCurrentImageContext();
    // 结束上下文
    UIGraphicsEndImageContext();
    
    return theImage;
}

@end
```

这是一个 `UIImage` 的分类，这个分类有一个分类方法，给该方法传入一个 `UIColor` 的实例对象就可以获得一张大小为 1.0 × 1.0 的纯色图片。

### 2. 怎么去设置这条阴影线的尺寸和颜色？

* 没有办法，最后我想了一个投机的方法。这个方法也是你或许可以借鉴的。先补充一点UI知识，我这里@2x的图片是两个像素点（因为苹果默认这个阴影高度就是两个像素），那对应的@3x的图片就是3个像素点。

* 好，继续。如下图所示，我让 UI 设计师给我两张图片，第一张 @2x 的图片一半的像素（一个像素点）是白色（导航栏背景颜色，和导航栏背景颜色一致就是为了让多出来的一个像素和背景色一致，这样看起来就像是上部多出来的一个像素是属于上方导航栏的），另一半像素（一个像素点）的颜色是需要的分割线的颜色。而 @3x 的图片上部两个像素点是白色，下部一个像素点是需要的分割线的颜色。

![](https://upload-images.jianshu.io/upload_images/2122663-9c0a582e024912c9?imageMogr2/auto-orient/strip%7CimageView2/2/w/392/format/webp)

