这里假定启动的dumplings server 端口号为7001

发送POST localhost:7001/theraConfig 请求，可以设置和thera IDE相关的工程配置。

`curl -vX POST http://localhost:7001/theraConfig -d @theraConfig.json -H "Content-Type: application/json"`

```
{
  "message" : "theraConfig",
  "data" : {
    "main": "${workspaceRoot}/page.we",
    "transformPath": "${workspaceRoot}/transform",
    "mock" : [
      {
        "api" : "mtop.tmall.search.searchproduct", // MTOP API
        "file" : "\/Users\/guomiaoyou\/.oreo\/mockData.json", // 存放mock数据的文件
        "path" : "data.data.cmAboveResult.modules" // mock数据挂载的API路径节点。注意前面的data是必带的
      }
      ]
    }
  }
```

字段 | 可选 | 含义
   ---- | --- | ---
message | 必填 | 值为'theraConfig'
data.main | 必填 | thera主入口文件 (.we/.vue)
data.transformPath | 可选 | transform 产出文件保存路径。若不设置，则默认保存在主入口文件同级目录下
data.mock | 可选 | mock配置


