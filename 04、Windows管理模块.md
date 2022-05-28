 **1、UIRoot脚本** 
UIRoot脚本包含UGUI的2D和3D界面和方法

```
//Canvas组件
public Canvas UICanvas { get { return canvasObject.GetComponent<Canvas>(); } private set { } }
//Canvas根RectTransform
public RectTransform UIRectTransform { get { return canvasObject.GetComponent<RectTransform>(); } private set { } }
//CanvasScaler组件
public CanvasScaler UICanvasScaler { get { return canvasObject.GetComponent<CanvasScaler>(); } private set { } }
//GraphicRaycaster组件
public GraphicRaycaster UIGraphicRaycaster { get { return canvasObject.GetComponent<GraphicRaycaster>(); } private set { } }
//初始化3D UGUI
public void Init3DUIRoot(Camera camera3d = null){ ··· }
//重置3DUI位置角度
public void Reset3DUIRoot(float dis, Camera camera3d = null){ ··· }
//UGUI坐标
public Vector2 ScreenPointInRectangle(Vector2 mousePosition){ ··· }
//判断是否点中UGUI layer表示第几层UGUI
public bool CheckUIRaycastObjects(int layer = 0){ ··· }
//添加空的UI子物体(Image,RawImage,Text)
public T AddChild<T>(GameObject parent = null) where T : Component{ ··· }
//添加空的UI子物体(Image,RawImage,Text) 返回GameObject
public GameObject AddChild(GameObject prefab, GameObject parent = null){ ··· }
//添加空的UI子物体(Image,RawImage,Text) 返回GameObject
public GameObject AddChild(GameObject prefab, RectTransform parent = null){ ··· }
```

 **2、GoRoot脚本** 
GoRoot脚本3D对象Root脚本

```
//3D对象根对象
public Transform GoTransform { get { return transform; } private set { } }
//添加3D对象预制体，返回GameObject
public GameObject AddChild(GameObject prefab, Transform parent = null){ ··· }
//获取节点对象
public Transform TryGetEmptyNode(string name){ ··· }
```