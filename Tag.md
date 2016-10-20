##1、新建Tag：
用户：测试人员  
功能描述: 新建标识  
操作流程：  
1、在Tag 展示栏的上方，点击‘+’按钮,软件弹出Add Tag 窗口  
2、在Add Tag 窗口中输入 Tag Name  
3、在Add Tag 窗口中输入Tag Description   
4、点击’SAVE’按钮,提示‘tag insert success’即代表成功。  
5、在Add Tag 窗口可继续更改内容，重复3步骤  
操作步骤图：  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/add_tag.png)  
注意事项：  
1、在Add Tag窗口填写信息时，Tag Name、Tag Description 必须都要填写
##2、修改Tag：
用户：测试人员  
功能描述：修改标识  
操作流程：  
1、点击要修改的标签  
2、点击修改按钮（铅笔图标）,软件弹出Add Tag窗口  
3、修改Tag Name  
4、修改Tag Description  
5、点击’SAVE’按钮,提示‘tag updata success’即代表成功。  
6、在Add Tag 窗口可继续更改内容，重复3-5步骤  
操作步骤图：  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/modify_tag.png)   
注意事项：  
1、在Add Tag窗口修改信息时，Tag Name、Tag Description 不可为空
##3、删除Tag：  
用户：测试人员  
功能描述：删除Tag  
操作流程：  
1、点击要删除的标签  
2、点击删除按钮‘垃圾桶’图标，软件弹出删除提示  
3、点击‘Yes’  
操作步骤图：  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/delete_tag.png)    
注意事项：  
1、tag栏中‘全部’和‘无标识’点击删除无效，不可删除  
2、删除tag时，将解除此tag与其对应case的关系  
##4、查询Tag关联的case
用户：测试人员  
功能描述：根据tag 查询case  
操作流程：  
（I）点击tag，窗口右侧即出现tag关联的case，查询框会自动填充选中的tag  
（II）直接在查询框中输入tag name  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/search.png)    
注意事项：  
1、查询多个tag name时，在查询框中输入多个tag name 以英文’;’分割  
2、当查询框不输入，点击查询时，查询所有case  