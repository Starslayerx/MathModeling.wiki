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



### 节点

-   可以是任意可区分的对象（hashable），比如数字，字符串，对象，图片等。

| 操作                         | 说明                                           |
| ---------------------------- | ---------------------------------------------- |
| G.add_node(1)                | 添加一个节点,也可以添加key来唯一区别一个点     |
| G.add_nodes_from()           | 从列表等中添加节点，或者从其他图中添加全部节点 |
| G.remove_node(1)             | 删除一个点                                     |
| G.remove_nodes_from([1,2,3]) | 删除列表中的点                                 |



### 边

| 操作                                              | 说明                                                     |
| ------------------------------------------------- | -------------------------------------------------------- |
| G.add_edge(1,2)                                   | 1，2之间有一条边。 #如果不存在点1，2，则会自动加入点集合 |
| G.add_edges_from([(1,2),(2,3)])                   | 从列表中添加边                                           |
| G.remove_edge(1,2)                                | 删除一条边                                               |
| G.remove_edges_from([(1,2),(2,3)])                | 删除列表中的边                                           |
| G.add_weighted_edges_from([(0,1,3.0), (1,2,7.5)]) | 添加带权边                                               |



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