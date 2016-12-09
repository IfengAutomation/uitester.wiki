
>1. 关键字应该是描述一个业务或者业务的一个步骤的函数
>2. 统一断言关键字
>   > < = != false true
>3. 关键字命名
>4. 关键字列表

>     1) 基础操作

>      click id/text/view

>     2) 断言

>      check >/>=/</<=/==/!=/false/true/none/not none

>     3) 视频业务

-----

## 1.基础操作关键字

#### click_id

  点击指定id的view

    click_id "some_view_id" “index”或click_id "some_view_id"
    注：“index”   不写默认为“0”   
#### click_text

  点击指定文本

    click_text "some_text"

#### click_view

  点击指定view

    click_view $some_view
#### get_view

  根据Id获取指定view

    get_view  "some_view_id" as $some_view
#### get_view_text

  根据Id获取text

    get_view_text "some_view_id" as $some_view_text
##### get_text_view_line_count
检查textview 行数

		get_text_view_line_count "some_view_id" as  line_count

#### sleep

  等待一段时间，时间单位毫秒

    sleep  "milliseconds"

#### get_list_view
根据id获取ListView

    get_list_view "view_id"
    注: version 1

#### get_list_item
获取指定ListView中指定index的item

    get_list_item $list_view 1
    注：version 1
    
#### get_list_count
获取指定ListView中子项的个数

    get_list_count $list_view
    注：version 1

#### load_more
上拉加载（一次上拉范围为屏幕中指定list_view的高度）

    load_more $list_view
    注：version 1
    
#### refresh_content
下拉刷新指定ListView

    refresh_content $list_view
    注：version 1
    
#### find_view_by_id
通过id和父级view获得指定view

    find_view_by_id $parent_view "view_id"
    注：version 1
  
#### click_on_text
点击对应文本

    click_on_text "text"
    注：version 1

#### click_on_view
点击对应view

    click_on_view
    注：version 1
    
#### wait_for_text
等待页面上的指定文字出现（20s后等不到超时）

    wait_for_text "text"
    注：version 1
  
#### enter_text
在指定View中输入指定文字

    enter_text
    注：version 1

#### launch_app
启动指定app

    launch_app "package_name"
    注：version 1

#### finish_app
关闭活动的app

    finish_app

#### scroll_to_right
右滑屏幕

    scroll_to_right
    
#### scroll_to_left
左滑屏幕

    scroll_to_left

#### get_text_from_parent
获取父级view下的指定文本,返回TextView

    get_text_from_parent parent_view text 1
    注：index不输入时，默认为0

#### get_current_package_name
获取当前应用的包名，返回包名

    get_current_package_name
    
#### press_home_button
点击home键

    press_home_button



#### scroll_up

Scrolls up the screen.

returns True if more scrolling can be performed and False if it is at the top of the screen

    scroll_up

#### scroll_down

Scrolls down the screen.

return True if more scrolling can be performed and False if it is at the end of the screen

    scroll_down

#### scroll_to_top

Scrolls to the top of the screen.

    scroll_to_top

#### scroll_to_bottom

Scrolls to the bottom of the screen.

    scroll_to_bottom
    
#### scroll_list_to_top

Scrolls to the top of the specified AbsListView.

* param list_view: the AbsListView to scroll

* return: True if more scrolling can be performed

```
scroll_list_to_top $listview
```

#### scroll_list_to_bottom

Scrolls to the bottom of the specified AbsListView.

* param list_view: the AbsListView to scroll

* return: True if more scrolling can be performed

```
scroll_list_to_bottom $listview
```

#### wait_text_in_list

Scroll list one screen by one. Not scroll line by line
* param list_view:
* param text:
* return: True if found the text

```
wait_text_in_list $listview text
```
#### wait_for_view
wait for view by class name
```
wait_for_view "com.ifeng.newvideo.videoplayer.widget.skin.VideoSkin" as video_skin
```

#### get_displayed_views

get views in window rect by view id str
* param res_id:
* return:

```
get_displayed_views id_string
```

#### get_view_child_count
获取view子节点数量

		get_view_child_count "some_view_id"  as child_count

#### get_group_child_count
获取viewGroup child 数量

	get_group_child_count $obj  as child_count

#### get_soft_input_state
通过edit_view获取软键盘状态

	get_soft_input_state $edit_view as input_state

