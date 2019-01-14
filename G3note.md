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

【新建流程】问题:

1. 【草稿-编辑】的下一步处理人处理逻辑如何？调用qryappauther？传参情况如何？
2. 【草稿-编辑】点击"保存"、"删除"按钮调完接口需不需要返回前一个页面？
3. 【新建流程-下一步】信息录入后直接返回，提示是否保存草稿，是在前一个页面【新建流程-编辑】弹出弹窗还是其他形式？假如点击"是"进行什么操作？"否"进行什么操作？
4. 【草稿-列表】文档描述展示"标题"、"缓急程度"、"密级"、"接收时间"，高保真展示"标题"、"缓急程度"、"密级"、"正文"？
5. 【草稿-编辑】填写"处理意见"(保存草稿流程需要)，【草稿-下一步】也需要填写"处理意见"，两者填写的内容需不需要同步，即【草稿-下一步】填写处理意见后点击提交返回【草稿-编辑】时，【草稿-编辑】的处理意见需不需要变为【草稿-下一步】一样？

【本地养机】调整：

1. qrylocalcheatphonedetail入参saletime格式为"YYYY-MM-DD"，与接口方确认;
2. 高级筛选，短号和手机号做输入校验，长度小于等于11，不允许输入非数字;
3. channelid全部改为orgid;

```

```
巡店日志统计 分页 -> 下拉分页
自定义业务销量 分页 -> 下拉分页
自定义业务销量 点击排序后置于第三列
```

```
本地养机核查【wuyunwei -> 预警管理 -> 本地养机核查】：

qrylocalcheatphone -> 201809

日常问题【wuyunwei -> 统一支撑 -> 经验分享 -> 日常问题】：

querymyproblemlist -> 附件待确认
myproblemlistinfo -> 附件待确认

巡店日志统计【hwyangchenguang -> 统一巡店 -> 巡店日志统计】：

城一 -> 文俊
```