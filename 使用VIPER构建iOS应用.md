[VIPER架构浅析](https://www.jianshu.com/p/524c1ce1be09)  
[iOS架构模式-VIPER](https://www.jianshu.com/p/340b39c6d256)  
[iOS VIPER架构实践(一)：从MVC到MVVM到VIPER](https://www.jianshu.com/p/8418fba98e1a)  
[iOS VIPER架构实践(二)：VIPER详解与实现](https://www.jianshu.com/p/de96a056b66a)  
[使用VIPER构建iOS应用](http://www.cocoachina.com/ios/20140703/9016.html) https://github.com/objcio/issue-13-viper

### 什么是 VIPER？

VIPER 是一个创建 iOS 应用简明构架的程序。VIPER 可以是视图 (View)，交互器 (Interactor)，展示器 (Presenter)，实体 (Entity) 以及路由 (Routing) 的首字母缩写。简明架构将一个应用程序的逻辑结构划分为不同的责任层。这使得它更容易隔离依赖项 (如数据库)，也更容易测试各层间的边界处的交互：

![](http://cdn.cocimg.com/cms/uploads/allimg/140703/8370_140703100012_1.jpg)

大部分 iOS 应用利用 MVC 构建，使用 MVC 应用程序架构可以引导你将每一个类看做模型，视图或控制器中的一个。但由于大部分应用程序的逻辑不会存在于模型或视图中，所以通常最终总是在控制器里实现。这就导致一个称为重量级视图控制器的问题，在这里，视图控制器做了太多工作。为这些重量级视图控制器瘦身并不是 iOS 开发者寻求提高代码的质量所要面临的唯一挑战，但至少这是一个很好的开端。

VIPER 的不同层提供了明确的程序逻辑以及导航控制代码来应对这个挑战，利用 VIPER ，你会注意到在我们的待办事项示例清单中的视图控制器可以简洁高效，意义明确地控制视图。你也会发现视图控制器中代码和所有的其他类很容易理解，容易测试，理所当然也更易维护。

### 基于用例的应用设计

应用通常是一些用户用例的集合。用例也被称为验收标准，或行为集，它们用来描述应用的用途。清单可以根据时间，类型以及名字排序，这就是一个用例。用例是应用程序中用来负责业务逻辑的一层，应独立于用户界面的实现，同时要足够小，并且有良好的定义。决定如何将一个复杂的应用分解成较小的用例非常具有挑战性，并且需要长期实践，但这对于缩小你解决的问题时所要面临的范围及完成的每个类的所要涉及的内容来说，是很有帮助的。

利用 VIPER 建立一个应用需要实施一组套件来满足所有的用例，应用逻辑是实现用例的主要组成部分，但却不是唯一。用例也会影响用户界面。另一个重要的方面，是要考虑用例如何与其他应用程序的核心组件相互配合，例如网络和数据持久化。组件就好比用例的插件，VIPER 则用来描述这些组件的作用是什么，如何进行交互。

我们其中一个用例，或者说待办事项清单中其中的一个需求是可以基于用户的选择来将待办事项分组。通过分离的逻辑将数据组织成一个用例，我们能够在测试时使用户界面代码保持干净，用例更易组装，从而确保它如我们预期的方式工作。

### VIPER 的主要部分

* 视图：根据展示器的要求显示界面，并将用户输入反馈给展示器。
* 交互器：包含由用例指定的业务逻辑。
* 展示器：包含为显示（从交互器接受的内容）做的准备工作的相关视图逻辑，并对用户输入进行反馈（从交互器获取新数据）。
* 实体：包含交互器要使用的基本模型对象。
* 路由：包含用来描述屏幕显示和显示顺序的导航逻辑。

这种分隔形式同样遵循单一责任原则。交互器负责业务分析的部分，展示器代表交互设计师，而视图相当于视觉设计师。

以下则是不同组件的相关图解，并展示了他们之间是如何关联的：

![](http://cdn.cocimg.com/cms/uploads/allimg/140703/8370_140703100110_1.png)

虽然在应用中 VIPER 的组件可以以任意顺序实现，我们在这里选择按照我们推荐的顺序来进行介绍。你会注意到这个顺序与构建整个应用的进程大致符合 -- 首先要讨论的是产品需要做什么，以及用户会如何与之交互。

**交互器**

交互器在应用中代表着一个独立的用例。它具有业务逻辑以操纵模型对象（实体）执行特定的任务。交互器中的工作应当独立与任何用户界面，同样的交互器可以同时运用于 iOS 应用或者 OS X 应用中。

由于交互器是一个 PONSO (Plain Old NSObject，普通的 NSObject)，它主要包含了逻辑，因此很容易使用 TDD 进行开发。
 
示例应用的主要用例是向用户展示所有的待办事项（比如任何截止于下周末的任务）。此类用例的业务逻辑主要是找出今天至下周末之间将要到期的待办事项，然后为它们分配一个相对的截止日期，比如今天，明天，本周以内，或者下周。

以下是来自 VTDListInteractor 的对应方法：

```
- (void)findUpcomingItems 
{ 
    __weak typeof(self) welf = self; 
    NSDate* today = [self.clock today]; 
    NSDate* endOfNextWeek = [[NSCalendar currentCalendar] dateForEndOfFollowingWeekWithDate:today]; 
    [self.dataManager todoItemsBetweenStartDate:today endDate:endOfNextWeek completionBlock:^(NSArray* todoItems) { 
        [welf.output foundUpcomingItems:[welf upcomingItemsFromToDoItems:todoItems]]; 
    }]; 
} 
```

**实体**
实体是被交互器操作的模型对象，并且它们只被交互器所操作。交互器永远不会传输实体至表现层 (比如说展示器)。

实体也应该是 PONSOs。如果你使用 Core Data，最好是将托管对象保持在你的数据层之后，交互器不应与 NSManageObjects 协同工作。

这里是我们的待办事项服务的实体：

```
@interface VTDTodoItem : NSObject 
 
@property (nonatomic, strong)   NSDate*     dueDate; 
@property (nonatomic, copy)     NSString*   name; 
 
+ (instancetype)todoItemWithDueDate:(NSDate*)dueDate name:(NSString*)name; 
 
@end 
```

不要诧异于你的实体仅仅是数据结构，任何依赖于应用的逻辑都应该放到交互器中。

**展示器**
展示器是一个主要包含了驱动用户界面的逻辑的 PONSO，它总是知道何时呈现用户界面。基于其收集来自用户交互的输入功能，它可以在合适的时候更新用户界面并向交互器发送请求。

当用户点击 “+” 键新建待办事项时，addNewEntry 被调用。对于此项操作，展示器会要求 wireframe 显示用户界面以增加新项目：

```
- (void)addNewEntry 
{ 
    [self.listWireframe presentAddInterface]; 
} 
```

展示器还会从交互器接收结果并将结果转换成能够在视图中有效显示的形式。
