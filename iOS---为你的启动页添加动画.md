## 方法一

### OC

在 AppDelegate 中的

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions;
```

方法中添加动画效果，具体实现如下：

* 获取 LaunchScreen 中的 view（这需要你的应用启动页设置为 LaunchScreen）

```
UIViewController *viewController = [[UIStoryboard storyboardWithName:@"LaunchScreen" bundle:nil] instantiateViewControllerWithIdentifier:@"LaunchScreen"];
UIView *launchView = viewController.view;
```

* 将 view 添加到 window 上

```
[self.window addSubview:launchView];
```

* 实现 view 的动画

```
[UIView animateWithDuration:1.3f delay:0.1f options:UIViewAnimationOptionBeginFromCurrentState animations:^{
    launchView.alpha = 0.0f;
    launchView.layer.transform = CATransform3DScale(CATransform3DIdentity, 1.3f, 1.3f, 1.0f);
} completion:^(BOOL finished) {
    [launchView removeFromSuperview];
}];
```

这里将 view 放大显示并且同时消失，记得在动画结束时将 view 移除掉。

### swift

上述方法将启动页的 ViewController 拿到，所以可以将其上的多个控件一起处理，形成比较和谐的效果。但是也有很多启动页都由一张图片构成，所以在这里，我们可以直接拿到图片，进行处理。

* 一个获取启动图片的函数（这谜一般的对齐）

```
func launchImage() -> UIImage {
        
        var launchImage     : UIImage!
        var viewOrientation : String!
        let viewSize        = UIScreen.main.bounds.size
        let orientation     = UIApplication.shared.statusBarOrientation
        //  获取屏幕方向
        if orientation == .landscapeLeft || orientation == .landscapeRight {
            viewOrientation = "Landscape"
        } else {
            viewOrientation = "Portrait"
        }
        let imagesInfo = Bundle.main.infoDictionary!["UILaunchImages"]
            for dic: Dictionary<String, String> in imagesInfo as! Array {
            
            let imageSize = CGSizeFromString(dic["UILaunchImageSize"]!)
            if imageSize.equalTo(viewSize) && viewOrientation == dic["UILaunchImageOrientation"]! as String {
                
                launchImage = UIImage(named: dic["UILaunchImageName"]!)
            }
        }
        return launchImage
    }
```

在这里，获取的是 Assets 中的启动页。

* 在 viewDidLoad() 中添加 UIImageView，设置图片

```
override func viewDidLoad() {
        super.viewDidLoad()

        //  添加启动页
        let launchImageView = UIImageView(frame: self.view.bounds)
        launchImageView.image = self.launchImage()
        view.addSubview(launchImageView)

        UIView.animate(withDuration: 1, delay: 1, options: .curveEaseIn, animations: {
                
            launchImageView.transform = CGAffineTransform(scaleX: 1.5, y: 1.5)
            launchImageView.alpha = 0
        }) { (finished) in
            
            launchImageView.removeFromSuperview()
        }
    }
```

* 动画处理，同上。

### 问题
在处理第二种方案时，发现这个动画只能加在 Initial View Controller 中，否则动画没有效果。

## 方法二
通过直接获取启动页来设置一些简单过渡动画

```
/**传统的方式，需要根据各种机型的尺寸去处理不同的图片，
该方式在每每有新机型出现的时候，弊端就及其明显，
这里主要借鉴了Stack Overflow上的一篇文章
(http://stackoverflow.com/users/1320010/cherpak-evgeny)，
通过获取LaunchImage来通配性的加上简易的过渡动画*/

