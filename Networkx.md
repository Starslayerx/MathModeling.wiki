[![green-pi](https://img.shields.io/badge/Rendered%20with-Green%20Pi-00d571?style=flat-square)](https://github.com/nschloe/green-pi?activate&inlineMath=$)  
![networkx](https://networkx.org/_static/networkx_logo.svg)  
使用 NetworkX，您可以以标准和非标准数据格式加载和存储网络，生成多种类型的随机和经典网络，分析网络结构，构建网络模型，设计新的网络算法，绘制网络等等。  

```python
import networkx as nx
```

### 建图
-   无向图
    ```python
    G = nx.Graph()
    G = nx.Graph(A) # 使用邻接矩阵A创建图G
    ```

-   有向图
    ```python
    D = nx.DiGraph()
    D = nx.DiGraph(A) # 使用邻接矩阵A创建图D
    ```

-   可重复边的的无向图
    ```python
    M = nx.MultiGraph()
    ```

- 可重复边的有向图
  ```python
  M = MultiDigraph()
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


### 节点
- 添加节点
  ```python
  G.add_node('Alice')
  ```

- 通过字典或列表，添加多个节点
  ```python
  positions = dict(Albang = (-74, 43),
                   Boston = (-71, 42),
                   NYC = (-74, 41),
                   Philly = (-75, 40))
  G = nx.Graph()
  G.add_nodes_from(positions)
  ```

### 边
- 添加边
  ```python
  G.add_edge('Alice', 'Bob')
  ```

- 通过字典或列表，添加多条边
  ```python
  
  drive_times  = {('Albany', 'Boston'): 3,
                  ('Albany', 'NYC'): 4,
                  ('Boston', 'NYC'): 4,
                  ('NYC', 'Philly'): 2}
  G.add_edges_from(drive_times)
  ```

### 绘图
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

- 绘图样式  
  绘图函数有pos参数，可以使用字典自行规定每个节点的坐标，或者使用预制的[layout](https://networkx.org/documentation/latest/reference/drawing.html?highlight=layout#module-networkx.drawing.layout)  


### 图的概念
| 术语 | 概念 |
| :-: | :-: |
| 连通图 | 任意两个点都是连通的 |
| 完全图 | 任意两个点都相邻 |

#### 连通图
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

- 连通图(每两个节点都有路径相连)  
  该函数接受一个图和一个起始节点start，从起始节点开始，返回可以到达的节点集
  ```python
  def reachable_nodes(G, start):
    seen = set()
    stack = [start]
    while stack:
        node = stack.pop()
        if node not in seen:
            seen.add(node)
            stack.extend(G.neighbors(node))
    return seen
  ```
  该函数判断图G是否连通
  ```python
  def is_connected(G):
    start = next(iter(G))
    reachable = reachable_nodes(G, start)
    return len(reachable) == len(G)
  ```

#### ER图
ER图有两个特点，n为节点数目，p为两个节点间存在一条边的概率  
- 下面的生成器枚举了所有的边，并选择哪些便应该添加到图中
  ```python
   def flip(p):
       return np.random.random() < p; # 返回0-1随机分布数字

   def random_pairs(nodes, p):
       for edge in all_pairs(nodes):
           if flip(p):
               yield edge
  ```
- 生成并返回ER图  
  ```python
  def make_random_graph(n, p):
      G = nx.Graph()
      nodes = range(n)
      G.add_nodes_from(nodes)
      G.add_edges_from(random_pairs(nodes, p))
      return G
  ```

- 多次跌代计算图的连通率
  ```python
  def prob_connected(n, p, iters=100):
      tf = [is_connected(make_random_graph(n, p))
            for i in range(iters)]
      return np.mean(tf)
  ```
  
### 算法
#### 最短路径
1. 求两个节点之间的最短路径
  ```python
  nx.shortest_path(G, source=None, target=None, weight=None, method='dijkstra')
  ```
  - weight: (weight/distance/cost)
  - method: 采用算法(‘dijkstra’, ‘bellman-ford’)
  > 返回值：最短路径节点组成的列表或字典  
  > - 如果只传入source开始节点，返回由目标节点为key的最短路径集合(只传入target目标节点同理)  
  > - 如果两个节点都没传入，则返回一个*嵌套字典*{开始节点:{结束节点:[路径]}}  

2. 求两个节点之间的全部最短路径
  ```python
  nx.all_shortest_paths(G, source, target, weight=None, method='dijkstra')
  ```
  > 返回值：返回一个含有所有最短路径的生成器  
  > - 使用方法: print( p for p in nx.all_shortest_paths(G, source, target, weight=None, method='dijkstra') )  

3. 计算最短路径长度
  ```python
   nx.shortest_path_length(G, source=None, target=None, weight=None, method='dijkstra')
  ```
  > 返回值：
  > - 若只指定了source和target中的一个，则返回字典类型(同上)  
  > - 若两个值都未指定，则返回一个迭代器(source, dictionary)
  > - 使用方法: p = dict( nx.shortest_path_length(G, source=None, target=None, weight='weight', method='dijkstra') )

4. 平均最短路径长度
  ```python
  nx.average_shortest_path_length(G, weight=None, method=None)
  ```
  ![average_shortest_path](https://github.com/Starslayerx/MathModeling/blob/master/resources/average_shortest_path.png)

5. 判断两节点之间是否存在通路
  ```pythob
  nx.has_path(G, source, target)
  ```
  > 返回布尔值