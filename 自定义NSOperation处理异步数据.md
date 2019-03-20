
**关于NSOperation，异步的技巧**

当你写一个operation继承NSOperation的时候，我们要实现以下方法来进行我们的多线程操作：
```
- (void)start;
- (void)main;
```
然而默认的是main执行完了，就自动视为operation结束，这样就导致一些异步的操作，或者回调的处理出现问题，所以我们可以重写下面的状态:
```
@property (readonly, getter=isExecuting) BOOL executing;
@property (readonly, getter=isFinished) BOOL finished;
```
要点是截取系统的KVO，不让系统的逻辑控制finish的flag，具体如下:
```
- (void)main {
    
    @synchronized (self) {
        if (self.isCancelled) {
            self.finished = YES;
            [self done];
            return;
        }
    }
    
   //do something
}

- (void)done{
    self.executing = NO;
    self.finished = YES;
}

- (void)setFinished:(BOOL)finished {
    [self willChangeValueForKey:@"isFinished"];
    _finished = finished;
    [self didChangeValueForKey:@"isFinished"];
}

- (void)setExecuting:(BOOL)executing {
    [self willChangeValueForKey:@"isExecuting"];
    _executing = executing;
    [self didChangeValueForKey:@"isExecuting"];
}
```