//获取窗口尺寸
CGSize viewSize = self.window.bounds.size;
//默认应用为竖屏
//横屏请设置成 @"Landscape"
NSString *viewOrientation = @"Portrait";    
NSString *launchImageName = nil;
//获取LaunchImage的信息数组
NSArray *launchimagesArr = [[[NSBundle mainBundle] infoDictionary] valueForKey:@"UILaunchImages"];
//快速遍历包含启动页信息的数组
for (NSDictionary *dict in launchimagesArr)
{
//拿到启动页的图片尺寸大小
    CGSize imageSize = CGSizeFromString(dict[@"UILaunchImageSize"]);
    //图片尺寸与窗口尺寸一致并且方向关键信息也一致时
    if (CGSizeEqualToSize(imageSize, viewSize) && [viewOrientation isEqualToString:dict[@"UILaunchImageOrientation"]])
    {
//满足上述条件时，持有下此时的启动图片名称
        launchImageName = dict[@"UILaunchImageName"];
    }
}

//实例一个跟启动页一样的伪启动页launchView
UIImageView *launchView = [[UIImageView alloc] initWithImage:[UIImage imageNamed:launchImageName];
launchView.frame = self.window.bounds;
launchView.contentMode = UIViewContentModeScaleAspectFill;
//将其加载Window上
[self.window addSubview:launchView];

//设置动画将伪启动页逐渐透明和移除，实现启动页渐渐消失的简易过渡动画
[UIView animateWithDuration:2.0f
                      delay:0.0f
                    options:UIViewAnimationOptionBeginFromCurrentState
                 animations:^{
                     //动画效果
                     launchView.alpha = 0.0f;
                     launchView.layer.transform = CATransform3DScale(CATransform3DIdentity, 1.2, 1.2, 1);
                     
                 }
                 completion:^(BOOL finished) {
                     //动画效果完成后，移除伪启动页
                     [launchView removeFromSuperview];
                 }];
```

## 方法三
### 延迟启动页以及启动页动画

1、单纯的延长启动页

```
UIImageView *lanuchImgV;
  UIImageView *loadImgV;

-(void)delayAnimotion{
    // 注意:一定要在[self.window makeKeyAndVisible]之后添加imageView
    lanuchImgV = [[UIImageView alloc] initWithFrame:self.window.bounds];
    lanuchImgV.image = [self launchImage];
    [self.window addSubview:lanuchImgV];
    [self.window bringSubviewToFront:lanuchImgV];
    
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(5 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        [UIView animateWithDuration:0.7 animations:^{
            lanuchImgV.alpha = 0.05;
            lanuchImgV.transform = CGAffineTransformMakeScale(1.5, 1.5);
        } completion:^(BOOL finished) {
            [lanuchImgV removeFromSuperview];
        }];
        
    });

// 获取启动页图片
- (UIImage *)launchImage
{
    UIImage *lauchImage = nil;
    NSString *viewOrientation = nil;
    CGSize viewSize = [UIScreen mainScreen].bounds.size;
    UIInterfaceOrientation orientation = [[UIApplication sharedApplication] statusBarOrientation];
    if (orientation == UIInterfaceOrientationLandscapeLeft || orientation == UIInterfaceOrientationLandscapeRight) {
        viewOrientation = @"Landscape";
    } else {
        viewOrientation = @"Portrait";
    }
    NSArray *imagesDictionary = [[[NSBundle mainBundle] infoDictionary] valueForKey:@"UILaunchImages"];
    for (NSDictionary *dict in imagesDictionary) {
        
        CGSize imageSize = CGSizeFromString(dict[@"UILaunchImageSize"]);
        if (CGSizeEqualToSize(imageSize, viewSize) && [viewOrientation isEqualToString:dict[@"UILaunchImageOrientation"]]) {
            lauchImage = [UIImage imageNamed:dict[@"UILaunchImageName"]];
        }
    }
    return lauchImage;
}


}
```

2、启动页动画

```
-(void)animotion{
    // 注意:一定要在[self.window makeKeyAndVisible]之后添加imageView
    lanuchImgV = [[UIImageView alloc] initWithFrame:self.window.bounds];
    lanuchImgV.image = [self launchImage];
    [self.window addSubview:lanuchImgV];
    [self.window bringSubviewToFront:lanuchImgV];
    // 这里做了0.8秒的延迟执行，因为我发现如果不做延迟，动画执行会有卡顿现象，具体原因不明，有知道的烦请告知下
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(0.8 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        [self showLoadImg];
        //        [UIView animateWithDuration:1.2 animations:^{
        //            launchImageView.alpha = 0.0;
        //            launchImageView.transform = CGAffineTransformMakeScale(1.2, 1.2);
        //        } completion:^(BOOL finished) {
        //            [launchImageView removeFromSuperview];
        //        }];
    });
}

