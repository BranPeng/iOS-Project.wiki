
## 方法一：

第一部分是iOS中怎么设置导航栏下的阴影线；第二部分是怎么去设置这条阴影线的尺寸和颜色。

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

## 方法二：
更改导航栏分割线，只需要在- (void)viewDidLoad  
方法里，添加如下代码即可了

![](https://upload-images.jianshu.io/upload_images/2038046-13f3ba028c8d4ffa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/802/format/webp)

而且可以找出本来导航栏分割线哦，

![](https://upload-images.jianshu.io/upload_images/2038046-a64a9f5d80933eb4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/748/format/webp)

## 方法三：
  ###  --- 修改NavigationBar下划线的颜色

首先，写了一个UIImage的类方法

**UIImage+Common.h**

```
/**
 *  生成指定图片尺寸的纯色图片
 *  @param color 颜色变为图片 size  图片尺寸
 *  @return 新的Image
 */
+(UIImage *)imageWithColor:(UIColor *)color size:(CGSize)size;
```

**UIImage+Common.m**

```
+ (UIImage *)imageWithColor:(UIColor *)color size:(CGSize)size {
    if (!color || size.width <=0 || size.height <=0)
        return nil;    
    CGRect rect = CGRectMake(0.0f, 0.0f, size.width, size.height);
    UIGraphicsBeginImageContextWithOptions(rect.size,NO, 0);
    CGContextRef context =UIGraphicsGetCurrentContext();
    CGContextSetFillColorWithColor(context, color.CGColor);
    CGContextFillRect(context, rect);
    UIImage *image =UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return image;
}
```

其次，在`TabA_RootVC`的`viewWillAppear:`方法中，或是等效的其他地方，添加如下代码：

```
UIImage *colorImage = [UIImage imageWithColor:[UIColor colorWithRed:0 green:0 blue:0 alpha:0.3] size:CGSizeMake(kScreen_Width, 0.34)];
[self.navigationController.navigationBar setShadowImage:colorImage];
```

颜色和尺寸是参照黑线没有消失的时候的状态添加的。
同样的，`UITabBar`上的那条线也可以通过这种方法进行修改，按照需求改变。改变成你想要的颜色。在这里，同样也要说一下将`NavigationBar`下的线去除的方法。

## NavigationBar导航栏底部与self.view的分界线的隐藏

### 第一种方法：不会影响导航栏translucent 半透明的显示

```
#define iOS10 ([[UIDevice currentDevice].systemVersion intValue]>=10?YES:NO)
- (void)viewWillAppear:(BOOL)animated{
    [super viewWillAppear:animated];

    [self.navigationController.navigationBar.subviews enumerateObjectsUsingBlock:^(UIView *view, NSUInteger idx, BOOL *stop) {
        if (iOS10) {
            //iOS10,导航栏的私有接口为_UIBarBackground
            if ([view isKindOfClass:NSClassFromString(@"_UIBarBackground")]) {
                [view.subviews firstObject].hidden = YES;
            }
        }else{
            //iOS10之前导航栏的私有接口为_UINavigationBarBackground
            if ([view isKindOfClass:NSClassFromString(@"_UINavigationBarBackground")]) {
                [view.subviews firstObject].hidden = YES;
            }
        }
    }];
}
```

### 第二种方法：会删除导航栏 translucent 半透明的显示

```
[self.navigationController.navigationBar setBackgroundImage:[UIImage imageNamed:@"你想要的图片"] forBarPosition:UIBarPositionAny barMetrics:UIBarMetricsDefault];    
[self.navigationController.navigationBar setShadowImage:[UIImage new]];
```

### 第三种方法：精简版通用

```
- (void)viewWillAppear:(BOOL)animated{
    [super viewWillAppear:animated];
    if (self.navigationController.navigationBar.translucent) {
        // translucent = YES
        self.navigationController.navigationBar.subviews[0].subviews[1].hidden = YES;
    } else {
        // translucent = NO
        self.navigationController.navigationBar.subviews[0].subviews[0].hidden = YES;
    }
}
```

