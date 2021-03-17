[![green-pi](https://img.shields.io/badge/Rendered%20with-Green%20Pi-00d571?style=flat-square)](https://github.com/nschloe/green-pi?activate&inlineMath=$)  
Numpy的基本对象有ndarray多维数组类型(n-dimensional array object)和ufunc通用函数类型(universal function object).
- ndarray即多维数组，是一个灵活快捷的python容器
- ufunc则是对数组进行处理的通用函数，此外numpy也有许多内置的通用函数类型
```python
import numpy as np
```

-----------------------
## 数组
### 创建数组
| 函数 | 描述 |
| :----- | :------ |
| array | 将列表、元祖等类型转化为ndarray类型 |
| asarray | 同array，但若传如数据为ndarray则不会复制内存 |
| arange | (start, end, step)同python的range，不含end |
| ones | 根据**给定数据**大小，生成全1数组 |
| ones_like | 根据所给的**数组**大小，生成全1数组 |
| zeros | 全0数组 |
| zeros_like |  |
| empty | 未初始化数组 |
| empty_like |  |
| full | 生成**指定数值**的数组 |
| full_like |  |
| eye | (a, b) 生成a x b大小特征矩阵 |
| identity | (a) 生成 a x a 大小特征矩阵 |
| linspace | (a, b, n) 从a到b平均产生n个数,含n |
| mgrid[a: b: nj] | 同上，使用复数j生成数组 |

### 属性
ndarray对象和python列表不同点在于，ndarray中的对象必须都是同总类型的，而list不一定
| 属性 | 说明 |
| :------ | :------- |
| ndim | 维度 |
| shape | (m, n) 行列 |
| size | 元素总数 |
| dtype | 数据类型 |
| itemsize | 每个元素字节数 |

### 索引
| 索引方式 | 说明 | 例子 |
| :------ | :--- | :--- |
| 普通索引 | 使用下表及切片访问元素 | a[1,2], a[[2,3], 1:3] |
| 布尔索引 | 使用和数组size相同的布尔数组 | a[~isnan(a)] |
| 神奇索引 | 将下表替换为列表访问: a[ [行], [列] ] | a[ [1:3], [4, 5] ] |

### 数组变形
| 函数 | 说明 |
| :--- | :--- |
| delete | (a, n, axis=0/1) 删除数组a的第n行/列 |
| append | (a, [...], axis=0/1) 增加行或列 行列的写法: [行,这,样,写] [列],[这],[样],[写] |
| reshape | 返回相应形状视图 |
| reisze | 改变数组形状 |
| c_ | c_[a,b] 构造分块数组[a,b] |
| r_ | r_[a,b] 构造分块数组 $[^a_b]$ |
| ravel | 返回水平展开数组视图 |
| flatten | $\uparrow$ 但会重新分配空间 |
| hstack | ((a,b))横向结合数组a b |
| vstack | ((a,b))纵向结合数组a b |
| concatenate | $\uparrow$ ((a,b),axis=0/1) |
| dstack | ((a,b))深度组合a b |
| hsplit | 横向分割 |
| vsplit | 纵向分割 |
| split | $\uparrow$ ((a,b),axis=0/1) |
| dsplit | (a,n)深度分割数组 |
| tolist | 将数组转化为python列表 |
| a.T | 将数组a转置 |
| transpose() | 转轴 |
| swapaxes() | 换轴 |

### 数组运算

- 一元通用函数  

| 一元通用函数 | 说明 |
| :--------- | :---- |
| abs fabs | 整数 浮点数的绝对值 |
| sqrt | $\sqrt{}$ |
| square | $^2$ 平方 |
| exp | $e^x$ |
| log log10 log2 log1p | $ln\ lg\ log_2\ log_{(1+x)}$ |
| sign | 计算符号值1(正数) 0(0) -1(复数) |
| ceil | 最高整数值 |
| floor | 最小整数值 |
| rint | 保留整数 |
| modf(a/b) | [0:小数部分, 1:整数部分] |
| isnan | 是否为nan |
| isfinite isinf | 是否有限 是否无限 |
| cos cosh sin sinh tan tanh | 三角函数 |
| arccos arcsin arctan arccosh arcsinh arctanh | 反三角函数 |
| logical_not | ~ 按位取反 |

- 二元通用函数

| 函数 | 说明 | 
| :--- | :--- |
| add | + |
| substract | - |
| divede floor_divide | / //(整除) |
| power | $a^b$ |
| maximum fmax | 取最大值 fmax忽略Nan |
| minimum fmin | 取最小值 fmin忽略Nan |
| mod | 取余数 |
| copysign | 将第二个数组符号给第一个数组 |
| greater greater_equal less less_equal equal not_equal logical_and logical_or logical_xor | > >= < <= == != & \| ^ 用符号也可以 |
| **逻辑操作** | |
| where(bool表达式, a, b) | 根据布尔(数组)选择ab中的元素 |
| meshgrid() | 两个坐标轴上的点在平面上画网格 |

使用meshgrid()绘制网格
```python
import  matplotlib.pyplot as plt  
import numpy as np   
points = np.arange(-5, 5, 0.01)  
xs, ys = np.meshgrid(points, points)  
z = np.sqrt(xs ** 2, ys ** 2)  
plt.imshow(z, cmap=plt.cm.gray)  
plt.colorbar()  
plt.title('Image plot of $\sqrt{x^2+y^2}$')  
```
![$\sqrt{x^2+y^2}$](https://github.com/Starslayerx/MathModeling/blob/master/resources/figurexy.png)

- 数学统计方法
| 方法 | 描述 |
| sum | 元素和 (可选 axis=0/1) |
| std var | 标准差 方差(axis可选) |
| max min | 最大最小值(axis) |
| argmax argmin | 最大最小值的位置(axis) |
| cumsum | 从0开始累和(axis) |
| cumpord | 从1开始累乘(axis) |

- 布尔数组方法
| 方法 | 描述 |
| :--- | :--- |
| all | 是否都是True |
