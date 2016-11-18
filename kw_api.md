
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

    click_id "some_view_id" “index”   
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
#### get_text

  根据Id获取text

    get_view  "some_view_id" as $some_view_text


#### sleep

  等待一段时间，时间单位毫秒

    sleep  "1000"
## 2.断言关键字
#### check_relation
检查数据之间的关系 

		check_relation "arg1", "agr2", "relation"
#### check_view_none 
检查view不存在

		check_view_none "some_view_id"
#### check_view_not_none 
检查view存在

		check_view_not_none "some_view_id"   
## 3.视频业务关键字

### 1) 通用

#### <1> switch_tab
切换底部Tab

    switch_tab "我的"  
#### <2> check_current_page
检查当前页为page_name   

    check_current_page “page_name”    
    注：player_type:we_media or video_player or topic_player or live or pic_player or local_player

#### <3> set_video_state  
设置播放页视频状态

		set_video_state "player_type" "state"
		注：设置播放页视频状态（点播底页、专栏播放底页、大图横屏、缓存播放）
		player_type: video_player or topic_player or live or pic_player or local_player
           state: play or pause
####<4> get_current_progress
获取视频播放进度

		get_current_progress "player_type" "index" as progress
		注：index 默认为0
####<5> check_video_state 
检测视频状态

		check_video_state "player_type", "state"
####<6> get_view_child_count
获取view子节点数量

		get_view_child_count "some_view_id"  as child_count





### 2) 启动页
#### <1> scroll_into_main    

滑动欢迎页，进入首页    

    scroll_into_main
    
#### <2> scroll_click_into_main  

滑动欢迎页， 点击进入首页 

    scroll_click_into_main
      
#### <3> back_reopen 

将程序置于后台，等待指定时间后再重新打开（无参时为默认不等待）

    back_reopen / back_reopen 2

### 3-1) 首页

#### <1> switch_channel

切换频道

    switch_channel "精选"

#### <2> scroll_channel_right

向右滑动顶部频道

    scroll_channel_right

#### <3> scroll_channel_left

向左滑动顶部频道

    scroll_channel_left
### 3-2) 点播
#### 点播底页：
##### check_text_view_line
检查text view 行数

		check_text_view_line "some_view_id" "line_count"
### 4) 直播

### 5) 订阅

### 6) 我的
#### login_in
登录

		login_in "account" "password"
#### exit_login
退出

		exit_login