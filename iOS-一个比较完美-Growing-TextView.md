1. 文章缘由

现在都 2019 年了，App 中使用自动增高的输入框已经很常见了，即时通讯的 Chat 界面、社交类 App 的评论功能都可以看到自增高输入框。但写出一个自增高输入框容易，写好难。现在市面上一些主流 App 的输入框依然会有一些瑕疵，例如：文字挡住一部分、粘贴大量文字时出现偏移，具体问题下面详细分析。

现在 iOS 开发已经过了搭建 UI 和普通业务功能的初级阶段，App 要想赢得用户的青睐，除了 App 的功能、UI 设计，交互体验的细节处理至关重要。一般用户只要使用输入框能正常输入即可，90% 的用户不会察觉输入框的一些细节，但作为开发人员应该知道这些细节(bug)并做出处理。

2. 主流 App 的输入框之痛

* 粘贴文本出现文字偏移

* 挡住部分文字

一个输入框要么显示 N 行文字、要么显示 N + 1行，如果显示 N + 0.5 行就有点不可思议了。这个问题对 App 功能没有任何影响，但这么多 App 竟然都有这个问题而且非常普遍，是我始料未及的。测试了多个 App 后，只有QQ的输入框做的最好，粘贴、遮挡文字等问题根本不存在。

3. 比较完美的输入框

写出一个自增高的输入框还是比较容易的，大致过程就是给 textView 添加左、右、下/上、高度四个约束，然后监听文字变化的通知，进而修改输入框的高度。如果想写好，就要花时间打磨了。我接下来主要说一下大家可能遇到的一些细节问题。

1.1 粘贴文本，文字偏移

我的做法是继承 `UITextView` 重写 `setBounds` 方法，重新调整`contentOffset`

```
- (void)setBounds:(CGRect)bounds
{
    [super setBounds:bounds];
    //    NSLog(@"bounds:%@", NSStringFromCGRect(bounds));
    if (self.contentSize.height  self.contentSize.height - bounds.size.height) {
            offset.y = self.contentSize.height - bounds.size.height;
            if (!self.decelerating && !self.tracking && !self.dragging) {
                self.contentOffset = offset;
            }
            // Fix wrong contentOfset when paster huge text
        }
    }
}
```

1.2 文字离输入框顶部间隙时大时小

正常情况下滚动输入框的文字，文字可以滚动到控件顶部。而 QQ 的输入框，不管怎么滑动文字，文字和输入框顶部都有一段固定间隔。

先了解输入框的一个属性`textContainerInset`，这个值默认是 (8, 0, 8, 0)，就是说默认情况下文字和输入框顶部有 8pt 的偏移，所以当文字输入较多的时候文字向上滚动，那么文字和控件顶部间隙会减小到 0。

实现QQ输入框的效果，我能想到的方案是把`textContainerInset`全设置为 0（或者top/bottom为0），这样文字就紧挨着输入框，文字和输入框顶部的固定间距就是 0 了。接着要给`UITextView`添加一个 `containerView` ，`containerView` 竖向比 `UITextView` 高出一部分，从而实现 顶部/底部 的固定间距。

1.3 挡住部分文字

这个问题是因为 `单行文字高度 * 最大行数  != 输入框的最大高度`，输入框的最大高度可不是随便设置的，先确定输入框的`font`和最大行数，`font.lineHeight * 行数`就是输入框的最大高度。这样就不会出现文字挡住一部分的问题了

1.4 GrowTextView

[GrowTextView](https://github.com/jalyResource/GrowTextView)

