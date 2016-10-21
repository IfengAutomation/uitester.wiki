# 数据导入\导出
##1、数据导入：
用户：测试人员    
功能描述：将dpk数据文件与本地数据库进行数据合并，生成新的case数据    
操作流程：    
 1、用户点击导入    
 2、软件提示选择路径：用户填写/选择路径，点击导入    
 3、软件验证数据并导入数据
 I:    
 (1)数据验证有冲突，软件展示冲突内容（标识）    
 (2)用户修改冲突内容    
 (3)用户点击’OK’    
 (4)软件合并数据，并提示成功
 II:    
 (1)数据验证无冲突，软件合并数据，并提示成功
操作步骤如下：  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/import_data.png)  
有冲突时：  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/import_data_confict.png)  
  
##2、数据导出：
用户：测试人员   
功能描述：用户将编写的case 以dpk文件格式导出到本地指定路径存储   
操作流程：   
1、在case manage中点击“case 导出”    
2、软件提示选择路径：用户填写/选择路径  
3、点击导出,数据导出成功后，软件提示导出成功，生成dpk文件在本地指定路径   
操作步骤如下：  
![](https://github.com/IfengAutomation/uitester/blob/master/wiki/images/case_manager/export_data.png)  