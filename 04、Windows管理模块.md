 **1、GoRoot脚本** 
GoRoot脚本包含Window的2D和3D对象和方法

```
//Canvas组件
public Canvas UICanvas { get { return canvasObject.GetComponent<Canvas>(); } private set { } }
//Canvas根RectTransform
public RectTransform UIRectTransform { get { return canvasObject.GetComponent<RectTransform>(); } private set { } }
//CanvasScaler组件
public CanvasScaler UICanvasScaler { get { return canvasObject.GetComponent<CanvasScaler>(); } private set { } }
//GraphicRaycaster组件
public GraphicRaycaster UIGraphicRaycaster { get { return canvasObject.GetComponent<GraphicRaycaster>(); } private set { } }
//3D对象根对象
public Transform GoTransform { get { return transform; } private set { } }
//初始化3D UGUI
public void Init3DUIRoot(Camera camera3d = null){ ··· }
//重置3DUI位置角度
public void Reset3DUIRoot(float dis, Camera camera3d = null){ ··· }
//UGUI坐标
public Vector2 ScreenPointInRectangle(Vector2 mousePosition){ ··· }
//判断是否点中UGUI layer表示第几层UGUI
public bool CheckUIRaycastObjects(int layer = 0){ ··· }
//添加空的UI子物体(Image,RawImage,Text)
public T AddChild<T>(GameObject parent) where T : Component{ ··· }
//添加空的UI子物体(Image,RawImage,Text) 返回GameObject
public GameObject AddChild(GameObject prefab, GameObject parent){ ··· }
//添加空的UI子物体(Image,RawImage,Text) 返回GameObject
public GameObject AddChild(GameObject prefab, RectTransform parent){ ··· }
//获取节点对象
public Transform TryGetEmptyNode(string name){ ··· }
```