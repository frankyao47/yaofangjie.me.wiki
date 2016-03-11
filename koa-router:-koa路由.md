[Github地址](https://github.com/alexmingoia/koa-router)
## 学习笔记
* REST API: router.get|put|post|patch|delete(url, generator)
    * 支持可变路由参数: e.g. '/:id', [匹配准则](https://github.com/pillarjs/path-to-regexp)
    * 通过```this.params.xx```来获取参数
    * 路由可以有名字: ```router.get(name, url, generator)```, 可以由```router.url(name, params)```来生成指定url
    * 路由可以有多个middleware: ```router.get(url, g1, g2)```, 依次执行?
    * 可以嵌套路由: ```router2.use(url, router1.routes(), router1.allowedMethods())```
    * 路由可以有前缀: ```var route = new Router({prefix: '/users'})``` or ```router.prefix(url)```
* Router instance API
    * router.routes: router middleware
    * router.use([path], middleware, [...]): Use given middleware(s) before route callback.
    * router.allowedMethods([options]): 
    * router.redirect: 301 redirect

## TODO