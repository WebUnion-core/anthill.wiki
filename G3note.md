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