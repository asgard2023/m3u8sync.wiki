示例：http://localhost:9290/downup/addNginxList?path=xxx&format=xxx&syncType=xxxx
请求类型：post
注意：最好让此接口一次性完成，它不下载，但会根据nginx的目录列表产生任务队列，理论上不会太慢。
参数：
- path 可为空，为空表示从yml配置的url开始同步，不为空表示从url+/+path开始同步
- syncType=m3u8/file，默认m3u8，在子目录查找所有m3u8文件，然后加入下载队列，syncType=file，则类拟rsync可递归同步目录下所有子目录以及子文件（含非m3u8）
- format 可选(为空时取yml配置的downup.format)，如果url为空，则会根据format与yml配置的dowup.nginx-url动态生成m3u8的url
- callback(baseUrl,paramUrl) 可选，如果为空则用ymal的callback配置，用于下载完成后回调对应接口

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


## 需要nginx开启文件目录显示功能

```
autoindex on;
#打开目录浏览功能
autoindex_exact_size off;
#默认为on，显示出文件的确切大小，单位是bytes
#显示出文件的大概大小，单位是kB或者MB或者GB
autoindex_localtime on;
#默认为off，显示的文件时间为GMT时间。
#改为on后，显示的文件时间为文件的服务器时间
add_header Cache-Control no-store;
#让浏览器不保存临时文件
```
