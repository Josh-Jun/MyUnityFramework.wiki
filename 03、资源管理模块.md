 **1、资源管理类(AssetsManager)** 

```
//移动游戏对象到某个场景
public void MoveGameObjectToScene(GameObject go, string sceneName){ ··· }
//加载场景
public void LoadSceneAsync(string sceneName, Action cb = null, LoadSceneMode mode = LoadSceneMode.Single){ ··· }
//加载场景(带进度)
public void LoadingSceneAsync(string sceneName, Action<float> cb = null, LoadSceneMode mode = LoadSceneMode.Single){ ··· }
//卸载场景
public void UnLoadSceneAsync(string sceneName, Action<float> cb = null){ ··· }
//加载ab包内ui窗口
public T LoadUIWindow<T>(string path, bool state = false) where T : Component{ ··· }
//添加空的UI子物体
public T AddChild<T>(GameObject parent) where T : Component{ ··· }
//添加预制体，返回GameObject
public GameObject AddChild(string path, GameObject parent = null){ ··· }
//添加预制体，返回GameObject
public GameObject AddChild(string path, Transform parent = null){ ··· }
//加载ab包内Go窗口
public T LoadGoWindow<T>(string path, bool isTemp, bool state = false) where T : Component{ ··· }
//加载ab包或Resources中的资源，返回T
public T LoadAsset<T>(string path) where T : UnityEngine.Object{ ··· }
```

 **2、音频管理类(AudioManager)** 

```
//播放背景音乐
public void PlayBackgroundAudio(AudioClip clip, UnityAction cb = null){ ··· }
//播放特效音乐
public void PlayEffectAudio(AudioClip clip, UnityAction cb = null, bool overlap = false){ ··· }
//停止播放背景音乐
public void StopBackgroundMusic(){ ··· }
```

 **3、视频管理类(VideoManager)** 

```
//在RawImage上播放视频，URL
public void PlayVideo(RawImage rawImage, string url, Action cb = null, int width = 0, int height = 0){ ··· }
//在RawImage上播放视频，VideoClip 
public void PlayVideo(RawImage rawImage, VideoClip clip, Action cb = null, int width = 0, int height = 0){ ··· }
//获取视频某帧图片
public void GetVideoFrameTexture(VideoClip clip, long frameId, Action<Texture2D> action){ ··· }
```

 **4、AVPro视频管理类(AVProManager)** 

```
//媒体播放器
public MediaPlayer MediaPlayer { get; private set { } }
//是否播放
public bool IsPlaying;
//是否播放完
public bool IsFinished;
//是否可请求
public bool IsSeeking;
//是否可播放
public bool CanPlay
//打开媒体
public bool OpenMedia(MediaPath path, bool autoPlay = true){ ··· }
public bool OpenMedia(MediaPathType pathType, string path, bool autoPlay = true){ ··· }
public bool OpenMedia(MediaReference mediaReference, bool autoPlay = true){ ··· }
public bool OpenMedia(bool autoPlay = true){ ··· }
//视频播放事件，开始，结束
public void AddMediaPlayerEvent(MediaPlayerEvent.EventType eventID, UnityAction trackedEvent){ ··· }
//播放
public void Play(){ ··· }
//暂停
public void Pause(){ ··· }
//设置进度
public void SeekRelative(float deltaTime){ ··· }
//设置静音
public void MuteAudio(bool mute){ ··· }
//设置音量
public void ChangeAudioVolume(float _audioVolume){ ··· }
//设置循环
public void SetLooping(bool islooping){ ··· }
```

 **5、配置表管理类(TableManager)** 

```
//获取配置表数据，返回泛型对象
public T GetTable<T>(string tableName) where T : class{ ··· }
```

 **6、AB包管理类(AssetBundleManager)** 

