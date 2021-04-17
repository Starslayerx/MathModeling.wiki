[![green-pi](https://img.shields.io/badge/Rendered%20with-Green%20Pi-00d571?style=flat-square)](https://github.com/nschloe/green-pi?activate&inlineMath=$)  
![networkx](https://networkx.org/_static/networkx_logo.svg)  
使用 NetworkX，您可以以标准和非标准数据格式加载和存储网络，生成多种类型的随机和经典网络，分析网络结构，构建网络模型，设计新的网络算法，绘制网络等等。  

```python
import networkx as nx
```

### 建图

-   无向图
    ```python
    G=nx.Graph()
    ```

-   有向图
    ```python
    D=nx.DiGraph()
    ```

-   可重复边的
    ```python
    M=nx.MultiGraph()
    ```
### 属性
- 图的节点
  ```python
  list(G.nodes())
  ```
- 图的边
  ```python
  list(G.edges())
  ```

- 节点的相邻节点  
  ```python
  [n for n in G.neighbors(node)]
  ```

### 添加边和节点
- 添加节点
  ```python
  G.add_node('Alice')
  ```

- 添加边
  ```python
  G.add_edge('Alice', 'Bob')
  ```

- 通过字典添加节点
  ```python
  positions = dict(Albang = (-74, 43),
                   Boston = (-71, 42),
                   NYC = (-74, 41),
                   Philly = (-75, 40))
  G = nx.Graph()
  G.add_nodes_from(positions)
  ```

- 通过字典添加边
  ```python
  drive_times  = {('Albany', 'Boston'): 3,
                  ('Albany', 'NYC'): 4,
                  ('Boston', 'NYC'): 4,
                  ('NYC', 'Philly'): 2}
  G.add_edges_from(drive_times)
  ```

### 绘图功能
- 将节点排列成一个圆圈，并将他们与边连接起来
  ```python
  nx.draw_circular(G, node_color='b', node_size=2000, with_labels=True)
  ```

- 以位置字典作为第二个参数排列绘图
  ```python
  nx.draw(G, positions, node_shape='s', node_size=2500, with_labels=True)
  ```

- 给边添加标签
  ```python
  nx.draw_networkx_edge_labels(G, positions, edge_labels=drive_times)
  ```

### 生成图
- 随机图  
  当图的节点联通率为`p > p*=(ln n)/n`时，图很有可能为连通的，在p*位置，图的连通率会发生突变

- 构造完全图(每两个节点之间相互相连)  
  ```python
  def all_pairs(nodes):
    for i, u in enumerate(nodes):
        for j, v in enumerate(nodes):
            if i>j:
                yield u,v
                
  def make_complete_graph(n):
    G = nx.Graph()
    nodes = range(n)
    G.add_nodes_from(nodes)
    G.add_edges_from(all_pairs(nodes))
    return G
  ```

- 连通图(没两个节点都有路径相连)  
  该函数接受一个图和一个起始节点start，从起始节点开始，返回可以到达的节点集
  ```python
  def reachable_nodes(G, start):
    seen = set()
    stack = [start]
    while stack:
        node = stack.pop()
        if node not in seen:
            seen.add(node)
            stack.extend(G.neighbots(node))
    return seen
  ```
  