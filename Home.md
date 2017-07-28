## **futils使用指南**
### **一、线程池管理**
### 1、处理文件，数据库读取，数据不多的情况下使用，还有其它耗时的任务可以参考ThreadPoolManager的使用
例子1:
ThreadPoolManager.postShortTask(new ThreadPoolTask("task name") {

    @Override
    public void doTask(Object o) {
        //task
    }
});

//2、处理与UI有交互的耗时任务。
例子2:
ThreadPoolManager.postAsyncTask(new ThreadPoolAsyncTask() {
    @Override
    protected Object doInBackground(Object[] objects) {
       //task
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
3、注意：在应用完全退出时候记得调用
ThreadPoolManager.exit();
二、广播动态注册与管理
1、注册
BroadcastManager.registerBroadcast(broadcastCallback,"com.test.test",context);
2、接收
private BroadcastCallback broadcastCallback = new BroadcastCallback("name",true) {
    @Override
    public void onReceive(Context context) {
         //task
    }
};
3、注销

BroadcastManager.unRegBroadcast(broadcastCallback,context);