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