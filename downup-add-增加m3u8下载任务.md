示例：http://localhost:9290/downup/add?roomId=xxx&format=xxx&m3u8Url=xxxx
请求类型：post
参数：
- roomId 必填，房间
- url 可选
- format 可选(为空时取yml配置的downup.format)，如果url为空，则会根据format与yml配置的dowup.nginx-url动态生成url
- callback(baseUrl,paramUrl) 可选，如果为空则用ymal的callback配置，用于下载完成后回调对应接口
## m3u8Url下载地生成示例
```
downup:
  #格式
  format: '{roomId}/{roomId}.m3u8'
  nginx-url: http://175.178.252.112:81/m3u8/live/
```
- 示例1，参数如下：   
    roomId=12344678   
 则下载的m3u8Url=http://175.178.252.112:81/m3u8/live/12344678/12344678.m3u8
- 示例2，参数如下： 
```    downup.nginx-url=http://175.178.252.112:81/m3u8/live/ 
    format={roomId}/index.m3u8  
    roomId=wukong
```   
 则下载的m3u8Url=http://175.178.252.112:81/m3u8/live/wukong/index.m3u8

## 下载完成后可回调地址：
例如：
```
callback:
  baseUrl: http://localhost:9291
  paramUrl: m3u8Sync/callback/{roomId}
  open: true
```
- 回调接口产生格式：callbackUrl=baseUrl+paramUrl.replace({roomId},roomId)
- 如果roomId=12344678，则回调的接口地址为：callbackUrl=http://localhost:9291/m3u8Sync/callback/12344678
- 如果开启回调，则收到回调接口的返回ok，才算成功，否则视为下载异常，加入异常队列，以便于下次重试。

 
