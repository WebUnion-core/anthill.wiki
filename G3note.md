```
| views/phone/wjt20
----| [子页面]
---- ----| pageComp.js*
---- ---- ----| displayName* : 页面ID
---- ---- ----| [各种生命周期]
---- ----| view.jsx*
---- ---- ----| id* : 页面ID
---- ---- ----| tagName? : 默认div
---- ---- ----| attributes?
---- ---- ----| authMenuId* : 菜单ID
----| actions.js* : 对应setting.js的actionTypes，用dispatcher.handlerViewAction封装
----| setting.js*  
---- ----| defaults* : 用fromJS封装  
---- ----| actionTypes* : 对应actions.js，用keyMirror封装  
---- ----| events?  
---- ----| [静态数据]  
----| store.js*  
---- ----| regDispatch* : 注册setting.js所有的actionTypes  
---- ----| get?  
---- ----| set?  
---- ----| recover?  
---- ----| [接口调用方法的封装]  

| views/phone/newHome/list/view.jsx : 添加路由

| models  
----| [接口模块]  

| routers/phone/wjt20.js  
----| callback* : type要设定为具体子页面名
```

```
详情页下发数据为空的，直接不展示，也不回填"--"

涉及角色 :

1. 渠道经理(CMOP_AREACHANNELADM);
2. 店长(CMOP_SHOP_OWNER);
3. 代理商(CMOP_AGENT);
4. 代理商营业员(CMOP_AGENT_STAFF);
5. 自营厅营业员(CMOP_STAFF);
6. 市公司运营人员(CMOP_CITY_OPERATION);
7. 分公司渠道运营管理(CMOP_BRANCH_MANAGER);
8. 市公司渠道运营支撑(CMOP_CITY_OPERATE_ADMIN);

工单列表 : qryworkorderlist接口

1. 待处理 : 1\2\8\7支持快速筛选(全部、休眠审批、回复审批)、批量审批
   展示 -- 渠道名称、问题类型、问题级别、审批（下派）时限、回复时限、
           是否超时、当前处理人、创建时间、创建人、当前环节(字典组WorkOrderLink)

2. 可转派 : 1\2\7开放
   展示 -- 渠道名称、问题类型、问题级别、审批（下派）时限、回复时限、
           是否超时、创建时间、当前处理人、创建人、当前环节(字典组WorkOrderLink)

3. 已处理 : 
   展示 -- 渠道名称、问题类型、问题级别、审批（下派）时限、回复时限、
           是否超时、处理完成时间、创建人、是否合格

TODO:

- [over]【工单处理-详情】工单处理卡片补充;
- [over]【工单处理-详情】回复信息卡片补充，回复审批带附件;
- [over]【工单处理-高级搜索】未完成;
- [over]【工单创建】是否合格项默认为"是";
- [over]【工单处理-详情】需要增加本环节超时时间【环节超时时间】，放在渠道名称下面;
- [over]【工单处理-详情】工单休眠时间改为 休眠结束时间，休眠审批可修改。
- [over]【工单处理】CMOP_BRANCH_MANAGER改为CMOP_AREA_OPERATION和CMOP_BRANCH_OPERATION

TEST:

<n0:process_code>qrymessagelist</n0:process_code>      <n0:verify_code/>      <n0:resp_time>20181129070459</n0:resp_time>      <n0:sequence>        <n0:resp_seq/>        <n0:operation_seq/>      </n0:sequence>      <n0:retinfo>        <n0:retcode>0</n0:retcode>        <n0:rettype>0</n0:rettype>        <n0:retmsg/>      </n0:retinfo>    </n0:response_head></v:Header><v:Body><n0:qrymessagelistresp>      <n0:crset/>    </n0:qrymessagelistresp></v:Body></v:Envelope>
07:04:59.550 INFO  [[ACTIVE] ExecuteThread: '47' for queue: 'weblogic.kernel.Default (self-tuning)'][AppIntercepter]#postHandle 客户端返回明文: ---> [json response] {"response_body":{"qrymessagelistresp":{"crset":{"messagelist":[]}}},"response_head":{"menuid":"G3CQCMOP","process_code":"qrymessagelist","resp_time":"20181129072404550","retinfo":{"retcode":"0","retmsg":"请求成功","rettype":"0"},"sequence":{"operation_seq":"20181129070501","resp_seq":"20181129070501"},"token":"","verify_code":""}}
<2018-11-29 ����07ʱ05��00�� CST> <Error> <HTTP> <BEA-101105> <[ServletContext@1071494661[app:CQChannelWeb module:app path:/CQChannelWeb spec-version:2.5]] error-page location: "/error/jsp/notFound.jsp" for the error-code: "404" does not exist. Serving the default error page.> 
<2018-11-29 ����07ʱ05��00�� CST> <Error> <HTTP> <BEA-101020> <[ServletContext@1071494661[app:CQChannelWeb module:app path:/CQChannelWeb spec-version:2.5]] Servlet failed with Exception
java.lang.IllegalStateException: strict servlet API: cannot call getOutputStream() after getWriter()
	at weblogic.servlet.internal.ServletResponseImpl.getOutputStream(ServletResponseImpl.java:294)
	at com.tacitknowledge.filters.gzipfilter.GZIPFilter.doFilterInternal(GZIPFilter.java:75)
	at com.tacitknowledge.filters.GenericFilter.doFilter(GenericFilter.java:63)
	at weblogic.servlet.internal.FilterChainImpl.doFilter(FilterChainImpl.java:60)
	at weblogic.servlet.internal.WebAppServletContext$ServletInvocationAction.wrapRun(WebAppServletContext.java:3748)
	Truncated. see log file for complete stacktrace
> 

```