```
//设置键值对，用来获取包名
public void SetAbScenePairs(string sceneNane, Dictionary<string, string> folderPairs){ ··· }
//加载AB包到缓存
public void LoadAllAssetBundle(Action<string, float> loadProgress = null){ ··· }
//加载单个ab包
public AssetBundle LoadAssetBundle(string bundleName){ ··· }
//加载ab包资源
public T LoadAsset<T>(string sceneName, string folderName, string assetsName) where T : UnityEngine.Object{ ··· }
public UnityEngine.Object LoadAsset(string sceneName, string folderName, string assetName){ ··· }
public UnityEngine.Object LoadAsset(string sceneName, string folderName, string assetName,System.Type type){ ··· }
//卸载缓存AB包
public void UnloadCacheAssetBundles(){ ··· }
```

 **7、Xlua热更新** 

[https://github.com/Tencent/xLua](https://github.com/Tencent/xLua)

 **8、平台管理类(PlatformManager)** 

Android
iOS
Windows
Editor

平台管理类是通过抽象类继承得方式实现的，平台管理类只有抽象方法，不做任何方法实现，具体实现方法写在对应的子类内。子类必须继承父类方法。

```
//是否是编辑器模式
public abstract bool IsEditor{ get; }
//名称
public abstract string Name{ get; }
//平台名称
public abstract string PlatformName { get; }
//PersistentDataPath路径
public abstract string GetDataPath(string folder){ ··· }
//StreamingAssets路径
public abstract string GetAssetsPath(string folder){ ··· }
//安装App
public abstract void InstallApp(string appPath){ ··· }
//保存照片
public abstract void SavePhoto(string imagePath){ ··· }
//获取原生App传递数据
public abstract string GetAppData(string key){ ··· }
//退出Unity
public abstract void QuitUnityPlayer(bool isStay = false){ ··· }
```

**9、网络管理类(NetcomManager)** 

NetcomManager类是通过Partial关键字定义的，也就意味着这个类可以通过多个文件编写，解决了协同开发避免冲突的问题，下面的Socket通信就是其中一个文件，下面单独做了详细介绍。

```
//HttpAppID
public const string HttpAppID;
//HttpAppSecret
public const string HttpAppSecret;
//Token验证
public static string Token;
//HTTP服务器地址
public static string HttpAddress;
//Socket服务器地址
public static string SocketAddress;
//Socket服务器端口
public static int SocketPort;
//AB包地址
public static string AbUrl;
//App包地址
public static string AppUrl;
//UnityWebRequester对象，提前new出来以节省性能(用完之后自动new)
public UnityWebRequester Uwr;
```


**10、Socket通信(TCP\UDP)** 

具体功能怎么实现就不详细介绍了，网上一堆介绍。接收消息后用消息分发系统注册消息后接收消息

TCP Lan(局域网)
```
//Server
//开启Tcp服务端 
public void StartLanTcpServer(string ip, Action<bool> cb = null){ ··· }
//给所有客户端发送消息
public void ServerSendToClientMsg_All(string eventName, params object[] objs){ ··· }
//给列表内客户端发送消息
public void ServerSendToClientMsg_List(string eventName, List<string> list, params object[] objs){ ··· }
//给单个客户端发送消息
public void ServerSendToClientMsg_One(string eventName, SessionTcp session, params object[] objs){ ··· }
//给单个客户端发送消息
public void ServerSendToClientMsg_One(string eventName, string deviceId, params object[] objs){ ··· }
//给客户端发送消息(移除自己)
public void ServerSendToClientMsg_Unself(string eventName, string deviceId, params object[] objs){ ··· }
//给客户端发送消息(移除自己)
public void ServerSendToClientMsg_Unself(string eventName, SessionTcp session, params object[] objs){ ··· }

//Client
//开启Tcp客户端
public void StartLanTcpClient(string ip, Action<bool> cb = null){ ··· }
//给服务端发送消息
public void ClientSendToServerMsg(string eventName, params object[] objs){ ··· }
//给客户端发送消息(包含自己)
public void ClientSendToClientMsg_All(string eventName, params object[] objs){ ··· }
//给客户端发送消息(客户端列表)
public void ClientSendToClientMsg_List(string eventName, List<string> list, params object[] objs){ ··· }
//给客户端发送消息(一个客户端)
public void ClientSendToClientMsg_One(string eventName, string deviceId, params object[] objs){ ··· }
//给客户端发送消息(移除自己)
public void ClientSendToClientMsg_UnSelf(string eventName, params object[] objs){ ··· }
```

TCP Wan(广域网)
```
//开启Tcp客户端
public void StartWanTcpClient(string ip, Action<byte[]> cb){ ··· }
//给服务端发送消息
public void SendWanTcpMsg(byte[] bytes){ ··· }
//断开Tcp连接
public void WanTcpQuit(){ ··· }
```

UDP
```
//开启Udp服务端
public void StartLanUdpServer(Action<bool> cb = null){ ··· }
//开启Udp客户端
public void StartLanUdpClient(Action<bool> cb = null){ ··· }
//发送消息
public void SendMsg(string msg){ ··· }
//接收UDP消息回调，注册后对消息进性处理
public event StringValueDelegate ReceiveUdpMsg;
```

 **11、网络请求类(UnityWebRequester)** 

```
//构造方法，参数是Unity的MonoBehaviour类，用来开启协程访问接口
public UnityWebRequester(MonoBehaviour mono){ ··· }
//是否完成下载
public bool IsDown;
//当前已经下载大小(KB)
public float DownloadedLength;
//当前下载进度
public float DownloadedProgress;
//添加头文件信息
public void AddHeader(string key, string value)
//销毁当前网络请求类对象
public void Destory(){ ··· }
//文件下载，断点续传
public void DownloadFile(string url, string filePath, Action<float> callBack){ ··· }
public IEnumerator IE_DownloadFile(string url, string filePath, Action<float> callBack){ ··· }
//GET请求，返回UnityWebRequest对象
public void Get(string url, Action<UnityWebRequest> actionResult){ ··· }
public IEnumerator IE_Get(string url, Action<UnityWebRequest> actionResult){ ··· }
//请求byte数据
public void GetBytes(string url, Action<byte[]> actionResult){ ··· }
public IEnumerator IE_GetBytes(string url, Action<byte[]> actionResult){ ··· }
//请求图片Texture2D
public void GetTexture(string url, Action<Texture2D> actionResult){ ··· }
public IEnumerator IE_GetTexture(string url, Action<Texture2D> actionResult){ ··· }
//请求AssetBundle包
public void GetAssetBundle(string url, Action<AssetBundle> actionResult){ ··· }
public IEnumerator IE_GetAssetBundle(string url, Action<AssetBundle> actionResult){ ··· }
//请求AudioClip音频
public void GetAudioClip(string url, Action<AudioClip> actionResult, AudioType audioType = AudioType.WAV){ ··· }
public IEnumerator IE_GetAudioClip(string url, Action<AudioClip> actionResult, AudioType audioType = AudioType.WAV)
//向服务器提交post请求，form表单参数为IMultipartFormSection
public void Post(string url, List<IMultipartFormSection> lstformData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
public IEnumerator IE_Post(string url, List<IMultipartFormSection> lstformData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
//向服务器提交post请求，form表单参数为WWWForm
public void Post(string url, WWWForm formData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
public IEnumerator IE_Post(string url, WWWForm formData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
//向服务器提交post请求，form表单参数为Dictionary字典
public void Post(string url, Dictionary<string, string> formFields, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
public IEnumerator IE_Post(string url, Dictionary<string, string> formFields, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
//向服务器提交post请求，form表单参数为json字符串
public void Post(string url, string postData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
public IEnumerator IE_Post(string url, string postData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
//向服务器提交post请求，form表单参数为字节流
public void Post(string url, byte[] postData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
public IEnumerator IE_Post(string url, byte[] postData, Action<UnityWebRequest> actionResult, string contentType = "application/json"){ ··· }
//通过PUT方式将字节流传到服务器
public void Put(string url, byte[] contentBytes, Action<UnityWebRequest> actionResult){ ··· }
public IEnumerator IE_Put(string url, byte[] contentBytes, Action<UnityWebRequest> actionResult){ ··· }
//通过PUT方式将字符串传到服务器
public void Put(string url, string content, Action<UnityWebRequest> actionResult){ ··· }
public IEnumerator IE_Put(string url, string content, Action<UnityWebRequest> actionResult){ ··· }
```

