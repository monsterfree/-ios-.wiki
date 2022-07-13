一，	按顺序打印出 App、ViewController 生命周期的各个事件
a)	App的生命周期
i.	进程启动但还没有进入保存状态：applicationwillFinishLaunchingWithOptions
ii.	启动基本完成，程序准备开始运行：applicationdidFinishLaunchingWithOptions
iii.	程序将要进入非活动状态，在此期间，应用程序不接收事件：applicationWillResignActive
iv.	应用程序进入活动状态：applicationDidBecomeActive
v.	程序被推送到后台，在后台继续运行：applicationDidEnterBackground
vi.	程序从后台重新调回前台：applicationWillEnterForeground
vii.	程序将要退出，需要保存一些数据并且做一些清理工作：applicationWillTerminate
viii.	程序载入后：applicationDidFinishLaunching
b)	ViewController的生命周期
i.	首先判断是否由xib或者storyboard创建
ii.	如果是的话，调用awakeFromNib函数，此方法是当xib或者storyboard加载完之后调用，此时nib文件中已经连线好的对象已经完成初始化，frame位置已固定。之后再去调用loadView函数。
iii.	如果不是的话，直接调用loadView函数，这是用于创建Controller的，每次访问controller的view且view为nil，loadView方法就会被调用。（loadView在ViewController的生命周期中一般情况只会被调用一次。）
iv.	在视图控制器将视图层次结构加载到内存之后调用viewDidLoad，无论视图层次结构是从nib文件中加载还是从loadView方法里用代码实现都会执行此方法。如果是在代码中创建的视图加载器，该函数将会在loadView方法后被调用；如果是从nib视图页面输出，他将会在视图设置好后后被调用。
v.	之后调用viewWillAppear，通知视图控制器其视图即将添加到视图层次结构中。
vi.	调用viewWillLayoutSubViews，通知视图控制器其视图将要布局它的子视图。
vii.	调用viewDidLayoutSubViews，通知视图控制器其视图已将其子视图布局好。
viii.	调用viewDidApper，通知视图控制器其视图已经添加到视图层次结构中。
ix.	调用viewWillDisappear，通知视图控制器其视图将要从视图层次结构中删除。
x.	调用viewDidDisappear，通知视图控制器其视图已经从视图层次结构中删除。
xi.	当应用收到内存警告时，调用didReceiveMemoryWarning
二，	五种常用的UI控件
a)	UISlider: 滑块控件，可以让用户在一定范围内选择值的大小
b)	UIPageControl:提供了一系列小圆点，它们展示单个页面并让用户导航到后面或者前面的页面。
c)	UISegmentedControl：提供了一行大小相等的按钮。
d)	UIButton：该实例提供了屏幕按钮
e)	UITextField：输入文字的控件。
三，	三个 UITableViewDelegate 声明的方法
a)	 
作用：设置UITableView每个分组的Header的Title
b)	 
设置UITableView分组Header的高
c)	 
设置UITableView每个分组的Footer的Title
