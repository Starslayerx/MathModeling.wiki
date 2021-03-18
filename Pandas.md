[![green-pi](https://img.shields.io/badge/Rendered%20with-Green%20Pi-00d571?style=flat-square)](https://github.com/nschloe/green-pi?activate&inlineMath=$)  
Pandas(panel data)基于Numpy,其主要数据类型为Series和DataFrame，分别为一维和二维数据表，还有Panel类型，用于三维甚至更高维的数据，但很少使用。
```python
import pandas as pd
```
------------
### Pandas基本数据类型
- Series  
Series是一维的数组型对象，内部嵌套了一个一维的ndarry类型，并含有数据标签index。 分别可以通过`values`和`index`属性来获取数据值和标签.  
此外还有`deype`属性表示数据类型，Series.index和Series本身都有有`name`属性表示其名称  
&emsp; ![Series](https://github.com/Starslayerx/MathModeling/blob/master/resources/series.svg)  
*(交互式环境下索引在左，值在右)* 
$ \\ $  
Series可以执行numpy中的数组运算，运算会作用在values即其内嵌的ndarray上。
