# 对比

如果使用nodejs来搭建Service服务，那么我们首选`express`或者`koa`，而`fastify`告诉我们一个数据：

| Framework          | Version                    | Router?      |  Requests/sec |
| :----------------- | :------------------------- | :----------: | ------------: |
| hapi               | 18.1.0                     | &#10003;     | 29,998        |
| Express            | 4.16.4                     | &#10003;     | 38,510        |
| Restify            | 8.0.0                      | &#10003;     | 39,331        |
| Koa                | 2.7.0                      | &#10007;     | 50,933        |
| **Fastify**        | **2.0.0**                  | **&#10003;** | **76,835**    |
| -                  |                            |              |               |
| `http.Server`      | 10.15.2	                  | &#10007;     | 71,768        |

从数据中可以看出，`Koa`的性能远大于`express`。当然，它的测试基于简单的单路由测试。不过由此我们可以看到`fastify`的性能远大于`Koa`。相信使用过`fastify`的小伙伴都会对它的性能速度感到惊讶。其实原理很简单，就是请求的URL快速匹配Callback。如何做到，理论上也很简单，就是找寻它的最短路径来匹配。所以一般能够快速匹配的，都是通过空间换时间的方式来达到效果。

这里，我还想告诉大家一点，`fastify`并不是最快的。

## 主角

今天的主角就是[koa-rapid-router](https://github.com/cevio/koa-rapid-router)。为什么我们会以`KOA`打头呢？因为这篇文章目的其实是与`koa-router`的比较，而不是`fastify`。而此路由架构，也是为了在使用`KOA`的时候能够接近`fastify`的性能（经过测试，没有超过`fastify`，`KOA`本身的性能也有问题）。

接下来，我们会抛出一系列的测试数据来告诉大家`Koa-router`的性能是何其糟糕。我们分别使用这样的原则来测试

1. 向每个架构注入10000个静态路由，测试最末尾的那个。
2. 使用相同的测试命令 `autocannon -c 100 -d 40 -p 10 <url>`
3. 对比静态路由和动态路由性能上的差距

测试代码全部在[这里](https://github.com/cevio/koa-rapid-router/blob/master/test/index.js)

## 静态路由对比

我们写入如下的代码

```javascript
for (let i = 0; i < 10000; i++) {
  router.get('/uuid/' + (i + 1), async (ctx) => ctx.body = 'ok');
  vrouter.get('/uuid/' + (i + 1), (res) => res.end('ok'));
  route_2.get('/interface/api/uuid/' + (i + 1), async (ctx) => ctx.body = 'ok');
  fastify.get('/interface/api/uuid/' + (i + 1), (request, reply) => reply.send('ok'));
}
```

接着进行测试 `npm run test`，得到数据：

*Preview:*

![koa-rapid-router:static](https://github.com/cevio/koa-rapid-router/raw/master/preview/performance-static.png)

*Results*

| command | architecture | Latency | Req/Sec | Bytes/Sec |
| :-----: | :----------: | :-----: | :-----: | :-------: |
| **test:koa** | `koa + koa-router` | 245.07 ms | 394.25 | 56 kB |
| **test:fast** | `fastify` | 1.96 ms | 49324 | **7 MB** |
| **test:rapid** | `koa + koa-rapid-router` | 2.17 ms | 44828.8 | 6.37 MB |
| **test:http** | `http + koa-rapid-router` | **1.64 ms** | **58911.2** | 5.95 MB |
