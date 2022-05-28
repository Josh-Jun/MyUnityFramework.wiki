 **1、流程图** 

![输入图片说明](https://images.gitee.com/uploads/images/2021/1220/134914_55c17f9d_1472230.png "在这里输入图片标题")

 **2、流程脚本介绍** 

Root脚本 

```
//Loading加载场景
public static LoadingScene LoadingScene { private set; get; }
//初始化方法
public static void Init(){ ··· }
//初始化所有Root脚本
public static void InitRootScripts(Action callback = null){ ··· }
//加载场景方法（必须使用这个方法加载场景，此方法是所有Root的Begin方法执行的地方）
public static void LoadScene(string sceneName, bool isLoading = false , Action callback = null){ ··· }
//初始化Root脚本Begin方法
public static void InitRootBegin(string sceneName, Action callback = null){ ··· }
```

***Root脚本

```
//构造方法，通常在构造方法里注册消息事件
public ***Root(){ ··· }
//Begin方法，场景加载后的初始化方法
public void Begin(){ ··· }
//End方法，退出程序或者Root脚本销毁后执行，多数用来销毁其他线程
public void End(){ ··· }
```

***Window脚本

```
//窗口初始化方法
protected override void InitWindow(){ ··· }
//注册按钮等组件事件的方法
protected overridevoid RegisterEvent(){ ··· }
//窗口显示方法Active为true时执行
protected overridevoid OpenWindow(){ ··· }
//窗口隐藏方法Active为false时执行
protected overridevoid CloseWindow(){ ··· }
//设置窗口显隐,true执行OpenWindow(),false执行CloseWindow()
public void SetWindowActive(bool isActive = true){ ··· }
//获取窗口的状态
public bool GetWindowActive(){ ··· }
```
