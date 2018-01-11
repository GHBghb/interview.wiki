# EventBus
   EventBus是一款针对Android优化的发布/订阅事件总线。主要功能是替代Intent,Handler,BroadCast在Fragment，Activity，Service，线程之间传递消息.优点是开销小，代码更优雅。以及将发送者和接收者解耦。
EventBus3.0简单实用分为简单的五个步骤。

1、选择EventBus的版本并进行相关配置。

2、创建Event的POJO实体类。

3、在Activity或者Fragment中启动时注册EventBus,停止时取消EventBus。

4、在Activity或者Fragment准备消费2中定义的Event实体类的方法。

5、发送Event.

**选择EventBus的版本并进行相关配置**
`compile 'org.greenrobot:eventbus:3.0.0'`

**创建Event的POJO实体类**

`
public class MainMessage {

    private String msg;  

    public MainMessage(String msg) {  

        this.msg = msg;  

    }    
    public String getMsg() { 
 
        return msg;  

    }  

}
`

**在Activity或者Fragment中启动时注册EventBus,停止时取消EventBus。**

`EventBus.getDefault().register(this);

EventBus.getDefault().unregister(this);`

在Activity或者Fragment准备消费2中定义的Event实体类的方法。

`//主线程中执行

@Subscribe(threadMode = ThreadMode.MAIN)

public void onMainEventBus(MainMessage msg) {

    textView.setText(msg.getMsg());

    Log.i(TAG, "---onEventBus() returned: " + Thread.currentThread());

}

//后台线程

@Subscribe(threadMode = ThreadMode.BACKGROUND)

public void onBackgroundEventBus(BackGroundMessage msg) {

    Log.i(TAG, "---onEventBusBackground() returned: " + Thread.currentThread());

}

//强制后台执行

@Subscribe(threadMode = ThreadMode.ASYNC)

public void onAsyncEventBus(AsyMessage msg) {

    Log.i(TAG, "---onEventBusAsync() returned: " + Thread.currentThread());

}

//默认情况，和发送事件在同一个线程

@Subscribe(threadMode = ThreadMode.POSTING)

public void onPostEventBus(PostMessage msg) {

    Log.i(TAG, "---onEventBusPost() returned: " + Thread.currentThread());

}
`
**发送Event.**
`
case R.id.mainMessage_btn:

    EventBus.getDefault().post(new MainMessage("hello MainMessage"));

    break;

case R.id.backGround_btn:

    EventBus.getDefault().post(new BackGroundMessage("hello BackGroundMessage"));

    break;

case R.id.AsyMessage_btn:

    EventBus.getDefault().post(new AsyMessage("hello AsyMessage_btn"));

    break;

case R.id.postMessage_btn:

    EventBus.getDefault().post(new PostMessage("hello postMessage_btn"));

    break;

`

**黏性事件**


除了上面讲的普通事件外，EventBus还支持发送黏性事件。何为黏性事件呢？简单讲，就是在发送事件之后再订阅该事件也能收到该事件，跟黏性广播类似。具体用法如下：

订阅黏性事件：

EventBus.getDefault().register(StickyModeActivity.this);

**黏性事件处理函数：**
`
@Subscribe(threadMode = ThreadMode.PostThread, sticky = true)

public void onMessageEventPostThread(MessageEvent messageEvent) {

    Log.i("PostThread","---"+ messageEvent.getMessage());

}

//发送黏性事件：

EventBus.getDefault().postSticky(new MessageEvent("test" + index++));

`

**粘性事件，能够收到订阅之前发送的消息。但是它只能收到最新的一次消息，比如说在未订阅之前已经发送了多条黏性消息了，然后再订阅只能收到最近的一条消息。**