* [Updating dependency](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#updating-android-sdk-for-stream-chat-dependency)
* [Chat initialization](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#chat-initialization)
* [Chat logger](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#chat-logger)
* [Channels list](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#channels-list)
* [Channel list](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#channel-list)
* [Attachment view holder](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#attachment-view-holder)
* [Channel controller](https://github.com/GetStream/doc-sample-android-chat-client-kotlin/wiki/Migration-Guide#channel-controller)

# Updating [Android SDK for Stream Chat](https://github.com/GetStream/stream-chat-android) dependency
Open the application _**build.gradle**_ script and update _**stream-chat-android**_ dependency to the newest available version:
```groovy
    implementation 'com.github.GetStream:stream-chat-android:4.2.11-beta7'
```
Updated dependency requires one more change - add _**META-INF/*.kotlin_module**_ exclusion to _**packagingOptions**_:
```groovy
    android {
    //...
    packagingOptions {
        exclude 'META-INF/*.kotlin_module'
    }
    //...
}
```
Make sure that the project is synced.

# Chat initialization
_**StreamChat**_ is now replaced with _**Chat**_ interface which exposes _**Builder**_ which is responsible for the initialization process:

```kotlin
   Chat.Builder(apiKey = "apiKey", context = applicationContext).build()
```
You can also configure multiple initialization parameters before building _**Chat**_ - e.g. _style_ or _notificationConfig_. _**Chat**_ instance is automatically created after calling _build()_ and you can always access it using:
```kotlin
   Chat.getInstance()
```
You can set current user by calling _setUser()_ method on _**Chat**_ instance. Moreover, _setUser()_ allows you to pass _**InitConnectionListener**_ which might be helpful for indicating if the connection is correctly established:
```kotlin
        val user = User("userID").apply {
            extraData["name"] = "Paranoid Android"
            extraData["image"] = "https://bit.ly/2TIt8NR"
        }

        Chat.getInstance().setUser(
            user = user,
            token = "token",
            callbacks = object : InitConnectionListener() {
                override fun onSuccess(data: ConnectionData) {
                }

                override fun onError(error: ChatError) {
                }
            }
        )
```
# Chat logger
_**ChatLogger**_ exposes _instance_ field which might be used to set and configure logs across SDK:
```kotlin
        ChatLogger.instance =
            ChatLogger.Builder(ChatLogger.Config(level = ChatLogLevel.ALL, handler = null)).build()
```
It's worth to notice that the second **_ChatLogger.Builder_** parameter - _**ChatLoggerHandler**_ is optional and allows you to perform some actions after reporting logs. By default, _**ChatLogger**_ is initialized with a silent logger which will skip all logs.

# Channels list
_**ChannelListView**_ is now replaced with _**ChannelsView**_:
```xml
    <com.getstream.sdk.chat.view.channels.ChannelsView
        android:id="@+id/channelsView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:streamChannelPreviewLayout="@layout/stream_item_channel"
        app:streamReadStateAvatarHeight="15dp"
        app:streamReadStateAvatarWidth="15dp"
        app:streamReadStateTextSize="9sp"
        app:streamShowReadState="true" />
```
You can now obtain channels using _**ChannelsViewModelImpl**_ class. Setting filters and sorting channels it's much simpler and can be done by passing _**FilterObject**_ and _**QuerySort**_ parameters to _ViewModel_ constructor (_**ChannelsViewModelImpl**_ comes with default ones, but you can always change them if needed). Last but not least - you can now bind _**ChannelsView**_ with _**ChannelsViewModel**_ by calling _bindView()_ extension method:
```kotlin
    private val viewModel by lazy { ChannelsViewModelImpl() }
    //...
    viewModel.bindView(channelsView, lifecycleOwner)
```
# Channel list
_**ChannelViewModel**_ was divided into three separate view models - _**MessageListViewModel, ChannelHeaderViewModel, MessageInputViewModel**_ which are responsible for interacting with the corresponding channel list components:
* _**MessageListViewModel**_ - responsible for getting and displaying messages. It also provides useful information about the current state of  messages
* _**ChannelHeaderViewModel**_ - cooperates with ChannelHeaderView to show useful information about the channel
* _**MessageInputViewModel**_ - responsible for sending new messages
Just like in case of _**ChannelsViewMode**_ - you need to bind view models with corresponding views and then implement logic responsible for passing messages and entering/exiting from a thread from _**MessageInputViewModel**_ to _**MessageListViewModel**:
```kotlin
        val messagesViewModel = MessageListViewModel(cid)
            .apply {
                bindView(messageListView, this@ChannelActivity)
                state.observe(
                    this@ChannelActivity,
                    {
                        when (it) {
                            is MessageListViewModel.State.Loading -> progressBar.visible(true)
                            is MessageListViewModel.State.Result -> progressBar.visible(false)
                            is MessageListViewModel.State.NavigateUp -> finish()
                        }
                    }
                )
            }

        ChannelHeaderViewModel(cid).bindView(channelHeaderView, this)

        MessageInputViewModel(cid).apply {
            bindView(messageInputView, this@ChannelActivity)
            messagesViewModel.mode.observe(
                this@ChannelActivity,
                {
                    when (it) {
                        is MessageListViewModel.Mode.Thread -> setActiveThread(it.parentMessage)
                        is MessageListViewModel.Mode.Normal -> resetThread()
                    }
                }
            )
            messageListView.setOnMessageEditHandler {
                editMessage.postValue(it)
            }
        }
```
If you want to handle back button press properly - pass _**MessageListViewModel.Event.BackButtonPressed**_ to _**MessageListViewModel**_ in proper method:
```kotlin
        val backButtonHandler = {
            messagesViewModel.onEvent(MessageListViewModel.Event.BackButtonPressed)
        }
        onBackPressedDispatcher.addCallback(
            this,
            object : OnBackPressedCallback(true) {
                override fun handleOnBackPressed() {
                    backButtonHandler()
                }
            }
        )
```
Last but not least - you don't have to be worried about requesting Camera/Storage permissions. They are now automatically handled by _**MessageInputView**_ 🎉 

# Attachment view holder
There is a slight difference when extending from _**BaseAttachmentViewHolder**_ in the current version. Second parameter type - _MessageListItem_ is now replaced with _MessageListItem.MessageItem_: 
```kotlin
    public abstract void bind(@NonNull Context context,
                              @NonNull MessageListItem.MessageItem messageListItem,
                              @NonNull Message message,
                              @NonNull Attachment attachment,
                              @NonNull MessageListViewStyle style,
                              @NonNull MessageListView.BubbleHelper bubbleHelper,
                              @Nullable MessageListView.AttachmentClickListener clickListener,
                              @Nullable MessageListView.MessageLongClickListener longClickListener);
```

# Channel controller
The low-level client enables you to talk directly to Stream's API. This gives you the flexibility to implement any messaging/chat UI that you want. If you want to listen for events that comes in the particular channel - use _**ChannelController**_ which can be obtained from _**ChatClient**_ instance:
```kotlin
val channelController = ChatClient.instance().channel(cid)
channelController.events().subscribe {
}
```
