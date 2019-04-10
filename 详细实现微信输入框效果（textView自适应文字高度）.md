类似微信输入框，评论View,随着文字增加，textView自增长高度.

Demo效果:

![](https://upload-images.jianshu.io/upload_images/304825-2e8eefff9d5f895e.gif?imageMogr2/auto-orient/strip%7CimageView2/2/w/324/format/webp)

Demo演示:

1.添加底部View,到最底部

1.1 底部View都是显示到最下面，并且都是固定死的,采用Xib或者storyboard搭建

![](https://upload-images.jianshu.io/upload_images/304825-270694b49519db38.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

2.搭建底部View

![](https://upload-images.jianshu.io/upload_images/304825-985c5978e1576da0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

![](https://upload-images.jianshu.io/upload_images/304825-045a8c5c88974908.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

3.拖线

3.1 获取底部View距离底部的约束，做键盘弹出效果，底部View随着键盘弹出，而往上移动效果

![](https://upload-images.jianshu.io/upload_images/304825-13bc692ee35c4506.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

```
 // 监听键盘弹出
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(keyboardWillChangeFrame:) name:UIKeyboardWillChangeFrameNotification object:nil];
    
    // 键盘弹出会调用
- (void)keyboardWillChangeFrame:(NSNotification *)note
{
    // 获取键盘frame
    CGRect endFrame = [note.userInfo[UIKeyboardFrameEndUserInfoKey] CGRectValue];
    
    // 获取键盘弹出时长
    CGFloat duration = [note.userInfo[UIKeyboardAnimationDurationUserInfoKey] floatValue];
    
    // 修改底部视图距离底部的间距
    _bottomCons.constant = _bottomCons.constant == 0?endFrame.size.height:0;
    
    // 约束动画
    [UIView animateWithDuration:duration animations:^{
        [self.view layoutIfNeeded];
    }];
}
```

3.2 获取底部View高度的约束，当文字修改，去修改底部View整体高度

![](https://upload-images.jianshu.io/upload_images/304825-7ef6ae5f4f56e4b8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

3.3 获取文本框输入框

![](https://upload-images.jianshu.io/upload_images/304825-7e59346984fc7900.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

4.监听文本输入框，文字高度改变

修改底部高度约束就好了

```
    // 监听文本框文字高度改变
    _inputView.yz_textHeightChangeBlock = ^(NSString *text,CGFloat textHeight){
        // 文本框文字高度改变会自动执行这个block，修改底部View的高度
        // 设置底部条的高度 = 文字高度 + textView距离上下间距高度（10 = 上（5）下（5）间距总和）
        _bottomHCons.constant = textHeight + 10;
    };
```

源码

点击这下载[源代码](https://github.com/iThinkerYZ/YZInputView)