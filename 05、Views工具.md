 **1、GoRoot脚本** 
GoRoot脚本包含Window的2D和3D对象和方法

```
//Canvas组件
public Canvas UICanvas { get { return; } private set { } }
//Canvas根RectTransform
public RectTransform UIRectTransform { get { return; } private set { } }
//CanvasScaler组件
public CanvasScaler UICanvasScaler { get { return; } private set { } }
//GraphicRaycaster组件
public GraphicRaycaster UIGraphicRaycaster { get { return; } private set { } }
//3D对象根对象(全局)
public Transform GlobalGoRoot{ get { return; } private set { } }
//3D对象根对象(临时)
public Transform TempGoRoot{ get { return; } private set { } }
//初始化3D UGUI
public void Init3DUIRoot(Camera camera3d = null){ ··· }
//重置3DUI位置角度
public void Reset3DUIRoot(float dis = 5f, float hight = 1f, Camera camera3d = null){ ··· }
//UGUI坐标
public Vector2 ScreenPointInRectangle(Vector2 mousePosition){ ··· }
//判断是否点中UGUI layer表示第几层UGUI
public bool CheckUIRaycastObjects(int layer = 0){ ··· }
//添加View
public void AddView<T>(ViewBase view){ ··· }
//获取View
public T GetView<T>() where T : class{ ··· }
//获取节点对象
public Transform TryGetEmptyNode(string name){ ··· }
```