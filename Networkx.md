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

- 普通绘图
  ```python
  nx.draw()
  ```