# 1.UI

### 1.用例管理

* [tag](https://github.com/IfengAutomation/uitester/wiki/Tag)
*  [case](https://github.com/IfengAutomation/uitester/wiki/Case)
* [search](https://github.com/IfengAutomation/uitester/wiki/Case-Search)
* [import/export data](https://github.com/IfengAutomation/uitester/wiki/case_usage_scenarios)

### 2.用例编辑

* [add case](https://github.com/IfengAutomation/uitester/wiki/Add-Case)
* [edit case](https://github.com/IfengAutomation/uitester/wiki/Edit-Case)
* [tag](https://github.com/IfengAutomation/uitester/wiki/Add-Tag-To-Case)
* [edit data](https://github.com/IfengAutomation/uitester/wiki/Edit-Data)
* [debug run](https://github.com/IfengAutomation/uitester/wiki/Debug-Run)

### 3.执行测试

* [run](https://github.com/IfengAutomation/uitester/wiki/Case-Run)

### 4.报告管理

### 5.配置


# 2.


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
	* 选用wifi, adb模式将手机上端口映射到pc端,无法从手机上发起连接到pc,只能由pc连接到手机, 
        和设计场景不符.故不选用adb方案.

2.RPC协议

	支持:python android ios
	1)google protocol buffer
	2)序列化json. xml
        选用Json-RPC方案,初期实现成本较低. 后期有更高要求时可更换协议实现方案.
	* 基于 https://en.wikipedia.org/wiki/JSON-RPC 用Java和Python实现Android端和PC端的Encoder和Decoder . 
	* 定义\n表示Json数据结束, 因此Json数据内部的\n需要转译.

3.Driver

	DriverManager 处理Request请求
	RPCMethod 各命令的实现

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
	
[用户场景分析](case_usage_scenarios)

7.Report

	历史记录
	报告界面
	导出(搜集需求)