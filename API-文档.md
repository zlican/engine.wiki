## 安装

### 开发
首先，克隆项目并下载依赖：

```bash
git clone https://github.com/zlican/engine.git
cd engine
go mod download
```

### 集成
#### 获取 zlican/engine 包:
在你的项目目录下，使用 go get 命令来获取 zlican/engine 包及其依赖：

```bash
go get github.com/zlican/engine
```

这会将 zlican/engine 下载到你的 GOPATH 或使用 Go Modules (如果你的项目使用了 Go Modules)。

#### 导入 zlican/engine 包:
在你的 Go 代码文件中，导入你需要的 zlican/engine 包。 例如，如果你要使用 Indexer 和 types 包，你需要添加以下导入语句：

```go
import (
    indexservice "github.com/zlican/engine/index_service"
    "github.com/zlican/engine/internal/kvdb"
    "github.com/zlican/engine/types"
    "log"
    "fmt"
)
```

## 快速开始

### 启动单机版本

```go
indexer := new(indexservice.Indexer)
err := indexer.Init(1000, kvdb.BADGER, "./data")
if err != nil {
    log.Fatalf("初始化索引器失败: %v", err)
}
defer indexer.Close()
```

### 启动分布式节点

```go
worker := new(indexservice.IndexServiceWorker)
err := worker.Init(1000, kvdb.BADGER, "./data", []string{"localhost:2379"}, 8081)
if err != nil {
    log.Fatalf("初始化分布式节点失败: %v", err)
}
```

## API 参考

### Indexer

#### `func (indexer *Indexer) Init(DocNumEstimate int, dbtype int, DataDir string) error` 初始化索引器。

#### `func (indexer *Indexer) Close() error` 关闭索引器。



#### `func (indexer *Indexer) AddDoc(doc types.Document) (int, error)` 添加文档到索引。



#### `func (indexer *Indexer) DeleteDoc(docId string) int` 从索引中删除文档。



#### `func (indexer *Indexer) LoadFormIndexFile() int` 从索引文件加载数据。



#### `func (indexer *Indexer) Search(q *types.TermQuery, onFlag uint64, offFlag uint64, orFlags []uint64) []*types.Document` 搜索文档。



### Sentinel

#### `func NewSentinel(etcdServers []string) *Sentinel` 创建一个新的 Sentinel 实例。



#### `func (s *Sentinel) GetGrpcConn(endpoint string) *grpc.ClientConn` 获取 gRPC 连接。



#### `func (sentinel *Sentinel) AddDoc(doc types.Document) (int, error)` 添加文档到索引。



#### `func (sentinel *Sentinel) DeleteDoc(docId string) int` 从索引中删除文档。



#### `func (sentinel *Sentinel) Search(query *types.TermQuery, onFlag uint64, offFlag uint64, orFlags []uint64) []*types.Document` 搜索文档。



### IndexServiceWorker

#### `func (service *IndexServiceWorker) Init(DocNumEstimate int, dbtype int, DataDir string, etcdServers []string, grpcPort int) error` 初始化分布式节点。



#### `func (service *IndexServiceWorker) LoadFormIndexFile() int` 从索引文件加载数据。



#### `func (service *IndexServiceWorker) Close() error` 关闭服务。



#### `func (service *IndexServiceWorker) AddDoc(ctx context.Context, doc *types.Document) (*AffectedCount, error)` 添加文档到索引。

 

#### `func (service *IndexServiceWorker) DeleteDoc(ctx context.Context, docId *DocID) (*AffectedCount, error)` 从索引中删除文档。



#### `func (service *IndexServiceWorker) Search(ctx context.Context, request *SearchRequest) (*SearchResult, error)` 搜索文档。



#### `func (service *IndexServiceWorker) StartGRPCServer() error` 启动 gRPC 服务器。



## 示例代码

### 添加文档

```go
doc := types.Document{
    Id: "1",
    Keywords: []*types.Keyword{{Field: "title", Word: "golang"}},
    BitsFeature: 1,
}
affected, err := indexer.AddDoc(doc)
if err != nil {
    log.Fatalf("添加文档失败: %v", err)
}
fmt.Printf("成功添加 %d 个文档\n", affected)
```

### 搜索文档

```go
query := types.Be("golang").And(types.Be("database"))
results := indexer.Search(query, 0, 0, nil)
for _, doc := range results {
    fmt.Printf("找到文档: %v\n", doc)
}
```

## 注意事项

- 确保在使用前正确初始化索引器或分布式节点。
- 添加文档时，文档 ID 不能为空。
- 搜索功能支持复杂的逻辑组合查询，请根据需求构建查询条件。