#### assert_string_empty
确定字符串为空即‘’

	assert_string_empty $comment_count

#### assert_view_is_show
确定view是展示状态

	assert_view_is_show $control_seekBar

#### assert_view_not_show
确定view 是隐藏状态

	assert_view_not_show $control_seekBar

#### set_screen_portrait
转到竖屏

	set_screen_portrait

#### set_screen_landscape
转到横屏

	set_screen_landscape

#### go_back
返回

	go_back

#### set_edit_text
设置 edit 内容

	set_edit_text $send_comment_edit "文明上网，遵守文明上网-1"

#### clear_edit_text
清除 edit 内容

	clear_edit_text $send_comment_edit

#### get_web_url
获取当前web页面的url

	get_web_url as web_url

#### assert_contain_text
确定 src_text包含desc_text

	assert_contain_text $web_url "https://open.weibo.cn"

#### scroll_view_to_left
向左滑动指定view

    scroll_view_to_left view
    
#### scroll_view_to_right
向右滑动指定view

    scroll_view_to_right view

#### assert_view_is_focused
验证指定view的isFocused属性是否为True

    assert_view_is_focused view

#### assert_view_is_enabled
验证指定view的isEnabled属性是否为True

    assert_view_is_enabled view

#### assert_view_is_not_enabled
验证指定view的isEnabled属性是否为False

    assert_view_is_not_enabled view

#### get_child_view
根据parent_view获取第index位置的child_view

    get_child_view $title_right_container 1 as video_audio

#### perform_click_view
发送view的点击信号，相当于点击view

    perform_click_view $video_audio

## 2.断言关键字
#### assert_false
Check that the expression is false.

    assert_false expr

#### assert_true
Check that the expression is true.

    assert_true expr

#### assert_equal
Fail if the two objects are unequal as determined by the '=='

    assert_equal first second

#### assert_not_equal
Fail if the two objects are equal as determined by the '!=' operator.

    assert_not_equal first second

#### assert_less
Check a < b

    assert_less a b

#### assert_less_equal
Check a <= b
    
    assert_less_equal a b

#### assert_greater
Check a > b

    assert_greater a b

#### assert_greater_equal
Check a >= b
    
    assert_greater_equal a b

#### assert_is_none
Check obj is None
    
    assert_is_none obj

#### assert_is_not_none
Check obj is not None
        
    assert_is_not_none obj 
## 3.视频业务关键字

### 1) 通用

####import
引入关键字包

    import ifeng_video
####start_video
启动

    start_video 
####switch_tab
切换底部Tab

    switch_tab "我的"  

####check_current_page
检查当前页为page_name   

    check_current_page “page_name”    
    注：page_name:自媒体、点播底页、专栏播放底页 、直播底页、大图频道、缓存播放页   
####check_video_state 
检测视频状态

	check_video_state  "state"
####set_video_state  
设置播放页视频状态

	set_video_state "state" "index" 或set_video_state  "state"   
	注：
	state: play or pause 
	index 默认为0
####get_current_progress
获取视频播放进度

	get_current_progress  "index" as progress 或 get_current_progress as progress  
	注：index 默认为0

####drag_progress_bar
拖拽进度条

	drag_progress_bar $control_seekBar 60 80 10
	注：分10次拖拽，从60% 拖拽到80%（拖拽次数要大于等于10 才能看出拖拽效果），

####check_player_type
检查当前播放器类型

	check_player_type "audio"
	注：检查当前播放器为音频播放；为视频播放为：check_player_type "video"

### 2) 启动页
#### scroll_into_main    

滑动欢迎页，进入首页    

    scroll_into_main
    
####scroll_click_into_main  

滑动欢迎页， 点击进入首页 

    scroll_click_into_main
      
####back_reopen 

将程序置于后台，等待指定时间后再重新打开（无参时为默认不等待）

    back_reopen / back_reopen 2

### 3) 首页

#### switch_channel

切换频道

    switch_channel "精选"

#### scroll_channel_right

向右滑动顶部频道

    scroll_channel_right

#### scroll_channel_left

向左滑动顶部频道

    scroll_channel_left


### 4) 直播

### 5) 订阅

### 6) 我的
#### login_in
登录

		login_in "account" "password"
#### exit_login
退出

		exit_login