- (UIImage *)launchImage
{
    UIImage *lauchImage = nil;
    NSString *viewOrientation = nil;
    CGSize viewSize = [UIScreen mainScreen].bounds.size;
    UIInterfaceOrientation orientation = [[UIApplication sharedApplication] statusBarOrientation];
    if (orientation == UIInterfaceOrientationLandscapeLeft || orientation == UIInterfaceOrientationLandscapeRight) {
        viewOrientation = @"Landscape";
    } else {
        viewOrientation = @"Portrait";
    }
    NSArray *imagesDictionary = [[[NSBundle mainBundle] infoDictionary] valueForKey:@"UILaunchImages"];
    for (NSDictionary *dict in imagesDictionary) {
        
        CGSize imageSize = CGSizeFromString(dict[@"UILaunchImageSize"]);
        if (CGSizeEqualToSize(imageSize, viewSize) && [viewOrientation isEqualToString:dict[@"UILaunchImageOrientation"]]) {
            lauchImage = [UIImage imageNamed:dict[@"UILaunchImageName"]];
        }
    }
    return lauchImage;
}


- (void)showLoadImg {
    loadImgV = [[UIImageView alloc] init];
    loadImgV.backgroundColor = [UIColor clearColor];
    if (Is_Iphone_X) {
        loadImgV.frame = CGRectMake(ScreenWidth/2-78, 433, 155, 12);
    }else {
        if (ScreenHeight == 480) {
            loadImgV.frame = CGRectMake(ScreenWidth/2-78, 243, 155, 12);
        }else if (ScreenHeight == 568) {
            loadImgV.frame = CGRectMake(ScreenWidth/2-78, 290, 155, 12);
        }else if (ScreenHeight == 1334/2) {
            loadImgV.frame = CGRectMake(ScreenWidth/2-78, 346, 155, 12);
        }else if (ScreenHeight == 2208/3) {
            loadImgV.frame = CGRectMake(ScreenWidth/2-78, 390, 155, 12);
        }
    }
    loadImgV.animationImages = [self animationImages]; //获取Gif图片列表
    loadImgV.animationDuration = 0.9;     //执行一次完整动画所需的时长
    loadImgV.animationRepeatCount = 1;  //动画重复次数
    [loadImgV startAnimating];
    [self.window addSubview:loadImgV];
    [self performSelector:@selector(hideLoadImg) withObject:self afterDelay:1.5];
}


#pragma mark -- 动画
- (NSMutableArray *)animationImages {
    NSMutableArray *imagesArr = [NSMutableArray array];
    for (int i = 3; i < 31; i++) {
        NSString *strImg = [NSString stringWithFormat:@"new_loading_%02d.png",i];
        NSString *path = [[NSBundle mainBundle] pathForResource:strImg ofType:nil];
        UIImage *image = [UIImage imageWithContentsOfFile:path];
        [imagesArr addObject:image];
    }
    return imagesArr;
}


- (void)hideLoadImg {
    loadImgV.hidden = YES;

    [UIView animateWithDuration:0.7 animations:^{
        lanuchImgV.alpha = 0.05;
        lanuchImgV.transform = CGAffineTransformMakeScale(1.5, 1.5);
    } completion:^(BOOL finished) {
        [loadImgV removeFromSuperview];
        [lanuchImgV removeFromSuperview];
    }];
    
}

```