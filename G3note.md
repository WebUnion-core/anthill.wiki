07:03:30.425 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][AppController]#execute 客户端请求报文: ---> [xml request] <v:Envelope xmlns:c="http://schemas.xmlsoap.org/soap/encoding/" xmlns:d="http://www.w3.org/2001/XMLSchema" xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns:v="http://schemas.xmlsoap.org/soap/envelope/"><v:Header><n0:request_head xmlns:n0="http://www.gmcc.net/ngcrm/"><n0:menuid></n0:menuid><n0:process_code>qrysysusecaliber</n0:process_code><n0:verify_code></n0:verify_code><n0:req_time>20181129070229</n0:req_time><n0:req_seq>20181129070229</n0:req_seq><n0:unicontact></n0:unicontact><n0:token>0684E5F11481DC0688403F9E1A02CC373C6EF85C1E73D80862DF87359B496F65AF46299D1B8ED5C680B55F3E7D27134DC60E052A9DC20158B18C6D5D123D8B4EF43569EFD4BB47CB</n0:token><n0:testflag>1</n0:testflag><n0:route><n0:route_type>0</n0:route_type><n0:route_value>230</n0:route_value></n0:route><n0:channelinfo><n0:operatorid>KF02336</n0:operatorid><n0:channelid>G3CQCMOP</n0:channelid><n0:unitid></n0:unitid></n0:channelinfo></n0:request_head></v:Header><v:Body><qrysysusecaliberreq><tagset><operid>KF02336</operid><region>230</region><paramid>APP_WaterMark_Date</paramid></tagset></qrysysusecaliberreq></v:Body></v:Envelope>

07:03:30.425 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][AppController]#execute 版本1.05请求requestMsg头里的的接口的命令字为：--->qrysysusecaliber

07:03:30.427 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][BipcodeConf]#getUrlName 返回前的地址URL为：----》CVS

07:03:30.428 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][AppController]#execute 根据接口命令字获取到的urlname为---》 CVS

07:03:30.429 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][EnvironmentConf]#getAddress 从缓存里拿的url值为：----》http://10.191.22.247:9001/fcgi-bin/CMOP

07:03:30.431 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][EnvironmentConf]#getAddress 返回前的地址URL为：----》http://10.191.22.247:9001/fcgi-bin/CMOP

07:03:30.431 INFO  [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][AppController]#execute 服务端请求URL: ---> [xml url] http://10.191.22.247:9001/fcgi-bin/CMOP

07:04:00.473 ERROR [[ACTIVE] ExecuteThread: '41' for queue: 'weblogic.kernel.Default (self-tuning)'][AppController]#execute 请求过程出现异常！
com.huawei.g3.exception.ServerException: 请求服务失败
	at com.huawei.g3.utils.HttpUtil.request(HttpUtil.java:133) ~[HttpUtil.class:na]
	at com.huawei.g3.utils.HttpUtil.post(HttpUtil.java:105) ~[HttpUtil.class:na]
	at com.huawei.g3.action.AppController.execute(AppController.java:54) ~[AppController.class:na]
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[na:1.6.0_45]
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39) ~[na:1.6.0_45]
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25) ~[na:1.6.0_45]
	at java.lang.reflect.Method.invoke(Method.java:597) ~[na:1.6.0_45]
	at org.springframework.web.method.support.InvocableHandlerMethod.invoke(InvocableHandlerMethod.java:219) [spring-web-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:132) [spring-web-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:104) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandleMethod(RequestMappingHandlerAdapter.java:745) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:686) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:80) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:925) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:856) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:936) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at org.springframework.web.servlet.FrameworkServlet.doPost(FrameworkServlet.java:838) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:727) [javax.servlet_1.0.0.0_2-5.jar:2.5]
	at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:812) [spring-webmvc-3.2.4.RELEASE.jar:3.2.4.RELEASE]
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:820) [javax.servlet_1.0.0.0_2-5.jar:2.5]
	at weblogic.servlet.internal.StubSecurityHelper$ServletServiceAction.run(StubSecurityHelper.java:227) [weblogic.jar:10.3.6.0]
	at weblogic.servlet.internal.StubSecurityHelper.invokeServlet(StubSecurityHelper.java:125) [weblogic.jar:10.3.6.0]
	at weblogic.servlet.internal.ServletStubImpl.execute(ServletStubImpl.java:301) [weblogic.jar:10.3.6.0]
	at weblogic.servlet.internal.ServletStubImpl.execute(ServletStubImpl.java:184) [weblogic.jar:10.3.6.0]
	at weblogic.servlet.internal.WebAppServletContext$ServletInvocationAction.wrapRun(WebAppServletContext.java:3750) [BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.servlet.internal.WebAppServletContext$ServletInvocationAction.run(WebAppServletContext.java:3714) [BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.security.acl.internal.AuthenticatedSubject.doAs(AuthenticatedSubject.java:321) [com.bea.core.weblogic.security.identity_1.2.0.0.jar:1.2.0.0]
	at weblogic.security.service.SecurityManager.runAs(SecurityManager.java:120) [com.bea.core.weblogic.security.wls_1.0.0.0_6-2-0-0.jar:6.2.0.0]
	at weblogic.servlet.internal.WebAppServletContext.securedExecute(WebAppServletContext.java:2283) [BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.servlet.internal.WebAppServletContext.execute(WebAppServletContext.java:2182) [BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.servlet.internal.ServletRequestImpl.run(ServletRequestImpl.java:1499) [BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.work.ExecuteThread.execute(ExecuteThread.java:263) [BUG27919965_10360180717.jar:1.11.0.0]
	at weblogic.work.ExecuteThread.run(ExecuteThread.java:221) [BUG27919965_10360180717.jar:1.11.0.0]
Caused by: java.net.SocketTimeoutException: Read timed out
	at java.net.SocketInputStream.socketRead0(Native Method) ~[na:1.6.0_45]
	at java.net.SocketInputStream.read(SocketInputStream.java:129) ~[na:1.6.0_45]
	at java.io.BufferedInputStream.fill(BufferedInputStream.java:218) ~[na:1.6.0_45]
	at java.io.BufferedInputStream.read1(BufferedInputStream.java:258) ~[na:1.6.0_45]
	at java.io.BufferedInputStream.read(BufferedInputStream.java:317) ~[na:1.6.0_45]
	at weblogic.net.http.MessageHeader.isHTTP(MessageHeader.java:226) ~[BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.net.http.MessageHeader.parseHeader(MessageHeader.java:148) ~[BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.net.http.HttpClient.parseHTTP(HttpClient.java:478) ~[BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.net.http.HttpURLConnection.getInputStream(HttpURLConnection.java:412) ~[BUG27919965_10360180717.jar:10.3.6.0]
	at weblogic.net.http.SOAPHttpURLConnection.getInputStream(SOAPHttpURLConnection.java:37) ~[weblogic.jar:10.3.6.0]
	at weblogic.net.http.HttpURLConnection.getResponseCode(HttpURLConnection.java:1038) ~[BUG27919965_10360180717.jar:10.3.6.0]
	at com.huawei.g3.utils.HttpUtil.request(HttpUtil.java:131) ~[HttpUtil.class:na]
	... 32 common frames omitted
