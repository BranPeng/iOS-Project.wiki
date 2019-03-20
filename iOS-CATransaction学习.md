### CATransaction

```
事务类,可以对多个layer的属性同时进行修改.它分隐式事务,和显式事务.
区分隐式动画和隐式事务：隐式动画通过隐式事务实现动画 。
```

**1.隐式事务**

```
除显式事务外,任何对于CALayer属性的修改,都是隐式事务.这样的事务会在run-loop中被提交.
```

```
- (void)viewDidLoad {
    //初始化一个layer,添加到主视图
    layer=[CALayer layer];
    layer.bounds = CGRectMake(0, 0, 200, 200);
    layer.position = CGPointMake(160, 250);
    layer.backgroundColor = [UIColor redColor].CGColor;
    layer.borderColor = [UIColor blackColor].CGColor;
    layer.opacity = 1.0f;
    [self.view.layer addSublayer:layer];    
    [super viewDidLoad];
}

-(IBAction)changeLayerProperty
{
    //设置变化动画过程是否显示，默认为YES不显示
    [CATransaction setDisableActions:NO];
    //设置圆角
    layer.cornerRadius = (layer.cornerRadius == 0.0f) ? 30.0f : 0.0f;
    //设置透明度
    layer.opacity = (layer.opacity == 1.0f) ? 0.5f : 1.0f;
}
```

**2. 显式事务**

```
通过明确的调用begin,commit来提交动画
```
```
    [CATransaction begin];
    //显式事务默认开启动画效果,kCFBooleanTrue关闭
    [CATransaction setValue:(id)kCFBooleanFalse
                     forKey:kCATransactionDisableActions];
    //动画执行时间
    [CATransaction setValue:[NSNumber numberWithFloat:1.0f] forKey:kCATransactionAnimationDuration];
    //[CATransaction setAnimationDuration:[NSNumber numberWithFloat:5.0f]];
    self.layer.cornerRadius = (self.layer.cornerRadius == 0.0f) ? 30.0f : 0.0f;
    self.layer.opacity = (self.layer.opacity == 1.0f) ? 0.5f : 1.0f;
    
    [CATransaction commit];
```

**3.事务嵌套**

```
    [CATransaction begin];
    
    [CATransaction setDisableActions:YES];
    
    self.layer.cornerRadius = (self.layer.cornerRadius == 0.0f) ? 30.0f : 0.0f;
    
    [CATransaction commit];
    
    //上面的动画并不会立即执行，需要等最外层的commit
    
    [NSThread sleepForTimeInterval:1];
    
    //显式事务默认开启动画效果,kCFBooleanTrue关闭
    
    [CATransaction setValue:(id)kCFBooleanFalse
     
                     forKey:kCATransactionDisableActions];
    
    //动画执行时间
    
    [CATransaction setValue:[NSNumber numberWithFloat:1.0f] forKey:kCATransactionAnimationDuration];
    
    //[CATransaction setAnimationDuration:[NSNumber numberWithFloat:5.0f]];
    
    self.layer.cornerRadius = (self.layer.cornerRadius == 0.0f) ? 30.0f : 0.0f;
    
    [CATransaction commit];
```