## C语言

### 指针

####  指针的详解与应用

|     数据类型     | 字节  | 指向该数据类型的指针 | 字节  |
| :--------------: | :---: | :------------------: | :---: |
| (unsigned) char  | 1字节 |  (unsigned) char *   | x字节 |
| (unsigned) short | 2字节 |  (unsigned) short *  | x字节 |
|  (unsigned) int  | 4字节 |   (unsigned) int *   | x字节 |
| (unsigned) long  | 4字节 |  (unsigned) long *   | x字节 |
|      float       | 4字节 |       float *        | x字节 |
|      double      | 8字节 |       double *       | x字节 |

​                               16位系统 : x=2,  32位系统 :  x=4,    64位系统 : x=8

#### 指针的操作

```c
若已定义:
   int a;                 //定义一个int型的数据
   int *p;                //定义一个指向int型数据的指针
   则对指针p有如下操作方式 :
```

| 操作方式 |    举例    |           解释            |
| :------: | :--------: | :-----------------------: |
|  取地址  |   p=&a;    |  将数据a的首地址赋值给p   |
|  取内容  |     *p     |  取出指针指向的数据单元   |
|    加    | P++;p=p+x; | 使指针向下移动x个数据宽度 |
|    减    | p--;p=p-x; | 使指针向上移动x个数据宽度 |

代码: 
```c
int main(void)
{
	char a = 0x66;       //定义一个char型的数据
	char *p;             //定义一个char型数据的指针 
	
	p=&a;                //将数据a的首地址赋值给p  p内存储a的地址,即62fe47
	printf("%x\n",a);
	printf("%x\n",p);
	printf("%x\n",*p);   //输出p所存储地址的内容,即数据a

	return 0;
}
```

输出结果:
```text
a = 0x66;   p = 62fe47;    *p = 0x66;
```

#### 数组与指针

      数组是一些相同数据类型的变量组成的集合,其数组名即**为指向该数据类型的指针**。数组的定义等效于申请内存、定义指针和初始化。
      即**数组相当于指针**。

> 例如 ：   char c []={0x33, 0x34, 0x35};
> 等效于： 申请内存
>               定义 char *c = 0x4000；
>              初始化数组数据

> 利用下标引用数组数据也等效于指针取内容
> 例如：           c[0]; 等效于    *c
>                     c[1]; 等效于    *(c+1);
>                     c[2]; 等效于    *(c+2);

代码:
```c
int main(void)
{
	char a[] = {0x33,0x34,0x35};   //定义一个char型的数据
	char *p;                       //定义一个char型数据的指针
	
	p=a;                //将数据a的首地址赋值给p  p内存储a的地址,即62fe47
	printf("a[0]=%x\n",a[0]);
	printf("a[1]=%x\n",a[1]);
	printf("a[1]=%x\n",a[2]); 

	printf("*p=%x\n",*p);
	printf("*(p+1)=%x\n",*(p+1);
	printf("*(p+2)=%x\n",*(p+2); 
	
	return 0;
}
```

输出结果:
```text
a[0]=33；  a[1]=34；     a[2]=35；
*p = 33； *(p+1) = 34； *(p+2) = 35
```

#### 指针的应用
#####  传递参数
>* 使用指针传递大容量的参数，主函数和子函数使用的是同一套数据，避免了参数传递过程中的数据复制，提高了运行效率，减少了内存占用。

```c
int FindMax(const int *array,int Count)
{
	int i;
	int max = array[0];
	for(i=1;i<Count;i++)
	{
		if(array[i]>max)
        {
            max=array[i];
        } 
	}
    return max;
}

int main(void)
{
    int a[] = {1,2,3,5,4,5}
    int Max;
    Max=FindMax(a,6)
    printf("Max=&d\n',Max);
           
    return 0;
}
```

> 指针array中存放的是数组的首地址
> array[0]，取出偏移量为0的数据，即是取出地址中首个数据

主函数与子函数共用一个数组，子函数通过指针间接访问主函数数据

const写入指针，表示只能读，不能写。  强行改变编译会报错。



>*  使用指针传递输出参数，利用主函数和子函数使用同一套数据的特性，实现数据的返回，可实现多返回值函数的设计

```c
void FindMaxAndCount(int *max,int *count,const int *array,int length)
{
	int i;
	*max = array[0];          //*max相当于数据Max； 给指针max中存储的地址所指向的数据赋值
    *count=1;
	for(i=1;i<length;i++)
	{ 
		if(array[i]>*max)
        {
            *max=array[i];
            *count=1;
        } 
    else if (arrya[i] == *max)
    	{
        	(*count)++;
    	}
	}    
}

int main(void)
{
    int a[] = {13,2,3,5,4,30}          //定义一个数组
    int Max;                           //定义一个int型变量
    int Count;                         
    
   	FindMaxAndCount(&Max,&Count,a,6)   //将Max和Count的地址传给指针*max和*count
                                       //此时指针*max和*count中存放的是Max和count的地址
    printf("Max=&d\n',Max);
    printf("Count=&d\n',Count);
           
    return 0;
}
```

**可以在子函数中修改值，并可以实现多数值返回。**

#### 传递返回值

>* 将模块内的公有部分返回，让主函数只有模块的“句柄”，便于程序对指定对象的操作 。

```c
int Time[]={23,59,55};
int *GetTime(void)
{
    return Time;
}

int main(void)
{
    int *pt;
    pt=GetTime();
    
    printf("pt[0]=%d\n",pt[0]);
    printf("pt[1]=%d\n",pt[1]);
    printf("pt[2]=%d\n",pt[2]);    
}
```

结果：
```c
pt[0] = 23;    pt[1] = 59; pt[2] = 55;
```

##### 直接访问物理地址下的数据

### 结构体

关键字：struct
用途：数据打包，不同类型变量的集合
定义结构体变量：

```c
struct{char x; int y; float z;}  StructName;
```

因为结构体变量类型较长，所以通常用typedef更改变量类型名
引用结构体成员：

```c
	 StructName.x = 'A';
	 StructName.y = 66;
	 StructName.z = 1.23;
或	pStructName.x-> 'A';    //pStructName为结构体的地址
	 pStructName.y-> 66;
	 pStructName.z-> 1.23;
```



```c
typedef struct {
    char x;
    int y; 
    float z;
} StructName_t;
//struct包括花括号内的是一个结构体的数据类型，将结构体换了个名字：叫StructName_t
int main(void)
{
    int a;
    int b[5];
    StructName_t c;//StructName_t为结构体的数据类型，c为结构体变量的名字
    //定义一个结构体变量，名字叫c，其中包含了char型的x，int型的y和float型的z三个子项
    //结构体变量的引用：
    //格式：结构体名称+.+结构体子项的名称
    c.x = 'A';
    c.y = 66;
    c.z = 1.23;
}
```