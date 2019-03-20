### **1.简介**
* 1.在以前的iOS代码中是如何设置布局UI界面的？
* 经常编写大量的坐标计算代码，为了保证在3.5 inch和4.0 inch屏幕上都能有完美的UI界面效果，有时还需要分别为2种屏幕编写不同的坐标计算代码（即传说中的“屏幕适配”）。
* 2.什么是AutoLayout？
* AutoLayout是一种自动布局技术，专门用来布局UI界面。AutoLayout自iOS6开始引入，由于xcode4的不给力，当时并没有得到很大的推广。自iOS7开始，AutoLayout的开发效率得到很大的提升，苹果官方也推荐开发者尽量使用AutoLayout来进行UI布局。AutoLayout能够很轻松的解决屏幕适配的问题。
* 3.Autoresizing
* 在AutoLayout之前，有Autoresizing可以做屏幕适配，但是它局限性较大，很多工作无法完成，相比之下，AutoLayout的功能比Autoresizing强大得多。

### 2.代码实现AutoLayout
