## 爬虫逻辑

1，访问用户主页：`https://www.instagram.com/kingljames/`，得到响应源码`html`  
2，使用`cheerio`库解析其数据标签，即`span#react-root`的后面的一个`script`标签，转换成`json`  
3，数据在`entry_data.ProfilePage[0].graphql.user.edge_owner_to_timeline_media`这个路径  
4，这个路径的值：
```
{
  count: 8, // post总数
  page_info: {}, // 没用
  edges: [] // 当前页的posts数据
}
```
5，遍历`edges`  
```
{
  __typename: '', // GraphSidecar 表示有多个media，每个可以是video/photo  GraphImage 表示photo  GraphVideo 表示video
  id: '1848084569477432876', // post的唯一id
  shortcode: 'Bmltx_WlUYs', // https://www.instagram.com/p/Bmltx_WlUYs/?taken-by=kingljames  可以打开这个post
}
```


6，翻页  
翻页的时候，通过`postman`模拟，发现至少需要两个请求头：
```
user-agent: '', // 和之前的请求保持同一个请求头
x-instagram-gis: c6498a92539b7593a5a56a580ab27723 // 这个参数很难得到。是js动态生成的。根据queryId和after的值。
```

## `x-instagram-gis`的算法
要算这个值，先要找到：  
1 访问首页的时候，得到的`window._sharedData`，这个对象第一层的`rhx_gis`。貌似每个帐号这个值不变  
2 得到query_hash。从`<link rel="preload" href="/static/bundles/base/PostPageContainer.js/e653ec42d469.js" as="script" type="text/javascript" crossorigin="anonymous" />`这个源码中找到第三个`queryId`的值  
3 组合`variables`，包括`{ id: user.id, first: 12, after: page_info.end_cursor }`


