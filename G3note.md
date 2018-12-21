```
- 612 -

- [完成]APP供应商得分查看[lanzhigui](供应商得分查看，供应商得分)-王祖兵:

【Third_006_06】
【supplierScoreView】

[完成] qrysupplierscorelist
[完成] scoreadjustsubm
[完成] qrymodifysupplierscore

- [完成]APP供应商打分审批[lanzhigui](供应商打分审批，打分审批)-王祖兵:

【Third_006_05】
【supplierGradeApprove】

[完成] qryscoreapprovelist
[完成] scoreapprovesubm

- [完成]APP分公司宣传对供应商打分[hwyangchenguang](分公司宣传打分)-王祖兵:

【Third_006_04】
【branchPropaGrade】

[完成] qrybranchscoresupplierlist
[完成] branchscoresuppliersubm
[完成] qrybranchscoresupplierdetail

- [完成]APP渠道经理对供应商打分[wuyunwei](对供应商打分，渠道经理打分)-王祖兵:

【Third_006_03】
【managerScore】

[完成] qrymanagerscoresupplierlist
[完成] managerscoresuppliersubm

- [完成]APP新增宣传管理打分进度查询[wuyunwei](宣传管理打分进度，渠道经理打分进度)-赵成川:

【Third_006_02】
【propagandaMarksProgress】

[完成] qrypropagandascore
[完成] qrypropagandascoredetail
[完成] branchscorewarn，分公司管理角色才可催办 

- [完成]APP新增渠道经理供应商打分进度查询[wuyunwei](供应商打分进度，渠道经理打分进度)-赵成川：

【Third_006_01】
【channelMarksProgress】

[完成] managerscoresupplier
[完成] managerscoresupplierdetail
[完成] managerscorewarn，分公司管理角色，维度选渠道经理才可催办

- [完成]巡店增加签退签到功能-伍海波:

【统一巡店】【巡店日志】【巡店日志table页】

[完成] qryvisitchannellist
[完成] savevisitwork
[完成] checkshopsign
[完成] checkshopout

```

```
- 6 -

- 流程处理

模块名: processHandle

菜单ID: undefined

接口:
1. qrygeneralprocess(列表)
2. qrygeneralprocessflow(详情)
3. dealmyprocess(归档)
4. generalprocesstodo(代办处理)

- 新建流程

模块名: createProcess

菜单ID: undefined

接口:

1. qrygeneralprocess(列表)
2. dealmyprocess(删除草稿)
3. generalprocesssubmit(保存草稿、新建通用流程)

问题:

1. qrygeneralprocess出参procstatus的作用？(流程处理才用到)
2. 草稿编辑页的下一步处理人处理逻辑如何？传参情况如何？
3. 草稿编辑页的附件逻辑(单个)，纯展示还是先展示并且点击之后可修改附件还是纯上传？
4. 点击按钮组后要进行什么操作？需要返回前一个页面吗？
```

```
- 115 -

1. qrylocalcheatphonedetail: 养机明细接口，saletime格式为YYYY-MM-DD，imeinum(串号)、phonenum(手机号)限制最大长度为11位数字

```