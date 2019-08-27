在制作 FrameWork 的时候 Mach-O Type 选择有两个，本篇是 Static Librar。

### 1、创建Bundle工程

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static.png)

### 2、修改 Base SDK

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static1.png)

### 3、修改 COMBINE_HIDPI_IMAGES

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static2.png)

### 4、修改 Skip Install

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static3.png)

### 5、引入图片文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static4.png)

### 6、创建Plist文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static5.png)

### 7、创建XIB文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static6.png)

### 8、拖放按钮 创建代码文件 连线

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static7.png)

### 9、拖放按钮 创建代码文件 连线

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static8.png)

### 10、检查文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static9.png)

### 11、编译bundle

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static10.png)

### 12、创建FrameWork项目

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static11.png)

### 13、修改 Build Active Architecture Only

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static12.png)

### 14、修改 Mach-O Type

    注意，这里是静态库。

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static13.png)

### 15、引入代码

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static14.png)

### 16、引入bundle

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static15.png)

### 17、写代码

写代码访问资源文件，这里是静态库资源的访问方式，完整的代码在文章末尾。

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static16.png)

### 18、暴露文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static17.png)

### 19、暴露文件

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static18.png)

### 20、编译FrameWork文件，设置Scheme

做这一步的目的是为了让这个FrameWork 同时支持真机和模拟器运行。

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static19.png)

### 21、编译模拟器版本

随便选个模拟器，按下 Command + B

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static20.png)

### 22、编译真机版本

选择“Generic iOS Device”，按下 Command + B

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static21.png)

### 23、合并

合并使用到的命令，根据你的FrameWork名称做相应的替换。

```
lipo -create Release-iphoneos/Yuency.framework/Yuency Release-iphonesimulator/Yuency.framework/Yuency -output Yuency

```

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static22.png)

### 24、创建App工程进行测试

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static23.png)

### 25、引入FrameWork 1

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static24.png)

### 26、引入FrameWork 2

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static25.png)

### 27、Command + R

![](https://github.com/BranPeng/iOS-Project/blob/master/images/static26.png)

### 必要的代码

SunView.h

```
#import <UIKit/UIKit.h>

NS_ASSUME_NONNULL_BEGIN

@interface SunView : UIView

/// 中间按钮
@property (weak, nonatomic) IBOutlet UIButton *buttonCenter;

- (instancetype)initWithFrameStatic:(CGRect)frame;

+ (instancetype)initFromXIBStatic;

+ (void)showPlistContentStatic;

@end

NS_ASSUME_NONNULL_END
```

SunView.m

```
#import "SunView.h"

@implementation SunView


- (IBAction)actionButton:(UIButton *)sender {

    NSLog(@"按钮点击相应!");
}

- (instancetype)initWithFrameStatic:(CGRect)frame {
    
    if (self = [super initWithFrame:frame]) {
        
        NSString *bundlePaht = [[NSBundle mainBundle] pathForResource:@"Yuency.framework/Work" ofType:@"bundle"];
        
        NSBundle *myBundle = [NSBundle bundleWithPath:bundlePaht];
        
        NSString *path = [myBundle pathForResource:@"a" ofType:@"jpg"];
        
        UIImageView *imageView = [[UIImageView alloc] initWithFrame:self.bounds];
        
        imageView.image = [UIImage imageWithContentsOfFile:path];

        [self addSubview:imageView];
        
    }
    return self;
}

+ (instancetype)initFromXIBStatic {
    
    NSString *bundlePaht = [[NSBundle mainBundle] pathForResource:@"Yuency.framework/Work" ofType:@"bundle"];
    
    NSBundle *myBundle = [NSBundle bundleWithPath:bundlePaht];
    
    SunView *view = [myBundle loadNibNamed:@"SunView" owner:nil options:nil].firstObject;
    
    return view;
}

+ (void)showPlistContentStatic {
    
    NSString *bundlePaht = [[NSBundle mainBundle] pathForResource:@"Yuency.framework/Work" ofType:@"bundle"];
    
    NSBundle *myBundle = [NSBundle bundleWithPath:bundlePaht];
    
    NSString *p = [myBundle pathForResource:@"b" ofType:@"plist"];
    
    NSDictionary *dic = [NSDictionary dictionaryWithContentsOfFile:p];
    
    NSLog(@"文件内容: %@", dic);
}

@end
```