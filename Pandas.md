[![green-pi](https://img.shields.io/badge/Rendered%20with-Green%20Pi-00d571?style=flat-square)](https://github.com/nschloe/green-pi?activate&inlineMath=$)  
Pandas(panel data)基于Numpy,其主要数据类型为Series和DataFrame，分别为一维和二维数据表，还有Panel类型，用于三维甚至更高维的数据，但很少使用。
![pandas_dataframe](https://github.com/Starslayerx/MathModeling/blob/master/resources/pandas_data.png)
```python
import pandas as pd
```
------------
### Pandas基本数据类型
- **Series**  
Series是一维的数组型对象，内部嵌套了一个一维的ndarry类型，并含有数据标签index。 分别可以通过`values`和`index`属性来获取数据值和标签.  
此外还有`deype`属性表示数据类型，Series.index和Series本身都有有`name`属性表示其名称  
&emsp; ![Series](https://github.com/Starslayerx/MathModeling/blob/master/resources/series.svg)  
*(交互式环境下索引在左，值在右)* 
$ \\ $  
Series可以执行numpy中的数组运算，运算会作用在values即其内嵌的ndarray上。
**生存Series序列**主要有以下几种方法:
1. 使用一维ndarray生成Series
   ```python
   # index默认从0开始，也可以自行指定
   pd.Series(np.arange(5), index=['a', 'b', 'c', 'd', 'e'])
   ```
2. 使用列表或元组构建
   ```python
   pd.Series([1,2,3,...])
   pd.Series((4,5,6,...))
   ```
3. 使用字典构建  
   $$ 键 \rightarrow index \\ 值 \rightarrow values $$
   ```python
   pd.Series({},index=...)
   ```
> 若修改index后，多出的index对应的值为NaN，缺少的index及其对应的值会消失
4. 使用DataFrame类型中的某一列构建  
   将DataFrame中的一列提取出来就是一个Series类型。`frame[column]`这样取后原来的column列索引就是获得的Series的name，原来的index也就是之后Series的index。   

若要*检查Series的缺失值*，可以使用`isnull()`和`notnull()`函数，返回一个对应的布尔数组型的Series

--------------
- **DataFrame**  
DataFrame为二维数据，行和列分别有索引'index'和'columns'，他们都有`name`属性，但不同于Series其本身并没有`name`属性。DataFrame也有`dtype`属性，`values`为一个二维的ndarray类型。
   ```python
   pd.DataFrame(data=2d_array, index=[行索引], columns=[列索引], dtype='...')
   ```
   ![DataFrame](https://github.com/Starslayerx/MathModeling/blob/master/resources/dataframe.svg)
