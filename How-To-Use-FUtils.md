## **futils使用指南**
### **一、线程池管理**
1、处理文件，数据库读取，数据不多的情况下使用，还有其它耗时的任务可以参考ThreadPoolManager的使用

例子1:
`ThreadPoolManager.postShortTask(new ThreadPoolTask("task name") {

    @Override
    public void doTask(Object o) {
        //handle task
    }
});`

2、处理与UI有交互的耗时任务。
例子2:
ThreadPoolManager.postAsyncTask(new ThreadPoolAsyncTask() {

    @Override
    protected Object doInBackground(Object[] objects) {
       //handle task
        return null;
    }

    @Override
    protected void onProgressUpdate(Object[] values) {
        super.onProgressUpdate(values);
    }

    @Override
    protected void onPostExecute(Object o) {
        super.onPostExecute(o);
    }
});

3、处理短时间，长时间，图片任务详细见源码。

4、注意：在应用完全退出时候记得调用
ThreadPoolManager.exit();

### 二、广播动态注册与管理
1、注册
BroadcastManager.registerBroadcast(broadcastCallback,"action",context);

2、接收
private BroadcastCallback broadcastCallback = new BroadcastCallback("name",true) {

    @Override
    public void onReceive(Context context) {
         //handle task
    }

};

3、注销
BroadcastManager.unRegBroadcast(broadcastCallback,context);

### 三、SharedPreferences的封装

public class ModelShapedPreferences extends SharedPreferencesImpl {

    public static volatile Context mContext;

    private static volatile ModelShapedPreferences mInstance;

    public final static String MODEL_CONFIG_FILE = "car_model";

    public final static String KEY_MODEL = "key_car_model";

    private ModelShapedPreferences(){

    }
//需要在applicaction中先初始化

    public static void setContext(Context context){
        if(mContext==null){
            mContext = context;
            getInstance();
        }
    }

    public static ModelShapedPreferences getInstance(){
        if(mInstance==null){
            synchronized (ModelShapedPreferences.class){
                if(mInstance==null){
                    mInstance = new ModelShapedPreferences();
                }
            }
        }
        return mInstance;
    }
    @Override
    public SharedPreferences getPreferences() {
        return mContext.getSharedPreferences(MODEL_CONFIG_FILE,Context.MODE_WORLD_READABLE);
    }
    public void changeModel(String model){
        setStringConfig(KEY_MODEL,model);
    }
    public String getModel(){
        return getStringConfig(KEY_MODEL,"");
    }
}
### 四、BaseActivity,BaseFragment的使用：
主要是对fragment(add,remove)进行封装，详情可以看源码

### 五、日志输出的使用（Logger(建议),DebugUtils（废弃）,ToastUtils）：
示例：
Logger.d("liu","error");//可以自行设置全局
更多可以看源码

### 六、文件类操作，AlertDialog的使用可以直接看源码