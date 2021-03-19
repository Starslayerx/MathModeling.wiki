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
    
    

### 图

| [`degree`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.degree.html#networkx.classes.function.degree) （g） [, nbunch, weight] ） | 返回单个节点或多个节点的度数视图。        |
| ------------------------------------------------------------ | ----------------------------------------- |
| [`degree_histogram`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.degree_histogram.html#networkx.classes.function.degree_histogram) （g） | 返回每个度值的频率列表。                  |
| [`density`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.density.html#networkx.classes.function.density) （g） | 返回图表的密度。                          |
| [`info`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.info.html#networkx.classes.function.info) （g） [, n] ） | 返回图G或单个节点n的信息摘要。            |
| [`create_empty_copy`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.create_empty_copy.html#networkx.classes.function.create_empty_copy) （g） [, with_data] ） | 返回图形G的副本，并删除所有边。           |
| [`is_directed`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.is_directed.html#networkx.classes.function.is_directed) （g） | 如果图是定向的，则返回true。              |
| [`to_directed`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.to_directed.html#networkx.classes.function.to_directed) [（图）] | 返回图形的定向视图 `graph` .              |
| [`to_undirected`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.to_undirected.html#networkx.classes.function.to_undirected) [（图）] | 返回图表的无向视图 `graph` .              |
| [`is_empty`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.is_empty.html#networkx.classes.function.is_empty) （g） | 返回true `G` 没有边。                     |
| [`add_star`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.add_star.html#networkx.classes.function.add_star) \（g u to u add u to ，nodes u for u star ， * * 阿特克） | 在图G中添加一个星，在图G中添加一个星。    |
| [`add_path`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.add_path.html#networkx.classes.function.add_path) \（g u to u add u to ，nodes u for u path ， * * 阿特克） | 将路径添加到图g_to_add_to。               |
| [`add_cycle`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.add_cycle.html#networkx.classes.function.add_cycle) \（g u to u add u to ，nodes u for u cycle ， * * 阿特克） | 将循环添加到图g_to_add_to。               |
| [`subgraph`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.subgraph.html#networkx.classes.function.subgraph) \（G ，N启动） | 返回在nbunch中的节点上诱导的子图。        |
| [`subgraph_view`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.subgraph_view.html#networkx.classes.function.subgraph_view) （g） [, filter_node, filter_edge] ） | 观 `G` 对节点和边应用筛选器。             |
| [`induced_subgraph`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.induced_subgraph.html#networkx.classes.function.induced_subgraph) \（G ，N启动） | 返回的子图视图 `G` 仅在nbunch中显示节点。 |
| [`restricted_view`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.restricted_view.html#networkx.classes.function.restricted_view) \（G，节点，边） | 返回的视图 `G` 具有隐藏的节点和边。       |
| [`reverse_view`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.reverse_view.html#networkx.classes.function.reverse_view) （g） | 观 `G` 边缘方向相反                       |
| [`edge_subgraph`](https://www.osgeo.cn/networkx/reference/generated/networkx.classes.function.edge_subgraph.html#networkx.classes.function.edge_subgraph) （g，边） | 返回由指定边诱导的子图的视图。            |





### 节点

-   可以是任意可区分的对象（hashable），比如数字，字符串，对象，图片等。

| 操作                         | 说明                                           |
| ---------------------------- | ---------------------------------------------- |
| G.add_node(1)                | 添加一个节点,也可以添加key来唯一区别一个点     |
| G.add_nodes_from()           | 从列表等中添加节点，或者从其他图中添加全部节点 |
| G.remove_node(1)             | 删除一个点                                     |
| G.remove_nodes_from([1,2,3]) | 删除列表中的点                                 |


| 函数                              | 说明                         |
| --------------------------------- | ---------------------------- |
| nx.nodes（g）                     | 返回图形节点上的迭代器。     |
| nxnumber_of_nodes（g）            | 返回图表中的节点数。         |
| nx.neighbors（g，n）              | 返回连接到节点n的节点列表。  |
| nx.all_neighbors （g，n）         | 返回图中节点的所有邻居。     |
| nx.non_neighbors （g，n）         | 返回图中节点的非邻居。       |
| nx.common_neighbors [（g，u，v）] | 返回图中两个节点的公共邻居。 |

### 边

| 操作                                              | 说明                                                     |
| ------------------------------------------------- | -------------------------------------------------------- |
| G.add_edge(1,2)                                   | 1，2之间有一条边。 #如果不存在点1，2，则会自动加入点集合 |
| G.add_edges_from([(1,2),(2,3)])                   | 从列表中添加边                                           |
| G.remove_edge(1,2)                                | 删除一条边                                               |
| G.remove_edges_from([(1,2),(2,3)])                | 删除列表中的边                                           |
| G.add_weighted_edges_from([(0,1,3.0), (1,2,7.5)]) | 添加带权边                                               |
| nx.add_path(G, [0, 1, 2, 3])                      | 添加一条0-1-2-3的边（无向）0->1->2->3->4(有向)           |
| nx.add_path(G, [10, 11, 12], *weight*=7)          | 如上，但为每条边添加相同的属性                           |



| 操作 | 说明 |
| ------------------------------------------------------------ | -------------------------------------- |
| nx.edges （g） [, nbunch] ） | 返回与nbunch中的节点关联的边的边视图。 |
| nx.number_of_edges （g） | 返回图表中的边数。                     |
| nx.density （g） | 返回图表的密度。                       |
| nx.non_edges [（图）] | 返回图形中不存在的边。                 |



### 路径

| 操作 | 说明             |
| ------------------------------------------------------------ | ---------------------------------- |
| path_weight \（G,<path: list>，权重） | 返回与指定路径和权重相关联的总成本 |
| is_path \（G,<path: list>） | 返回指定路径是否存在 |





### 访问

| 操作                                   | 说明                            |
| -------------------------------------- | ------------------------------- |
| node_list = G.nodes()                  | 返回节点列表                    |
| edge_list = G.edges()                  | 返回边列表                      |
| node = G['key']                        | 根据key返回点所有与其有关的点   |
| edge = G['first_node'] ['second_node'] | 同样的方法，返回两个key之间的边 |



### 属性

| 操作                                                        | 说明                                       |
| ----------------------------------------------------------- | ------------------------------------------ |
| G.add_node(1,time='5pm’)                                    | 给节点添加 'time'的属性                    |
| G.add_nodes_from([1,2,3],time='5pm')                        | 批量添加节点的属性                         |
| G.add_nodes_from([(3,{'time':'5pm'}), (4,{'time':'4pm'})])  | 批量添加属性不同的节点                     |
| G.add_edge(1,2,time='3am')                                  | 给边添加属性                               |
| G.add_edges_from([(1,2,{'time'='5pm'}),(2,3,{'time'=3am})]) | 批量给边添加不同属性                       |
| G.add_edges_from([(3, 4), (4, 5)], color='red')             | 批量给边添加相同属性                       |
| nx.get_edge_attributes(G,'time’)                            | 返回得到以元组为key,time属性为值的一个字典 |

-   特殊属性  `weight`  应该是数字，因为它被需要加权边缘的算法使用。
