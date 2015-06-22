Welcome to the friends-circle wiki!

确保端口号不冲突
- front-end port : 8080
- back-end port  : 3000

##更新日志
#### 1.0.3 重构gulpfile , 现可配置路径 [2015-06-22]

#### 1.0.2 使用less替换、重构css , 使用gulp压缩合并js,编译压缩css [2015-06-21]
---------

#### 1.0.1 优化后端api [2015-06-19]

    规范api返回信息的格式
    {
        'status' : {
            'code' : xxx,
            'message' : xxx
        },
        'data' : xxx
    }
---------

#### 1.0.0 正式版 [2015-06-18]

基本功能

    登录、注册 [ 含基本验证 ]
    查询用户 [ by nickname or email ]
    好友申请 [ dynamic update by socket.io ]
    接受申请或标记已读 [ dynamic update by socket.io ]
    好友列表 [ online or offline dynamic update by socket.io ]
    创建聊天组 [dynamic update by socket.io]
    进入、退出聊天组 [ logout后自动退出 ]
    群组聊天 [ 基于 socket.io 仅支持同一时间单一群组聊天，可切换聊天组, 支持markdowm ]
    发布新鲜事 [ 仅好友可见 , 可选是否需要markdown]
    编辑，删除新鲜事 [ 仅发布者可操作 ]
    点赞新鲜事 [ 好友均可 ]
    修改个人信息 [ username or signature ]