从`<script type="text/javascript" src="/static/bundles/base/ConsumerCommons.js/fff8be960449.js" crossorigin="anonymous"></script>`这个js的源码中找到的。  
格式化源码。  
`getXHRSignature`方法的执行结果中就是`x-instagram-gis`的值。  
追踪代码，最后把几个关键方法挑出来，得到了最终算法：  
```javascript
const p = e => {
  var t, n = [];
  for (n[(e.length >> 2) - 1] = void 0, t = 0; t < n.length; t += 1)
    n[t] = 0;
  var r = 8 * e.length;
  for (t = 0; t < r; t += 8)
    n[t >> 5] |= (255 & e.charCodeAt(t / 8)) << t % 32;
  return n;
};

const i = (e, t) => {
  var n = (65535 & e) + (65535 & t);
  return (e >> 16) + (t >> 16) + (n >> 16) << 16 | 65535 & n;
};

const a = (e, t, n, r, o, a) => {
  let u, c;
  return i((u = i(i(t, e), i(r, a))) << (c = o) | u >>> 32 - c, n);
};

const u = (e, t, n, r, o, i, u) => {
  return a(t & n | ~t & r, e, t, o, i, u);
};

const c = (e, t, n, r, o, i, u) => {
  return a(t & r | n & ~r, e, t, o, i, u);
};

const s = (e, t, n, r, o, i, u) => {
  return a(t ^ n ^ r, e, t, o, i, u);
};

const l = (e, t, n, r, o, i, u) => {
  return a(n ^ (t | ~r), e, t, o, i, u);
};

const d = (e, t) => {
  var n, r, o, a, d;
  e[t >> 5] |= 128 << t % 32,
  e[14 + (t + 64 >>> 9 << 4)] = t;
  var f = 1732584193, p = -271733879, g = -1732584194, b = 271733878;
  for (n = 0; n < e.length; n += 16)
    r = f,
    o = p,
    a = g,
    d = b,
    p = l(p = l(p = l(p = l(p = s(p = s(p = s(p = s(p = c(p = c(p = c(p = c(p = u(p = u(p = u(p = u(p, g = u(g, b = u(b, f = u(f, p, g, b, e[n], 7, -680876936), p, g, e[n + 1], 12, -389564586), f, p, e[n + 2], 17, 606105819), b, f, e[n + 3], 22, -1044525330), g = u(g, b = u(b, f = u(f, p, g, b, e[n + 4], 7, -176418897), p, g, e[n + 5], 12, 1200080426), f, p, e[n + 6], 17, -1473231341), b, f, e[n + 7], 22, -45705983), g = u(g, b = u(b, f = u(f, p, g, b, e[n + 8], 7, 1770035416), p, g, e[n + 9], 12, -1958414417), f, p, e[n + 10], 17, -42063), b, f, e[n + 11], 22, -1990404162), g = u(g, b = u(b, f = u(f, p, g, b, e[n + 12], 7, 1804603682), p, g, e[n + 13], 12, -40341101), f, p, e[n + 14], 17, -1502002290), b, f, e[n + 15], 22, 1236535329), g = c(g, b = c(b, f = c(f, p, g, b, e[n + 1], 5, -165796510), p, g, e[n + 6], 9, -1069501632), f, p, e[n + 11], 14, 643717713), b, f, e[n], 20, -373897302), g = c(g, b = c(b, f = c(f, p, g, b, e[n + 5], 5, -701558691), p, g, e[n + 10], 9, 38016083), f, p, e[n + 15], 14, -660478335), b, f, e[n + 4], 20, -405537848), g = c(g, b = c(b, f = c(f, p, g, b, e[n + 9], 5, 568446438), p, g, e[n + 14], 9, -1019803690), f, p, e[n + 3], 14, -187363961), b, f, e[n + 8], 20, 1163531501), g = c(g, b = c(b, f = c(f, p, g, b, e[n + 13], 5, -1444681467), p, g, e[n + 2], 9, -51403784), f, p, e[n + 7], 14, 1735328473), b, f, e[n + 12], 20, -1926607734), g = s(g, b = s(b, f = s(f, p, g, b, e[n + 5], 4, -378558), p, g, e[n + 8], 11, -2022574463), f, p, e[n + 11], 16, 1839030562), b, f, e[n + 14], 23, -35309556), g = s(g, b = s(b, f = s(f, p, g, b, e[n + 1], 4, -1530992060), p, g, e[n + 4], 11, 1272893353), f, p, e[n + 7], 16, -155497632), b, f, e[n + 10], 23, -1094730640), g = s(g, b = s(b, f = s(f, p, g, b, e[n + 13], 4, 681279174), p, g, e[n], 11, -358537222), f, p, e[n + 3], 16, -722521979), b, f, e[n + 6], 23, 76029189), g = s(g, b = s(b, f = s(f, p, g, b, e[n + 9], 4, -640364487), p, g, e[n + 12], 11, -421815835), f, p, e[n + 15], 16, 530742520), b, f, e[n + 2], 23, -995338651), g = l(g, b = l(b, f = l(f, p, g, b, e[n], 6, -198630844), p, g, e[n + 7], 10, 1126891415), f, p, e[n + 14], 15, -1416354905), b, f, e[n + 5], 21, -57434055), g = l(g, b = l(b, f = l(f, p, g, b, e[n + 12], 6, 1700485571), p, g, e[n + 3], 10, -1894986606), f, p, e[n + 10], 15, -1051523), b, f, e[n + 1], 21, -2054922799), g = l(g, b = l(b, f = l(f, p, g, b, e[n + 8], 6, 1873313359), p, g, e[n + 15], 10, -30611744), f, p, e[n + 6], 15, -1560198380), b, f, e[n + 13], 21, 1309151649), g = l(g, b = l(b, f = l(f, p, g, b, e[n + 4], 6, -145523070), p, g, e[n + 11], 10, -1120210379), f, p, e[n + 2], 15, 718787259), b, f, e[n + 9], 21, -343485551),
    f = i(f, r),
    p = i(p, o),
    g = i(g, a),
    b = i(b, d);
  return [f, p, g, b];
};

const g = e => {
  var t, n, r = "";
  for (n = 0; n < e.length; n += 1) {
    t = e.charCodeAt(n),
    r += "0123456789abcdef".charAt(t >>> 4 & 15) + "0123456789abcdef".charAt(15 & t);
  }
  return r;
};

/**
 * 这个方法就是算法，调用上面的一堆方法
 * @param { String } e 这是个组合值，${query_hash}:${JSON.stringify(variables)}
 */
const m = e => {
  const esc = unescape(encodeURIComponent(e));
  const arr = d(p(esc), esc.length * 8);
  var t, n = "", r = 32 * arr.length;
  for (t = 0; t < r; t += 8) {
    n += String.fromCharCode(arr[t >> 5] >>> t % 32 & 255);
  }
  return g(n);
};
```