##测试框架功能点##

* UI Driver: 用于驱动UI组件
* Common Driver: 标准的测试API
* Test Engine:用于接收测试命令,并调用Driver进行测试,并返回测试执行结果.
* Test Runner:管理设备,向Engine发送测试命令,并记录结果.
* Case Manager:用例管理
* Case Editor:用例编辑器
* Report Manager:测试报告管理

* Data Driven: keywords描述测试路径及操作 + 表格存贮测试数据
* Proxy:保持现状/由python迁移到手机



##待完成任务:##
1.连接
        
    adb:
	wifi:
	1) 建立测试模型
	2) 分析测试结果
	* 选用wifi

2.RPC协议

	支持:python android ios
	1)google protocol buffer
	2)序列化json. xml
	* 基于 https://en.wikipedia.org/wiki/JSON-RPC 分别用Java和Python实现Encoder和Decoder . 
	* 定义特殊的标记,表示Json数据结束.

3.Driver

	video稍后做
	common可做

4.Engine

	依赖1,2,3

5.Runner

	服务.开启端口.
	管理设备列表.
	安装测试包
	启动Engine
	发送接收命令
	汇总结果

6.Case Manager

	存储 case表及数据表
	本地存储case/支持增删改
	分类
	json编辑器(无功能)
	代理也是用关键字+表格	

7.Report

	历史记录
	报告界面
	导出(搜集需求)