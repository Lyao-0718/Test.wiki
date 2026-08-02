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

## 硬件介绍

### 一、光敏电阻传感器：
遮住光线时，输出指示灯灭，代表输出高电平；松手时，输出指示灯亮，代表输出低电平
### 二、对射式红外传感器
DO数字输出端：当挡光片遮挡后，DO会输出电平跳变，触发中断
### 三、旋转编码器
有A\B\C三相
当正转时，B相输出的波形相对于A相输出的波形滞后90度；当正转时，B相输出的波形相对于A相输出的波形超前90度。
在一相下降沿时触发中断，在中断里读取另一相中的高低电平
正转为高电平，反转为低电平

B相下降沿和A相低电平时才为正转
A相下降沿和B相低电平时才为反转

## GPIO

### GPIO模式

|   模式名称   |   性质   |                        特征                        |
| :----------: | :------: | :------------------------------------------------: |
|   浮空输入   | 数字输入 |      可读取引脚电平，若引脚悬空，则电平不稳定      |
|   上拉输入   | 数字输入 | 可读取引脚电平，内部连接上拉电阻，悬空时默认高电平 |
|   下拉输入   | 数字输入 | 可读取引脚电平，内部连接下拉电阻，悬空时默认低电平 |
|   模拟输入   | 模拟输入 |           GPIO无效，引脚直接接入内部ADC            |
|   开漏输出   | 数字输出 |    可输出引脚电平，高电平为高阻态，低电平接VSS     |
|   推挽输出   | 数字输出 |      可输出引脚电平，高电平接VDD，低电平接VSS      |
| 复用开漏输出 | 数字输出 |    由片上外设控制，高电平为高阻态，低电平接VSS     |
| 复用推挽输出 | 数字输出 |      由片上外设控制，高电平接VDD，低电平接VSS      |

### GPIO基本函数

```C
void GPIO_DeInit(GPIO_TypeDef* GPIOx);  
//调用函数后，所指定的GPIO外设就会被复位

void GPIO_AFIODeInit(void);            
//复位AFIO外设，调用函数后，AFIO外设的配置全面清除

void GPIO_Init(GPIO_TypeDef* GPIOx, GPIO_InitTypeDef* GPIO_InitStruct);           
//用结构体参数初始化GPIO
    GPIO_Mode   GPIO的八种工作模式
   1.GPIO_Mode_AIN            模拟输入
   2.GPIO_Mode_IN_FLOATING    浮空输入
   3.GPIO_Mode_IPD            下拉输入
   4.GPIO_Mode_IPU            上拉输入  （读取按键，光敏电阻传感器）
   5.GPIO_Mode_Out_OD         开漏输出   高电平相当于高阻态，没有驱动能力；低电平有驱动能力
   6.GPIO_Mode_Out_PP         推挽输出   高低电平都具有驱动能力 驱动LED、蜂鸣器）
   7.GPIO_Mode_AF_OD          复用开漏
   8.GPIO_Mode_AF_PP          复用推挽   输出数据寄存器被断开，输出控制权转移给片上外设
    GPIO_Pin
    GPIO_SPeed

void GPIO_StructInit(GPIO_InitTypeDef* GPIO_InitStruct);
//把结构体变量赋一个默认值

uint8_t GPIO_ReadInputDataBit(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin);
//读取输入数据寄存器某一个端口的输入值，返回值为该端口的高低电平

uint16_t GPIO_ReadInputData(GPIO_TypeDef* GPIOx); 
//读取整个输入数据寄存器

uint8_t GPIO_ReadOutputDataBit(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin); 
//读取输出寄存器的某一个位

uint16_t GPIO_ReadOutputData(GPIO_TypeDef* GPIOx);
//读取整个输出数据寄存器

void GPIO_SetBits(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin); 
//把指定的端口设置为高电平

void GPIO_ResetBits(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin);
//把指定的端口设置为低电平

void GPIO_WriteBit(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin, BitAction BitVal); 
//将GPIO写入相应的值，第三个参数指定写出的数据值，参数为BitAction枚举中的一个值（Bit_RESET 清零/Bit_SET 置一）

void GPIO_Write(GPIO_TypeDef* GPIOx, uint16_t PortVal);
//第二个参数是直接写入寄存器ODR的值，Px0--Px15（可以是0x0001等）

void GPIO_PinLockConfig(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin); 
//锁定GPIO配置，调用函数后，参数指定某引脚，引脚配置被锁定，防止意外更改

void GPIO_EventOutputConfig(uint8_t GPIO_PortSource, uint8_t GPIO_PinSource);
//配置AFIO的事件输出功能

void GPIO_EventOutputCmd(FunctionalState NewState);

void GPIO_PinRemapConfig(uint32_t GPIO_Remap, FunctionalState NewState);
//进行引脚重映射，第一个参数选择要重映射的方式，第二个参数是新的状态

void GPIO_EXTILineConfig(uint8_t GPIO_PortSource, uint8_t GPIO_PinSource); 
 //配置AFIO的数选择器，选择需要的中断引脚；第一个参数选择某个GPIO外设作为中断源，第二个参数选择配置的外部中断线（如GPIOB,GPIO_Pin_14）

void GPIO_ETH_MediaInterfaceConfig(uint32_t GPIO_ETH_MediaInterface);  //与以太网有关
```

### GPIO初始化

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA,ENABLE);  //开始时钟
	
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0| GPIO_Pin_1;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA,&GPIO_InitStructure);
	
```

### LED驱动函数

```c
LED.c 
void LED_init(void)//初始化led
{
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA,ENABLE);	//打开时钟
	
	//赋值结构体
	GPIO_InitTypeDef GPIO_InitStructA;//结构体变量名GPIO_InitStructA
	GPIO_InitStructA.GPIO_Mode = GPIO_Mode_Out_PP;	//推挽输出
	GPIO_InitStructA.GPIO_Pin = GPIO_Pin_1 |GPIO_Pin_2;	
	GPIO_InitStructA.GPIO_Speed = GPIO_Speed_50MHz; //默认50mhz输出
	GPIO_Init(GPIOA,&GPIO_InitStructA);		
	
	GPIO_SetBits(GPIOA,GPIO_Pin_1 | GPIO_Pin_2); //这样后，初始化led是高电平是熄灭的  带s的函数可同时操作多个IO
}
 
void LED1_on(void)  //点亮led1，就是pa1口
{
	GPIO_ResetBits(GPIOA,GPIO_Pin_1); //低电平点亮
}
 
void LED1_off(void) //熄灭led1，就是pa1口
{
	GPIO_SetBits(GPIOA,GPIO_Pin_1);		//高电平熄灭
}
 
 
void LED1_turn(void)	//led1状态取反，电平翻转
	//GPIO_ReadOutputDataBit这个函数，来读取端口输出的是什么
{
	if(GPIO_ReadOutputDataBit(GPIOA,GPIO_Pin_1) == 0)
	{
		GPIO_SetBits(GPIOA,GPIO_Pin_1); //状态取反，0变1
	}
	else
	{
		GPIO_ResetBits(GPIOA,GPIO_Pin_1);//状态取反，1变0
	}
}
 

void LED2_on(void)
{
	GPIO_ResetBits(GPIOA,GPIO_Pin_2);
}
 
void LED2_off(void)
{
	GPIO_SetBits(GPIOA,GPIO_Pin_2);
}
 
void LED2_turn(void)
{
	if(GPIO_ReadOutputDataBit(GPIOA,GPIO_Pin_2) == 0)
	{
		GPIO_SetBits(GPIOA,GPIO_Pin_2);
	}
	else
	{
		GPIO_ResetBits(GPIOA,GPIO_Pin_2);
	}
}

```

### 蜂鸣器驱动函数

```C
buzzer.c
void Buzzer_init(void)		//蜂鸣器初始化
{
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB,ENABLE); //开启时钟
	
	GPIO_InitTypeDef GPIO_InitStruct; //定义结构体变量
	GPIO_InitStruct.GPIO_Mode = GPIO_Mode_Out_PP;//推挽输出
	GPIO_InitStruct.GPIO_Pin = GPIO_Pin_12;	//PA12端口
	GPIO_InitStruct.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_Init(GPIOB,&GPIO_InitStruct);//传递地址
	
	GPIO_SetBits(GPIOB,GPIO_Pin_12);//初始化为高电平，蜂鸣器不响
}
 
void Buzzer_on(void)
{
	GPIO_ResetBits(GPIOB,GPIO_Pin_12);
}
void Buzzer_off(void)
{
	GPIO_SetBits(GPIOB,GPIO_Pin_12);
}
 
void Buzzer_turn(void)
{
	if(GPIO_ReadOutputDataBit(GPIOB,GPIO_Pin_12) == 0)
	{
		GPIO_SetBits(GPIOB,GPIO_Pin_12);
	}
	else
	{
		GPIO_ResetBits(GPIOB,GPIO_Pin_12);
	}
}

```




##  外部中断
### 外部中断配置流程

1.开启GPIO时钟（APB2）和AFIO时钟
2.配置GPIO以及AFIO中断引脚选择
3.配置EXTI中断
4.配置NVIC
5.在中断内判断是否为所需中断进入，中断程序结束后把标志位清零

### 中断基本函数

```C
void EXTI_DeInit(void);       //将EXTI的配置全部清除，恢复为上电默认的状态
void EXTI_Init(EXTI_InitTypeDef* EXTI_InitStruct);   
//根据结构体的参数配置EXTI外设
EXTI_Line     中断指定的中断线
EXTI_LineCmd  指定选择的中断线的新状态（ENABLE/DISABLE）
EXTI_Mode     指定外部中断线的模式（EXTI_Mode_Interrupt（中断模式）/EXTI_Mode_Interrupt（事件模式））
EXTI_Trigger 指定触发信号的有效边沿（Rising上升沿，Falling下降沿，Rising_Falling双边沿触发）

void EXTI_StructInit(EXTI_InitTypeDef* EXTI_InitStruct);             //可以将参数传递的结构体变量赋一个默认值

void EXTI_GenerateSWInterrupt(uint32_t EXTI_Line);                   //软件触发中断，参数为某个外部中断线

FlagStatus EXTI_GetFlagStatus(uint32_t EXTI_Line);                    //主程序中，可以获取指定的标志为是否被置1

void EXTI_ClearFlag(uint32_t EXTI_Line);                             //对置1的标志位进行清除

ITStatus EXTI_GetITStatus(uint32_t EXTI_Line);                       //在中断里，获取中断标志位是否被置1，返回值为SET/RESER

void EXTI_ClearITPendingBit(uint32_t EXTI_Line);                     //清除中断挂起标志位

NVIC配置
void NVIC_PriorityGroupConfig(uint32_t NVIC_PriorityGroup);                       //中断分组，参数为中断分组方式；配置优先级分组：先占优先级（抢占优先级Pre-emption priority）和从占优先级（响应优先级Subpriority）
分组方式                    抢占优先级                      响应优先级
分组0                      0位，取值为0                  4位，取值为0~15
分组1                      1位，取值为0~1                4位，取值为0~7                
分组2                      2位，取值为0~3                4位，取值为0~3
分组3                      3位，取值为0~7                4位，取值为0~1
分组4                      4位，取值为0~15               4位，取值为0

void NVIC_Init(NVIC_InitTypeDef* NVIC_InitStruct);                                 //根据结构体指定参数初始化NVIC
    NVIC_IRQChannel                中断通道（MD）
    NVIC_IRQChannelCmd            指定中断通道的状态（ENABLE/DISABLE）
    NVIC_IRQChannelPreemptionPriority  抢占优先级
    NVIC_IRQChannelSubPriority         响应优先级

void NVIC_SetVectorTable(uint32_t NVIC_VectTab, uint32_t Offset); 
//设置中断向量表
void NVIC_SystemLPConfig(uint8_t LowPowerMode, FunctionalState NewState);
//系统低功耗配置

void SysTick_CLKSourceConfig(uint32_t SysTick_CLKSource);
```

## 定时器配置
### 定时器配置流程
1.开启定时器时钟（APB1/APB2需要看定时器所需的总线）
2.选择时基单元的时钟
3.配置时基单元
4.使能更新中断
5.NVIC配置
6.启动定时器
7.在中断内判断是否为所需中断进入，中断程序结束后把标志位清零

### PWM驱动流程
1.RCC开启时钟，将TIM外设和GPIO外设的时钟打开（GPIO作为PWM的输出端口）
2.配置时基单元，时钟源选择和时基单元
3.配置输出比较单元，包括CCR的值、输出比较模式、极性选择、输出使能
4.配置GPIO，把PWM对应的GPIO口，初始化为复用推挽输出的配置
5.运行控制，启动定时器

### 输入捕获配置流程
1.RCC开启时钟，把GPIO和TIM的时钟打开
2.GPIO初始化，把GPIO配置成输入模式（一般选择上拉输入或者浮空输入模式）
3.配置时基单元，让CNT计数器在内部时钟的驱动下自增运行
4.配置输入捕获单元（包括滤波器，极性，直连通道/交叉通道，分频器）
5.选择从模式的触发源
6.选择触发之后执行的操作
7.调用TIM_Cmd函数，运行控制，启动定时器

定时器类型

|    类型    |          编号          | 总线 |                             功能                             |
| :--------: | :--------------------: | :--: | :----------------------------------------------------------: |
| 高级定时器 |       TIM1、TIM8       | APB2 |              拥有定时中断、主模式触发DAC的功能               |
| 通用定时器 | TIM2、TIM3  TIM4、TIM7 | APB1 | 拥有基本定时器全部功能，并额外具有内外时钟源选择、输入捕获、输出比较、编码器接口、主从触发模式等功能 |
| 基本定时器 |       TIM6、TIM7       | APB1 | 拥有通用定时器全部功能，并额外具有重复计数器、死区生成、互补输出、刹车输入等功能 |

STM32F103C8T6定时器资源：TIM1、TIM2、TIM3、TIM4

计数器溢出频率：CK_CNT_OV = CK_CNT / (ARR + 1)= CK_PSC / (PSC + 1) / (ARR + 1）
                                                       72M                                           分频值    自动重装值  （取值都要在0~65535）
**PWM频率：	Freq = CK_PSC / (PSC + 1) / (ARR + 1)**
                                                          分频值        自动重装值
**PWM占空比：	Duty = CCR / (ARR + 1)**
                                            比较器值     自动重装值
**PWM分辨率：	Reso = 1 / (ARR + 1);**
                                                  自动重装值

​                                   **PSC:分频值**      **ARR:自动重装值**       **CCR:比较器值**

```c
void TIM_DeInit(TIM_TypeDef* TIMx);  //恢复缺省配置，调用函数后，所指定的TIM就会被复位 

**时基单元初始化**                                                                       void TIM_TimeBaseInit(TIM_TypeDef* TIMx, TIM_TimeBaseInitTypeDef* TIM_TimeBaseInitStruct);             
//时基单元初始化，第一个参数TIMx选择某个定时器，第二个参数为结构体，包含配置时基单元的参数
TIM_ClockDivision      TIM_CKD_DIV1/2/4     1分频（不分频）/2分频/4分频
TIM_CounterMode        计数方式
                    （向上，向下，中央对齐）TIM_CounterMode_UP/Down/CenterAligned1/2/3
TIM_Period            周期（ARR自动重装器的值）
TIM_Prescaler         PSC预分频器的值
TIM_RepetitionCounter 重复计数器的值（高级定时器才有）基本通用定时器设为0；

**配置输出比较模块**
void TIM_OC1Init(TIM_TypeDef* TIMx, TIM_OCInitTypeDef* TIM_OCInitStruct);         
//配置输出比较模块，用结构体来初始化输出比较单元的，第一个参数TIMx选择要配置的定时器，第二个参数配置输出比较

TIM_OCMode：        设置输出比较的模式 TIM_OCMode_Timing/Actvive/                                           Inactive/Toggle/PWM1/PWM2
TIM_OCPolarity：    设置输出比较的极性 
         TIM_OCPolarity_High/Low/(High:极性不翻转,REF有效时，输出高电平)
TIM_OutputState：   设置输出使能 TIM_OutoutState_Enable/Disable
TIM_Pulse：         设置CCR                     0x0000-0xFFFF
    
void TIM_OC2Init(TIM_TypeDef* TIMx, TIM_OCInitTypeDef* TIM_OCInitStruct);

void TIM_OC3Init(TIM_TypeDef* TIMx, TIM_OCInitTypeDef* TIM_OCInitStruct);

void TIM_OC4Init(TIM_TypeDef* TIMx, TIM_OCInitTypeDef* TIM_OCInitStruct);
配置输入捕获单元（四个通道共用一个函数）
void TIM_ICInit(TIM_TypeDef* TIMx, TIM_ICInitTypeDef* TIM_ICInitStruct);           
//配置输入捕获单元（单一的配置一个通道），用结构体配置输入捕获单元，第一个参数TIMx选择要配置的定时器，第二个参数包含各个配置的结构体

void TIM_PWMIConfig(TIM_TypeDef* TIMx, TIM_ICInitTypeDef* TIM_ICInitStruct);       
//配置输入捕获单元（可以快速配置两个通道），

void TIM_BDTRConfig(TIM_TypeDef* TIMx, TIM_BDTRInitTypeDef *TIM_BDTRInitStruct);         
void TIM_TimeBaseStructInit(TIM_TimeBaseInitTypeDef* TIM_TimeBaseInitStruct);    
//将时基单元结构体变量赋一个默认值

void TIM_OCStructInit(TIM_OCInitTypeDef* TIM_OCInitStruct);          //将输出比较结构体赋一个默认值

void TIM_ICStructInit(TIM_ICInitTypeDef* TIM_ICInitStruct);         //将输入捕获结构体赋一个默认值

void TIM_BDTRStructInit(TIM_BDTRInitTypeDef* TIM_BDTRInitStruct);

使能计数器（运行控制），启动定时器
void TIM_Cmd(TIM_TypeDef* TIMx, FunctionalState NewState);         //使能计数器（运行控制），启动定时器，第一个参数TIMx选择要配置的定时器，第二个参数选择新状态（ENABLE/DISABLE）

void TIM_CtrlPWMOutputs(TIM_TypeDef* TIMx, FunctionalState NewState);              //仅高级定时器使用，在使用高级定时器输出PWM时，使能输出，否则PWM将不能正常输出

使能中断输出信号（中断输出控制）
void TIM_ITConfig(TIM_TypeDef* TIMx, uint16_t TIM_IT, FunctionalState NewState);   //使能中断输出信号（中断输出控制），第一个参数TIMx选择要配置的定时器，第二个参数选择配置哪个中断输出，第三个参数参数选择新状态（ENABLE/DISABLE）

void TIM_GenerateEvent(TIM_TypeDef* TIMx, uint16_t TIM_EventSource);

void TIM_DMAConfig(TIM_TypeDef* TIMx, uint16_t TIM_DMABase, uint16_t TIM_DMABurstLength);

void TIM_DMACmd(TIM_TypeDef* TIMx, uint16_t TIM_DMASource, FunctionalState NewState);

时基单元的时钟选择部分
void TIM_InternalClockConfig(TIM_TypeDef* TIMx); // 选择内部时钟

void TIM_ITRxExternalClockConfig(TIM_TypeDef* TIMx, uint16_t TIM_InputTriggerSource);                         
//选择ITRx其他定时器的时钟，第一个参数TIMx选择要配置的定时器，第二个参数为选择要接入哪个其他的定时器

void TIM_TIxExternalClockConfig(TIM_TypeDef* TIMx, uint16_t 		TIM_TIxExternalCLKSource,uint16_t TIM_ICPolarity, uint16_t ICFilter);  
//选择TIx捕获通道的时钟，第一个参数TIMx选择要配置的定时器，第二个参数选择TIx具体的某个引脚，第三个参数为输入的极性，第四个参数为滤波器

void TIM_ETRClockMode1Config(TIM_TypeDef* TIMx, uint16_t TIM_ExtTRGPrescaler, 		uint16_t TIM_ExtTRGPolarity,uint16_t ExtTRGFilter);
//选择ETR通过外部时钟模式1输入的时钟，第一个参数TIMx选择要配置的定时器，第二个参数外部触发预分器，第三个参数为输入的极性，第四个参数为滤波器

void TIM_ETRClockMode2Config(TIM_TypeDef* TIMx, uint16_t TIM_ExtTRGPrescaler,  uint16_t TIM_ExtTRGPolarity, uint16_t ExtTRGFilter);
//选择ETR通过外部时钟模式2输入的时钟，第一个参数TIMx选择要配置的定时器，第二个参数外部触发预分器，第三个参数为输入的极性（反向：低电平或下降沿有效；正向：高电平或上升沿有效），第四个参数为滤波器（0x00——0x0F）

void TIM_ETRConfig(TIM_TypeDef* TIMx, uint16_t TIM_ExtTRGPrescaler, uint16_t TIM_ExtTRGPolarity,uint16_t ExtTRGFilter);
//单独配置ETR引脚的预分频器、极性、滤波

void TIM_PrescalerConfig(TIM_TypeDef* TIMx, uint16_t Prescaler, uint16_t TIM_PSCReloadMode);
//单独配置预分频值，第一个参数TIMx选择要配置的定时器，第二个参数要写入的预分频值，第三个参数为写入的模式（预分频缓冲器）（TIM_PSCReloadMode_Updata/Immediate）第一个为预分频器在更新事件重装，第二个预分频器马上重装

void TIM_CounterModeConfig(TIM_TypeDef* TIMx, uint16_t TIM_CounterMode);           //改变计数器的计数模式，第一个参数TIMx选择要配置的定时器，第二个参数选择新的计数器模式（有预装/无预装）

void TIM_SelectInputTrigger(TIM_TypeDef* TIMx, uint16_t TIM_InputTriggerSource);   //选择输入触发源TRGI（选择从模式的触发源）

void TIM_EncoderInterfaceConfig(TIM_TypeDef* TIMx, uint16_t TIM_EncoderMode,       //定时器编码器接口配置，，第一个参数TIMx选择要配置的定时器，第二个参数选择编码器模式。后面两个参数为分别选择通道1和通道2的电平极性
                                
uint16_t TIM_IC1Polarity, uint16_t TIM_IC2Polarity);

void TIM_ForcedOC1Config(TIM_TypeDef* TIMx, uint16_t TIM_ForcedAction);           //配置强制输出模式
void TIM_ForcedOC2Config(TIM_TypeDef* TIMx, uint16_t TIM_ForcedAction);                                                            
void TIM_ForcedOC3Config(TIM_TypeDef* TIMx, uint16_t TIM_ForcedAction);

void TIM_ForcedOC4Config(TIM_TypeDef* TIMx, uint16_t TIM_ForcedAction);

void TIM_ARRPreloadConfig(TIM_TypeDef* TIMx, FunctionalState NewState);           
//自动重装器预装功能配置，第一个参数TIMx选择要配置的定时器，第二个参数选择新状态（ENABLE/DISABLE）

void TIM_SelectCOM(TIM_TypeDef* TIMx, FunctionalState NewState);

void TIM_SelectCCDMA(TIM_TypeDef* TIMx, FunctionalState NewState);

void TIM_CCPreloadControl(TIM_TypeDef* TIMx, FunctionalState NewState); 

void TIM_OC1PreloadConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPreload);             
//配置CCR寄存器的预装功能

void TIM_OC2PreloadConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPreload);
void TIM_OC3PreloadConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPreload);
void TIM_OC4PreloadConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPreload);
void TIM_OC1FastConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCFast); //配置快速使能
void TIM_OC2FastConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCFast);
void TIM_OC3FastConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCFast);
void TIM_OC4FastConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCFast);
void TIM_ClearOC1Ref(TIM_TypeDef* TIMx, uint16_t TIM_OCClear);                     void TIM_ClearOC2Ref(TIM_TypeDef* TIMx, uint16_t TIM_OCClear);
void TIM_ClearOC3Ref(TIM_TypeDef* TIMx, uint16_t TIM_OCClear);
void TIM_ClearOC4Ref(TIM_TypeDef* TIMx, uint16_t TIM_OCClear);                              
void TIM_OC1PolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPolarity);           
//单独设置输出比较的极性     

void TIM_OC1NPolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCNPolarity);           
//带“N”的，高级定时器里互补通道的配置

void TIM_OC2PolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPolarity);
void TIM_OC2NPolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCNPolarity);
void TIM_OC3PolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPolarity);
void TIM_OC3NPolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCNPolarity);
void TIM_OC4PolarityConfig(TIM_TypeDef* TIMx, uint16_t TIM_OCPolarity);
void TIM_CCxCmd(TIM_TypeDef* TIMx, uint16_t TIM_Channel, uint16_t TIM_CCx);       //单独修改输出使能参数

void TIM_CCxNCmd(TIM_TypeDef* TIMx, uint16_t TIM_Channel, uint16_t TIM_CCxN);

void TIM_SelectOCxM(TIM_TypeDef* TIMx, uint16_t TIM_Channel, uint16_t TIM_OCMode);  //单独更改输出比较模式

void TIM_UpdateDisableConfig(TIM_TypeDef* TIMx, FunctionalState NewState);
void TIM_UpdateRequestConfig(TIM_TypeDef* TIMx, uint16_t TIM_UpdateSource);
void TIM_SelectHallSensor(TIM_TypeDef* TIMx, FunctionalState NewState);
void TIM_SelectOnePulseMode(TIM_TypeDef* TIMx, uint16_t TIM_OPMode);

void TIM_SelectOutputTrigger(TIM_TypeDef* TIMx, uint16_t TIM_TRGOSource);         
//选择输出触发源TRGO（选择主模式输出的触发源）

void TIM_SelectSlaveMode(TIM_TypeDef* TIMx, uint16_t TIM_SlaveMode);                
//选择从模式

void TIM_SelectMasterSlaveMode(TIM_TypeDef* TIMx, uint16_t TIM_MasterSlaveMode);

void TIM_SetCounter(TIM_TypeDef* TIMx, uint16_t Counter);           //给计数器写入一个值

void TIM_SetAutoreload(TIM_TypeDef* TIMx, uint16_t Autoreload);     //给自动重装器写入一个值

单独更改CCR寄存器值，用来改变占空比
void TIM_SetCompare1(TIM_TypeDef* TIMx, uint16_t Compare1);         //单独更改CCR寄存器值，用来改变占空比，输出比较模式下，CCR是只写的，用SetCompare写入
void TIM_SetCompare2(TIM_TypeDef* TIMx, uint16_t Compare2);
void TIM_SetCompare3(TIM_TypeDef* TIMx, uint16_t Compare3);
void TIM_SetCompare4(TIM_TypeDef* TIMx, uint16_t Compare4);

void TIM_SetIC1Prescaler(TIM_TypeDef* TIMx, uint16_t TIM_ICPSC);   //单独配置通道1/2/3/4的分频器

void TIM_SetIC2Prescaler(TIM_TypeDef* TIMx, uint16_t TIM_ICPSC);
void TIM_SetIC3Prescaler(TIM_TypeDef* TIMx, uint16_t TIM_ICPSC);
void TIM_SetIC4Prescaler(TIM_TypeDef* TIMx, uint16_t TIM_ICPSC);
void TIM_SetClockDivision(TIM_TypeDef* TIMx, uint16_t TIM_CKD);

uint16_t TIM_GetCapture1(TIM_TypeDef* TIMx);                       //分别读取四个通道的CCR，输入捕获模式下，CCR是只读的，用GetCapture读取
uint16_t TIM_GetCapture2(TIM_TypeDef* TIMx);
uint16_t TIM_GetCapture3(TIM_TypeDef* TIMx);
uint16_t TIM_GetCapture4(TIM_TypeDef* TIMx);

uint16_t TIM_GetCounter(TIM_TypeDef* TIMx);                          //获取当前计数器的值，返回值为当前计数器的值

uint16_t TIM_GetPrescaler(TIM_TypeDef* TIMx);                        //获取当前预分频器的值，返回值为当前预分频器的值

FlagStatus TIM_GetFlagStatus(TIM_TypeDef* TIMx, uint16_t TIM_FLAG);

void TIM_ClearFlag(TIM_TypeDef* TIMx, uint16_t TIM_FLAG);

ITStatus TIM_GetITStatus(TIM_TypeDef* TIMx, uint16_t TIM_IT);

void TIM_ClearITPendingBit(TIM_TypeDef* TIMx, uint16_t TIM_IT);
```



## ADC模数转换器

### ADC简介

**ADC（Analog-Digital Converter）模拟-数字转换器**

ADC可以将引脚上连续变化的模拟电压转换为内存中存储的数字变量，建立模拟电路到数字电路的桥梁。
12位逐次逼近型ADC，1us转换时间输入电压范围：0-3.3V转换结果范围：0~4095
18个输入通道，可测量16个外部和2个内部信号源
规则组和注入组两个转换单元
模拟看门狗自动监测输入电压范围

**STM32F103C8T6的ADC资源：ADC1、ADC2，10个外部输入通道**

### ADC基本函数

```c
void ADC_DeInit(ADC_TypeDef* ADCx);
//将外设ADCx的全部寄存器重设为缺省值

void ADC_Init(ADC_TypeDef* ADCx, ADC_InitTypeDef* ADC_InitStruct);
//根据
void ADC_StructInit(ADC_InitTypeDef* ADC_InitStruct);
ADC_Mode                           ADC工作模式
    1.ADC_Mode_Independent         独立模式，ADC1和ADC2独立工作   
    2.ADC_Mode_RegInjecSimult
    3.ADC_Mode_RegSimult_AlterTrig
    4.ADC_Mode_InjecSimult_FastInterl
    5.ADC_Mode_InjecSimult_FastInterl
    6.ADC_Mode_InjecSimult
    7.ADC_Mode_RegSimult
    8.ADC_Mode_FastInterl
    9.ADC_Mode_SlowInterl
    10.ADC_Mode_AlterTrig
     
ADC_DataAlign                     数据对齐
   	1.ADC_DataAlign_Right         右对齐
    2.ADC_DataAlign_Left          左对齐
        
ADC_ExternalTrigConv              外部触发源选择
ADC_ContinuousConvMode            连续转换模式
ADC_ScanConvMode                  扫描转换模式
ADC_NbrOfChannel                  通道数目
   

void ADC_Cmd(ADC_TypeDef* ADCx, FunctionalState NewState);
//使能或失能指定的ADC

void ADC_DMACmd(ADC_TypeDef* ADCx, FunctionalState NewState);
//使能或失能指定的ADC的DMA请求

void ADC_ITConfig(ADC_TypeDef* ADCx, uint16_t ADC_IT, FunctionalState NewState);
//中断输出控制，使能或失能指定的ADC中断

void ADC_ResetCalibration(ADC_TypeDef* ADCx);
//复位校准

FlagStatus ADC_GetResetCalibrationStatus(ADC_TypeDef* ADCx);
//获取复位校准状态

void ADC_StartCalibration(ADC_TypeDef* ADCx);
//开始校准

FlagStatus ADC_GetCalibrationStatus(ADC_TypeDef* ADCx);
//获取开始校准状态

void ADC_SoftwareStartConvCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
//使能或失能指定的ADC的软件转换启动功能，用于软件触发

FlagStatus ADC_GetSoftwareStartConvStatus(ADC_TypeDef* ADCx);
//获取软件开始转换状态，
void ADC_DiscModeChannelCountConfig(ADC_TypeDef* ADCx, uint8_t Number);
//对ADC规则组通道配置间断模式

void ADC_DiscModeCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
//使能或失能指定的ADC规则组通道的间断模式

void ADC_RegularChannelConfig(ADC_TypeDef* ADCx, uint8_t ADC_Channel, uint8_t Rank, uint8_t ADC_SampleTime);
//设置指定的ADC规则组通道配置
//（第一个参数ADCx，第二个参数为指定通道，第三个参数为序列位置，第四个参数为指定通道采样的时间）

void ADC_ExternalTrigConvCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
//ADC外部触发转换控制，是否允许外部触发转换

uint16_t ADC_GetConversionValue(ADC_TypeDef* ADCx);
//ADC获取转换值，获取AD转换的数据寄存器

uint32_t ADC_GetDualModeConversionValue(void);
//ADC获取双模式转换值

void ADC_AutoInjectedConvCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
void ADC_InjectedDiscModeCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
void ADC_ExternalTrigInjectedConvConfig(ADC_TypeDef* ADCx, uint32_t ADC_ExternalTrigInjecConv);
void ADC_ExternalTrigInjectedConvCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
void ADC_SoftwareStartInjectedConvCmd(ADC_TypeDef* ADCx, FunctionalState NewState);
FlagStatus ADC_GetSoftwareStartInjectedConvCmdStatus(ADC_TypeDef* ADCx);
void ADC_InjectedChannelConfig(ADC_TypeDef* ADCx, uint8_t ADC_Channel, uint8_t Rank, uint8_t ADC_SampleTime);
void ADC_InjectedSequencerLengthConfig(ADC_TypeDef* ADCx, uint8_t Length);
void ADC_SetInjectedOffset(ADC_TypeDef* ADCx, uint8_t ADC_InjectedChannel, uint16_t Offset);
uint16_t ADC_GetInjectedConversionValue(ADC_TypeDef* ADCx, uint8_t ADC_InjectedChannel);

对看门狗进行配置
void ADC_AnalogWatchdogCmd(ADC_TypeDef* ADCx, uint32_t ADC_AnalogWatchdog);
//是否启动看门狗
void ADC_AnalogWatchdogThresholdsConfig(ADC_TypeDef* ADCx, uint16_t HighThreshold, uint16_t LowThreshold);
//配置高低阈值

void ADC_AnalogWatchdogSingleChannelConfig(ADC_TypeDef* ADCx, uint8_t ADC_Channel);
//配置看门的通道

void ADC_TempSensorVrefintCmd(FunctionalState NewState);

FlagStatus ADC_GetFlagStatus(ADC_TypeDef* ADCx, uint8_t ADC_FLAG);
//获取标志位状态，EOC标志位是否为1，转换结束：EOC置1

void ADC_ClearFlag(ADC_TypeDef* ADCx, uint8_t ADC_FLAG);
//清除标志位

ITStatus ADC_GetITStatus(ADC_TypeDef* ADCx, uint16_t ADC_IT);
//获取中断状态

void ADC_ClearITPendingBit(ADC_TypeDef* ADCx, uint16_t ADC_IT);
//清除中断挂起位
```

### 单通道AD转换

#### AD初始化

```c
void AD_Init(void)
{
	/*开启时钟*/
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);	//开启ADC1的时钟
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);	//开启GPIOA的时钟
	
	/*设置ADC时钟*/
	RCC_ADCCLKConfig(RCC_PCLK2_Div6);						//选择时钟6分频，ADCCLK = 72MHz / 6 = 12MHz
	
	/*GPIO初始化*/
	GPIO_InitTypeDef GPIO_InitStructure;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
	GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_Init(GPIOA, &GPIO_InitStructure);					//将PA0引脚初始化为模拟输入
	
	/*规则组通道配置*/
	ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);		//规则组序列1的位置，配置为通道0
	
	/*ADC初始化*/
	ADC_InitTypeDef ADC_InitStructure;						//定义结构体变量
	ADC_InitStructure.ADC_Mode = ADC_Mode_Independent;		//模式，选择独立模式，即单独使用ADC1
	ADC_InitStructure.ADC_DataAlign = ADC_DataAlign_Right;	//数据对齐，选择右对齐
	ADC_InitStructure.ADC_ExternalTrigConv = ADC_ExternalTrigConv_None;	//外部触发，使用软件触发，不需要外部触发
	ADC_InitStructure.ADC_ContinuousConvMode = DISABLE;		//连续转换，失能，每转换一次规则组序列后停止
	ADC_InitStructure.ADC_ScanConvMode = DISABLE;			//扫描模式，失能，只转换规则组的序列1这一个位置
	ADC_InitStructure.ADC_NbrOfChannel = 1;					//通道数，为1，仅在扫描模式下，才需要指定大于1的数，在非扫描模式下，只能是1
	ADC_Init(ADC1, &ADC_InitStructure);						//将结构体变量交给ADC_Init，配置ADC1
	
	/*ADC使能*/
	ADC_Cmd(ADC1, ENABLE);									//使能ADC1，ADC开始运行
	
	/*ADC校准*/
	ADC_ResetCalibration(ADC1);								//固定流程，内部有电路会自动执行校准
	while (ADC_GetResetCalibrationStatus(ADC1) == SET);
	ADC_StartCalibration(ADC1);
	while (ADC_GetCalibrationStatus(ADC1) == SET);
}
```

#### 获取ADC转换的值

```c
uint16_t AD_GetValue(void)
{
	ADC_SoftwareStartConvCmd(ADC1, ENABLE);					//软件触发AD转换一次
	while (ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC) == RESET);	//等待EOC标志位，即等待AD转换结束
	return ADC_GetConversionValue(ADC1);					//读数据寄存器，得到AD转换的结果
}
```

### 多通道AD转换

#### ADC初始化

```c
void AD_Init(void)
{
	/*开启时钟*/
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);	//开启ADC1的时钟
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);	//开启GPIOA的时钟
	
	/*设置ADC时钟*/
	RCC_ADCCLKConfig(RCC_PCLK2_Div6);						//选择时钟6分频，ADCCLK = 72MHz / 6 = 12MHz
	
	/*GPIO初始化*/
	GPIO_InitTypeDef GPIO_InitStructure;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
	GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0 | GPIO_Pin_1 | GPIO_Pin_2 | GPIO_Pin_3;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_Init(GPIOA, &GPIO_InitStructure);					//将PA0、PA1、PA2和PA3引脚初始化为模拟输入
	
	/*不在此处配置规则组序列，而是在每次AD转换前配置，这样可以灵活更改AD转换的通道*/
	
	/*ADC初始化*/
	ADC_InitTypeDef ADC_InitStructure;						//定义结构体变量
	ADC_InitStructure.ADC_Mode = ADC_Mode_Independent;		//模式，选择独立模式，即单独使用ADC1
	ADC_InitStructure.ADC_DataAlign = ADC_DataAlign_Right;	//数据对齐，选择右对齐
	ADC_InitStructure.ADC_ExternalTrigConv = ADC_ExternalTrigConv_None;	//外部触发，使用软件触发，不需要外部触发
	ADC_InitStructure.ADC_ContinuousConvMode = DISABLE;		//连续转换，失能，每转换一次规则组序列后停止
	ADC_InitStructure.ADC_ScanConvMode = DISABLE;			//扫描模式，失能，只转换规则组的序列1这一个位置
	ADC_InitStructure.ADC_NbrOfChannel = 1;					//通道数，为1，仅在扫描模式下，才需要指定大于1的数，在非扫描模式下，只能是1
	ADC_Init(ADC1, &ADC_InitStructure);						//将结构体变量交给ADC_Init，配置ADC1
	
	/*ADC使能*/
	ADC_Cmd(ADC1, ENABLE);									//使能ADC1，ADC开始运行
	
	/*ADC校准*/
	ADC_ResetCalibration(ADC1);								//固定流程，内部有电路会自动执行校准
	while (ADC_GetResetCalibrationStatus(ADC1) == SET);
	ADC_StartCalibration(ADC1);
	while (ADC_GetCalibrationStatus(ADC1) == SET);
}
```

#### 获取ADC转换的值

```c
uint16_t AD_GetValue(uint8_t ADC_Channel)
{
	ADC_RegularChannelConfig(ADC1, ADC_Channel, 1, ADC_SampleTime_55Cycles5);	//在每次转换前，根据函数形参灵活更改规则组的通道1
	ADC_SoftwareStartConvCmd(ADC1, ENABLE);					//软件触发AD转换一次
	while (ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC) == RESET);	//等待EOC标志位，即等待AD转换结束
	return ADC_GetConversionValue(ADC1);					//读数据寄存器，得到AD转换的结果
}
```



## DMA

## USART串口通信

## I2C通信协议

### I2C简介

* I2C（Inter IC Bus）是由Philips公司开发的一种通用数据总线

* 两根通信线：SCL（Serial Clock）、SDA（Serial Data）

* 同步，半双工带数据应答

* 支持总线挂载多设备（一主多从、多主多从）

### I2C时序基本单元

#### 起始与终止条件

* 起始条件：SCL高电平期间，SDA从高电平切换到低电平

* 终止条件：SCL高电平期间，SDA从低电平切换到高电平

#### 发送一个字节

* 发送一个字节：SCL低电平期间，主机将数据位依次放到SDA线上（高位先行），然后释放SCL，从机将在SCL高电平期间读取数据位，所以SCL高电平期间SDA不允许有数据变化，依次循环上述过程8次，即可发送一个字节

#### 接收一个字节

* 接收一个字节：SCL低电平期间，从机将数据位依次放到SDA线上（高位先行），然后释放SCL，主机将在SCL高电平期间读取数据位，所以SCL高电平期间SDA不允许有数据变化，依次循环上述过程8次，即可接收一个字节（主机在接收之前，需要释放SDA）

#### 应答

* 发送应答：主机在接收完一个字节之后，在下一个时钟发送一位数据，数据0表示应答，数据1表示非应答

* 接收应答：主机在发送完一个字节之后，在下一个时钟接收一位数据，判断从机是否应答，数据0表示应答，数据1表示非应答（主机在接收之前，需要释放SDA）

### I2C时序

#### 指定地址写

* 对于指定设备（Slave Address），在指定地址（Reg Address）下，写入指定数据（Data）

#### 当前地址读

* 对于指定设备（Slave Address），在当前地址指针指示的地址下，读取从机数据（Data）

#### 指定地址读

* 对于指定设备（Slave Address），在指定地址（Reg Address）下，读取从机数据（Data）





> Sr(Start Repeat) :重复起始条件 



### 软件I2C读取



### 硬件I2C读取

















## SPI 通信协议

## Can通信协议

### CAN简介

**CAN总线（Controller Area Network Bus）控制器局域网总线**

>* CAN总线特征：两根通信线（CAN_H、CAN_L），线路少
>* 差分信号通信，抗干扰能力强
>* 高速CAN（ISO11898）：125k~1Mbps, <40m
>* 低速CAN（ISO11519）：10k~125kbps, <1km
>* 异步，无需时钟线，通信速率由设备各自约定
>* 半双工，可挂载多设备，多设备同时发送数据时通过仲裁判断先后顺序
>* 11位/29位报文ID，用于区分消息功能，同时决定优先级可配置1~8字节的有效载荷可实现广播式和请求式两种传输方式
>* 应答、CRC校验、位填充、位同步、错误处理等特性

### CAN硬件电路

* 每个设备通过CAN收发器挂载在CAN总线网络上
* CAN控制器引出的TX和RX与CAN收发器相连，CAN收发器引出的CAN_H和CAN_L分别与总线的CAN_H和CAN_L相连
* 高速CAN使用闭环网络，CAN_H和CAN_L两端添加120Ω的终端电阻
* 低速CAN使用开环网络，CAN_H和CAN_L其中一端添加2.2kΩ的终端电阻![](图片/CAN硬件电路.png)

### CAN电平标准

* CAN总线采用差分信号，即两线电压差（VCAN_H-VCAN_L）传输数据位
* 高速CAN规定：	
  电压差为0V时表示逻辑1（隐性电平）	
  电压差为2V时表示逻辑0（显性电平）

* 低速CAN规定：	
  电压差为-1.5V时表示逻辑1（隐性电平）	 
  电压差为3V时表示逻辑0（显性电平）
* ![](图片/CAN电平标准.png)

### CAN总线帧格式

| 帧类型 |                  用途                  |
| :----: | :------------------------------------: |
| 数据帧 |     发送设备主动发送数据（广播式）     |
| 遥控帧 |     接收设备主动请求数据（请求式）     |
| 错误帧 | 某个设备检测出错误时向其他设备通知错误 |
| 过载帧 |     接收设备通知其尚未做好接受准备     |
| 帧间隔 |  用于将数据帧及遥控帧与前面的帧分离开  |

#### 数据帧

* SOF（Start of Frame）：帧起始，表示后面一段波形为传输的数据位

  > **SOF为显性0，开始传输**

* ID（Identify）：标识符，区分功能，同时决定优先级

* RTR（Remote Transmission Request ）：远程请求位，区分数据帧和遥控帧

  > **数据帧：显性0         遥控帧：隐性1**

* IDE（Identifier Extension）：扩展标志位，区分标准格式和扩展格式

  > **标准格式：显性0       扩展格式：隐性1**

* SRR（Substitute Remote Request）：替代RTR，协议升级时留下的无意义位

  > 必须给隐性1

* r0/r1（Reserve）：保留位，为后续协议升级留下空间

* DLC（Data Length Code）：数据长度，指示数据段有几个字节

  > **DLC输入范围：0000~1000**

* Data：数据段的1~8个字节有效数据

* CRC（Cyclic Redundancy Check）：循环冗余校验，校验数据是否正确

* ACK（Acknowledgement）：应答位，判断数据有没有被接收方接收

  >* 当发送方发完一帧数据的主要内容后，发送方释放总线，总线回归默认状态：隐性1；如果接收方收到数据后，接收方会在ACK槽拉开总线，使总线呈现显性0的状态；
  >
  >* 发送方释放总线后，会在ACK槽会读取总线状态。如果发送方读取为显性0，说明数据被接收；发送方读取为隐性1，说明发送失败。
  >
  >  **注意事项：**
  >                 一、在ACK槽时，可以允许多个接受方共同拉开总                    线。因为一个报文消息，可以被多个设备同时接受。
  >
  >  ​               二、发送方每发出一位，接收方就立刻接收到。
  >

* CRC/ACK界定符：为应答位前后发送方和接收方释放总线留下时间

  > **必须是隐性电平1，释放总线**
  >
  > CRC界定符：发送方释放总线
  >
  > ACK界定符：接收方释放总线

* EOF（End of Frame ）：帧结束，表示数据位已经传输完毕

  > 发送7个隐性1，结束。
  
  ![](图片/CAN数据帧格式.png)

#### 遥控帧

* 遥控帧无数据段，RTR为隐性电平1，其他部分与数据帧相同

  ![](图片/CAN遥控帧数据.png)

#### 错误帧

* 总线上所有设备都会监督总线的数据，一旦发现“位错误”或“填充错误”或“CRC错误”或“格式错误”或“应答错误” ，这些设备便会发出错误帧来破坏数据，同时终止当前的发送设备
* 错误帧 = 错误标志 + 错误界定符

> 错误帧分为：主动错误和被动错误
> ①主动错误会发出6个显性0，破坏总线上的数据
> ②被动错误会发出6个隐性1，并不会影响当前总线上已有的波形
>
> 错误界定符：8个隐性1

![](图片/CAN错误帧格式.png)

#### 过载帧

* 当接收方收到大量数据而无法处理时，其可以发出过载帧，延缓发送方的数据发送，以平衡总线负载，避免数据丢失

> 过载帧只有一种形式：6个显性0

![](图片/CAN过载帧格式.png)

#### 帧间隔

* 将数据帧和遥控帧与前面的帧分离开

> 帧间隔分为：主动错误状态和被动错误状态
> ①主动错误状态：帧间隔是3个隐性1
> ②被动错误状态：在3个隐性1的帧间隔后，还要加8个隐性1的延迟传送

![](图片/CAN帧间隔格式.png)

#### 位填充

* 位填充规则：发送方每发送5个相同电平后，自动追加一个相反电平的填充位，接收方检测到填充位时，会自动移除填充位，恢复原始数据

   > ​      位填充的作用范围：帧起始、仲裁段、控制段、数据段以及CRC序列

* 例如：
   即将发送：       100000110	   10000011110            0111111111110
  实际发送：	100000**1**110	 100000**1**1111**0**0	011111**0**11111**0**10
  实际接收：	100000**1**110	 100000**1**1111**0**0	011111011111**0**10 
  移除填充后：    100000110	   10000011110	     0111111111110

* 位填充作用：增加波形的定时信息，利于接收方执行“再同步”，防止波形长时间无变化，导致接收方不能精确掌握数据采样时机

* 将正常数据流与“错误帧”和“过载帧”区分开，标志“错误帧”和“过载帧”的特异性
  ```TEXT
  注：错误帧和过载帧都是六个相同电平。
  ```

* 保持CAN总线在发送正常数据流时的活跃状态，防止被误认为总线空闲

### 接收方数据采样和同步问题



#### 位时序

* 为了灵活调整每个采样点的位置，使采样点对齐数据位中心附近，CAN总线对每一个数据位的时长进行了更细的划分，分为同步段（SS）、传播时间段（PTS）、相位缓冲段1（PBS1）和相位缓冲段2（PBS2），每个段又由若干个最小时间单位（Tq）构成

  ![](图片/位时序.png)

> 定义位时序，是为了便于确定采样点的位置。位时序是为了同步。

>* SS段（同步段）：固定为1Tq
>  如果数据跳变边沿正好出现在SS段，说明当前设备与波形达成同步；如果如果数据跳变边沿不在SS段，需要调整当前设备的位时序（硬同步和再同步），使跳变沿正好出现在SS段
>* PTS段（传播时间段）：可以配置为1~8Tq
>* PBS1段（相位缓冲段）：可以配置为1~8Tq
>* PBS2段（相位缓冲段）：可以配置为1~8Tq
>  确定采样点的位置，采样点会在PBS1和PBS2中间
>   通过调节PBS1和PBS2段的时长，就可以灵活调节采样点的位置。

#### 硬同步
* 每个设备都有一个位时序计时周期，当某个设备（发送方）率先发送报文，其他所有设备（接收方）收到SOF的下降沿时，接收方会将自己的位时序计时周期拨到SS段的位置，与发送方的位时序计时周期保持同步
* 硬同步只在帧的第一个下降沿（SOF下降沿）有效
* 经过硬同步后，若发送方和接收方的时钟没有误差，则后续所有数据位的采样点必然都会对齐数据位中心附近

> 硬同步，也叫硬件同步。它所要解决的问题，就是**使接收方第一个采样点与波形的第一位对齐**

#### 再同步

* 若发送方或接收方的时钟有误差，随着误差积累，数据位边沿逐渐偏离SS段，则此时接收方根据再同步补偿宽度值（SJW）通过加长PBS1段，或缩短PBS2段，以调整同步

  ![](图片/再同步.png)

> SJW可以配置为1~4Tq；
>
> **SJW为再同步补偿的最大宽度值**
> ①如果误差值小于或等于SJW指定值，则误差几个Tq，就补偿几个Tq
> 例如：误差2Tq，SJW指定3Tq，实际补偿为误差的2Tq
> ②如果误差值大于SJW指定值，则无论误差多大，都只会补偿SJW指定的Tq数
> 例如：误差2Tq，SJW指定1Tq，实际补偿为SJW指定的1Tq
>
> 这样做的目的是：防止波形中的噪声对位时序造成过大的影响

* 再同步可以发生在第一个下降沿之后的每个数据位跳变边沿

> 再同步，也叫重新同步，它的目的是补偿误差。

#### 波特率的计算

* 波特率 = 1 / 一个数据位的时长 = 1 / (TSS + TPTS + TPBS1 + TPBS2)
* 例如：	
  SS = 1Tq，PTS = 3Tq，PBS1 = 3Tq，PBS2 = 3Tq	
  Tq = 0.5us	
  波特率 = 1 / (0.5us + 1.5us + 1.5us + 1.5us) = 200kbps

### 总线的资源分配规则

#### 多设备同时发送遇到的问题

* CAN总线只有一对差分信号线，同一时间只能有一个设备操作总线发送数据，若多个设备同时有发送需求，该如何分配总线资源？
* 解决问题的思路：制定资源分配规则，依次满足多个设备的发送需求，确保同一时间只有一个设备操作总线

#### 资源分配规则1—先占先得

* 若当前已经有设备正在操作总线发送数据帧/遥控帧，则其他任何设备不能再同时发送数据帧/遥控帧（可以发送错误帧/过载帧破坏当前数据）

* 任何设备检测到连续11个隐性电平，即认为总线空闲，只有在总线空闲时，设备才能发送数据帧/遥控帧

  > ACK界定符1位+EOF 7位+帧间隔 3位，正好11位。因此设备检测到连续11个隐性电平1，就认为总线空闲。

* 一旦有设备正在发送数据帧/遥控帧，总线就会变为活跃状态，必然不会出现连续11个隐性电平，其他设备自然也不会破坏当前发送

* 若总线活跃状态其他设备有发送需求，则需要等待总线变为空闲，才能执行发送需求

#### 资源分配规则2—非破坏性仲裁

* 若多个设备的发送需求同时到来或因等待而同时到来，则CAN总线协议会根据ID号（仲裁段）进行非破坏性仲裁，ID号小的（优先级高）取到总线控制权，ID号大的（优先级低）仲裁失利后将转入接收状态，等待下一次总线空闲时再尝试发送

* 实现非破坏性仲裁需要两个要求：
            ①线与特性：总线上任何一个设备发送显性电平0时，总线就会呈现显性电平0状态，只有当所有设备都发送隐性电平1时，总线才呈现隐性电平1状态，即：0 & X & X = 0，1 & 1 & 1 = 1
            ②回读机制：每个设备发出一个数据位后，都会读回总线当前的电平状态，以确认自己发出的电平是否被真实地发送出去了，根据线与特性，发出0读回必然是0，发出1读回不一定是1

  > 目的是确认自己发出的电平是否被真实地发出去了

##### 非破坏性仲裁过程

* 数据位从前到后依次比较，出现差异且数据位为1的设备仲裁失利
  ![](图片/CAN非破坏性仲裁过程.png)

> 仲裁段里会执行位填充，位填充插入的位也会参与仲裁，但插入的位不会影响仲裁，也不会改变原有ID号的优先级

##### 数据帧和遥控帧的优先级

数据帧和遥控帧ID号一样时，数据帧的优先级高于遥控帧

> 相同ID号的数据帧和数据帧不允许同时出现
> 相同ID号的遥控帧和遥控帧不允许同时出现

![](图片/CAN数据帧和遥控帧优先级.png)

##### 标准格式和扩展格式的优先级

标准格式11位ID号和扩展格式29位ID号的高11位一样时，标准格式的优先级高于扩展格式（SRR必须始终为1，以保证此要求）

![](图片/标准格式和扩展格式的优先级.png)

### 错误处理

#### 错误类型

错误共有5种： 位错误、填充错误、CRC错误、格式错误、应答错误
![](图片/CAN错误类型.png)

> 检测到对应错误时，发出错误帧。发出错误帧的行为，就叫做错误通知

#### 错误状态

* 主动错误状态的设备正常参与通信并在检测到错误时发出主动错误帧
* 被动错误状态的设备正常参与通信但检测到错误时只能发出被动错误帧
* 总线关闭状态的设备不能参与通信
* 每个设备内部管理一个TEC和REC，根据TEC和REC的值确定自己的状态
  ![](图片/CAN错误状态.png)

> TEC(Transmit Error Count)：发送错误计数器。设备在发送时，每发现一个错误，TEC就会增加一次；每进行一次正常的发送后，TEC也会减小一次
>
> REC(Receive Error Count)：接受错误计数器。设备在接收时，每发现一个错误，REC就会增加一次；每进行一次正常的接收后，REC也会减小一次

#### 错误计数器

![](图片/CAN错误计数器.png)



#### 波形示例

错误界定符后，还有3位帧间隔，加起来恰好为11位隐性电平1，设备认为总线空闲，开始下一帧的传输

### STM32 CAN外设简介

#### CAN基本结构

一、发送部分：当我们需要发送一个报文时，只需把报文的各个参数，比如：ID、Data、IDE、RTR等，写入到其中一个发送邮箱，然后给一个请求发送的命令，之后控制器就会等待总线空闲，自动将报文广播到总线上。

> 可以配置先来后到的方案，也可以配置按照ID号优先级，决定处理顺序的方案

为了避免短暂的拥堵，造成CPU等待，STM32设计了三个发送邮箱。

二、接收部分：当CAN总线出现任何一个数据帧或遥控帧的报文波形时，控制器就会把报文接收下来，通过接受过滤器（接受过滤器可以根据ID号对报文进行过滤），通过不了过滤器的报文会直接丢弃。

> 共有14个过滤器

STM32设计了两个接收FIFO，分别是FIFO 0和FIFO 1，每个队伍都有3个邮箱，可以容纳3个报文排队

> 当3个邮箱都存满后，STM32可以配置FIFO的锁定状态，来处理FIFO满之后，新的报文该怎么存
>
> 如果配置了FIFO锁定，那么FIFO满之后，新的报文会直接丢弃；如果配置FIFO不锁定，FIFO满之后，新的报文会把邮箱2的数据踢出去，自己占据邮箱2的位置
>
> 如果CPU把邮箱0的报文读走了，那么邮箱1的报文会存入邮箱0，同样邮箱2的报文会存入邮箱0，队伍末尾邮箱2就空出来了，可以存入新的报文

#### 发送过程

基本流程：选择一个空置邮箱：邮箱0或1或2→写入报文：ID、IDE、RTR、DLC、Data→请求发送 
![](图片/CAN发送基本流程.png)

RQCP(Request completed)：请求完成

> RQCP = 0：请求未完成
> RQCP = 1：请求已完成

TXOK(Transmission OK)：发送成功

> TXOK = 0：发送未成功
> TXOK = 1：发送成功

TME(Transmit mailbox empty)：发送邮箱空

> TME = 0：说明当前邮箱是占用状态
> TME = 1：说明当前邮箱是空置状态

TXRQ(Transmit mailbox request) ：发送请求控制位

> TXRQ = 0：表示未产生这个发送请求
> TXRQ = 1：表示产生这个发送请求

NART(No automatic ewtransmission) ：禁止自动重传

> NART = 0：表示使用自动重传
> NART = 1：表示禁止自动重传
> 使用自动重传，发送失败的报文就会回到预定状态
> 禁止自动重传，发送失败后，直接回到空置状态

ABRQ(Abort request)：中止发送

> ABRQ = 1：中止发送

TXFP(Transmit FIFO priority)：发送优先级

> TXFP = 0：优先级由报文标识符来决定，标识符值小的先发送（标识符值相等时，邮箱号小的报文先发送）
> TXFP = 1：优先级由发送请求的顺序来决定，先请求的先发送

RFLM(Receive FIFO locked mode)：接收FIFO锁定模式

> RFLM = 0：禁用FIFO锁定，FIFO溢出时，FIFO中最后收到的报文被新报文覆盖
> RFLM = 1：接收FIFO锁定，FIFO溢出时，新收到的报文会被丢弃

#### 接受过程

基本流程：接收到一个报文→匹配过滤器进入FIFO 0 或FIFO 1→CPU读取

![](图片/CAN接收基本流程.png)

FMP(FIFO message pending)：报文数目

FOVR(FIFO overrun) ：FIFO溢出标志位

> FOVR = 0：未溢出状态
> FOVR = 1：溢出状态

RFOM(Release FIFO output mailbox)：释放邮箱

> RFOM = 1：释放邮箱

#### 标识符过滤器

每个过滤器的核心由两个32位寄存器组成：R1[31:0]和R2[31:0]

FSCx：位宽设置

> FSCx = 0：16位
> FSCx = 1：32位

FBMx：模式设置

> FBMx = 0：屏蔽模式
> FBMx = 1：列表模式

FFAx：关联设置

> FFAx = 0：FIFO 0 
> FFAx = 1：FIFO 1

FACTx：激活设置

> FACTx = 0：禁用
> FACTx = 1：启用

![](图片/CAN标识符过滤器.png)

16位过滤器

| 名称 | STID[10:3] | STID[2:0] | RTR  | IDE  | EXID[17:15] |
| :--: | :--------: | :-------: | :--: | :--: | :---------: |
| 长度 |     8      |     3     |  1   |  1   |      3      |

**RTR：**                              **IDE：**
 **0：数据帧**                      **0：标准格式**      
 **1：遥控帧**                      **1：扩展格式**

**启用屏蔽模式时，在屏蔽寄存器里：**

**0：表示R1里的ID对应位必须一致**
**1：表示R1里的ID对应位1和0均可**

#### 过滤器配置示例


#### 测试模式

* 静默模式：用于分析CAN总线的活动，不会对总线造成影响

* 环回模式：用于自测试，同时发送的报文可以在CAN_TX引脚上检测到

* 环回静默模式：用于热自测试，自测的同时不会影响CAN总线

#### 工作模式

* 初始化模式：用于配置CAN外设，禁止报文的接收和发送

* 正常模式：配置CAN外设后进入正常模式，以便正常接收和发送报文

* 睡眠模式：低功耗，CAN外设时钟停止，可使用软件唤醒或者硬件自动唤醒

* AWUM：置1，自动唤醒，一旦检测到CAN总线活动，硬件就自动清零SLEEP，唤醒CAN外设；置0，手动唤醒，软件清零SLEEP，唤醒CAN外设

  ![](图片/CAN工作模式.png)

SLAK(Sleep ack)：睡眠确认状态位

> SLAK =0 表示硬件没有确认进入睡眠模式
> SLAK =1 表示硬件已确认进入睡眠模式

INAK(Init ack)：初始化确认位

> INAK = 0  表示硬件目前没有确认进入初始化模式
> INAK = 1  表示硬件目前确认进入初始化模式

SLEEP：睡眠模式请求位

> SLEEP = 0：请求退出睡眠
> SLEEP = 1：请求进入睡眠
> **SLEEP置1后，需要等待ACK信号，应答之后SLAK = 1，才确认睡眠**

INRQ(Init request)：初始化请求位

> INRQ = 0：请求退出初始化
> INRQ = 1：请求进入初始化

其他模式进入正常模式，需要等待SYNC信号，SYNC信号表示总线空闲，只有在总线空闲时，才能进入正常模式。

#### 位时间特性

![](图片/位时间特性.png)

①SS段：同步段，固定1Tq
②BS1段：可以配置1~16Tq
③BS2段：可以配置1~4Tq

> 采样点在BS1和BS2段之间
> SJW可以配置1~4Tq

波特率 = APB1时钟频率 / 分频系数 / 一位的Tq数量 
             = 36MHz / (BRP[9:0]+1) / (1 + (TS1[3:0]+1) + (TS2[2:0]+1))

#### 中断

* CAN外设占用4个专用的中断向量
* 发送中断：发送邮箱空时产生
* FIFO 0中断：收到一个报文/FIFO 0满/FIFO 0溢出时产生
* FIFO 1中断：收到一个报文/FIFO 1满/FIFO 1溢出时产生
* 状态改变错误中断：出错/唤醒/进入睡眠时产生

![](图片/CAN中断.png)

#### 时间触发通信

* TTCM：置1，开启时间触发通信功能；置0，关闭时间触发通信功能
* CAN外设内置一个16位的计数器，用于记录时间戳
* TTCM置1后，该计数器在每个CAN位的时间自增一次，溢出后归零
* 每个发送邮箱和接收FIFO都有一个TIME[15:0]寄存器，发送帧SOF时，硬件捕获计数器值到发送邮箱的TIME寄存器，接收帧SOF时，硬件捕获计数器值到接收FIFO的TIME寄存器
* 发送邮箱可配置TGT位，捕获计数器值的同时，也把此值写入到数据帧数据段的最后两个字节，为了使用此功能，DLC必须设置为8

#### 错误处理和离线恢复

* TEC和REC根据错误的情况增加或减少
* ABOM：置1，开启离线自动恢复，进入离线状态后，就自动开启恢复过程；置0，关闭离线自动恢复，软件必须先请求进入然后再退出初始化模式，随后恢复过程才被开启

![](图片/错误处理和离线恢复.png)

### 代码编写

#### 代码编写流程

1、RCC时钟初始化

> 开启CAN引脚的GPIO时钟和CAN1的时钟

2、GPIO初始化

> CAN_TX引脚初始化为复用推挽输出模式
> CAN_RX引脚初始化为上拉输入模式

3、整个CAN外设的初始化

> 利用结构体进行参数配置

4、单独对过滤器进行初始化

>  利用结构体进行参数配置

#### CAN 基本函数

```c
void CAN_DeInit(CAN_TypeDef* CANx);
//恢复缺省配置，用于把CAN配置到默认的复位状态

/* 初始化和配置函数*/ 
uint8_t CAN_Init(CAN_TypeDef* CANx, CAN_InitTypeDef* CAN_InitStruct);
//CAN初始化函数
/*
CAN_Mode                    设置CAN外设的测试模式
    CAN_Mode_Normal              正常模式
	CAN_Mode_LoopBack            环回模式
	CAN_Mode_Silent              静默模式
	CAN_Mode_Silent_LoopBack     环回静默模式
CAN_Prescaler	            配置分频系数              
CAN_BS1                     配置BS1段的Tq数
CAN_BS2                     配置BS2段的Tq数
CAN_SJW                     再同步补偿宽度
CAN_NART                    不自动重传 
CAN_TXFP                    发送邮箱优先级
CAN_RFLM                    FIFO锁定 
CAN_AWUM                    自动唤醒 
CAN_TTCM                    时间通信触发模式
CAN_ABOM                    离线自动恢复  
*/        
void CAN_FilterInit(CAN_FilterInitTypeDef* CAN_FilterInitStruct);
//过滤器初始化函数
/*
CAN_FilterNumber                指定第几个过滤器被初始化
CAN_FilterIdHigh                
CAN_FilterIdLow
CAN_FilterMaskIdHigh
CAN_FilterMaskIdLow
CAN_FilterScale                  选择过滤器位宽
CAN_FilterMode                   选择过滤器模式
	CAN_FilterMode_IdMask           屏蔽模式
	CAN_FilterMode_IdList           列表模式
CAN_FilterFIFOAssignment         配置过滤器关联：进FIFO 0还是FIFO 1 中排队
CAN_FilterActivation             激活
*/

void CAN_StructInit(CAN_InitTypeDef* CAN_InitStruct);
//用于给结构体赋予一个默认值

void CAN_SlaveStartBank(uint8_t CAN_BankNumber);
//用于配置CAN2的起始滤波器号，互联型设备才需要

void CAN_DBGFreeze(CAN_TypeDef* CANx, FunctionalState NewState);
//用于调试时的冻结模式

void CAN_TTComModeCmd(CAN_TypeDef* CANx, FunctionalState NewState);
//用于使能TTCM模式中的TGT位

/* 发送相关函数*/
uint8_t CAN_Transmit(CAN_TypeDef* CANx, CanTxMsg* TxMessage);
//发送一个CAN报文
/*返回值，表示报文存入了哪个邮箱*/
/* 

StdId                        标准ID
ExtId                        拓展ID
IDE                          扩展标志位
	CAN_Id_Standard          	标准格式
	CAN_Id_Extended             拓展格式
RTR                          遥控标志位
	CAN_RTR_Data			 	数据帧
	CAN_RTR_Remote				遥控帧
DLC                          数据段长度
Data                         数据段内容
*/ 

uint8_t CAN_TransmitStatus(CAN_TypeDef* CANx, uint8_t TransmitMailbox);
//获取发送邮箱的状态 
/*
参数为需要检查的邮箱；返回值为此邮箱的状态
CAN_TxStatus_Ok        表示邮箱发送成功
CAN_TxStatus_Failed    表示邮箱发送失败
*/

void CAN_CancelTransmit(CAN_TypeDef* CANx, uint8_t Mailbox);
//取消发送；处于挂号或预定的邮箱，可以置ABRQ为1，取消发送

/*接收相关函数*/
void CAN_Receive(CAN_TypeDef* CANx, uint8_t FIFONumber, CanRxMsg* RxMessage);
//读取接收FIFO的数据

void CAN_FIFORelease(CAN_TypeDef* CANx, uint8_t FIFONumber);
//释放FIFO；置RFOM为1，可以释放邮箱
/*返回值，返回FIFO中排队的报文数目，即获取FMP的值*/
uint8_t CAN_MessagePending(CAN_TypeDef* CANx, uint8_t FIFONumber);
//获取指定FIFO队列里排位的报文数目

/*工作模式相关函数*/
uint8_t CAN_OperatingModeRequest(CAN_TypeDef* CANx, uint8_t CAN_OperatingMode);
//工作模式请求

uint8_t CAN_Sleep(CAN_TypeDef* CANx);
//使指定的CAN进入睡眠模式
/*函数内部执行，INRQ置0，SLEEP置1*/

uint8_t CAN_WakeUp(CAN_TypeDef* CANx);
//使指定的CAN退出睡眠模式，退出后默认是进入正常模式
/*函数内部执行，SLEEP置0*/

/*错误管理相关函数*/
uint8_t CAN_GetLastErrorCode(CAN_TypeDef* CANx);
//获取最近一次的错误码
/*返回值，表示最近一次错误的类型*/

uint8_t CAN_GetReceiveErrorCounter(CAN_TypeDef* CANx);
//获取接收错误计数器，获取REC计数器的值

uint8_t CAN_GetLSBTransmitErrorCounter(CAN_TypeDef* CANx);
//获取发送错误计数器的低8位，获取TEC计数器的值

/*中断和标志位管理函数*/
void CAN_ITConfig(CAN_TypeDef* CANx, uint32_t CAN_IT, FunctionalState NewState);
//中断输出使能

FlagStatus CAN_GetFlagStatus(CAN_TypeDef* CANx, uint32_t CAN_FLAG);
//获取标志位状态

void CAN_ClearFlag(CAN_TypeDef* CANx, uint32_t CAN_FLAG);
//清除标志位

ITStatus CAN_GetITStatus(CAN_TypeDef* CANx, uint32_t CAN_IT);
//获取中断状态

void CAN_ClearITPendingBit(CAN_TypeDef* CANx, uint32_t CAN_IT);
//清除中断挂起位

```

#### CAN函数初始化

```c
void MyCAN_Init(void)
{   
    /*配置GPIO时钟和CAN时钟*/
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_CAN1, ENABLE);
	/*初始化GPIO*/
	GPIO_InitTypeDef GPIO_InitStructure;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
	GPIO_InitStructure.GPIO_Pin = GPIO_Pin_12;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_Init(GPIOA, &GPIO_InitStructure);
	
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
	GPIO_InitStructure.GPIO_Pin = GPIO_Pin_11;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_Init(GPIOA, &GPIO_InitStructure);
	/*若需进中断收发数据，则配置中断函数*/
    /*
    CAN_ITConfig(CAN1, CAN_IT_FMP0, ENABLE);
	
	NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
	
	NVIC_InitTypeDef NVIC_InitStructure;
	NVIC_InitStructure.NVIC_IRQChannel = USB_LP_CAN1_RX0_IRQn;
	NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
	NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
	NVIC_InitStructure.NVIC_IRQChannelSubPriority = 1;
	NVIC_Init(&NVIC_InitStructure);
    
    */
    
    /*初始化CAN*/
	CAN_InitTypeDef CAN_InitStructure;
	CAN_InitStructure.CAN_Mode =/*填入对应参数*/   ;
	CAN_InitStructure.CAN_Prescaler = 48;		//波特率 = 36M / 48 / (1 + 2 + 3) = 125K
	CAN_InitStructure.CAN_BS1 = CAN_BS1_2tq;
	CAN_InitStructure.CAN_BS2 = CAN_BS2_3tq;
	CAN_InitStructure.CAN_SJW = CAN_SJW_2tq;
	CAN_InitStructure.CAN_NART = DISABLE;
	CAN_InitStructure.CAN_TXFP = DISABLE;
	CAN_InitStructure.CAN_RFLM = DISABLE;
	CAN_InitStructure.CAN_AWUM = DISABLE;
	CAN_InitStructure.CAN_TTCM = DISABLE;
	CAN_InitStructure.CAN_ABOM = DISABLE;
	CAN_Init(CAN1, &CAN_InitStructure);
	
    /*CAN过滤器配置*/
	CAN_FilterInitTypeDef CAN_FilterInitStructure;
	CAN_FilterInitStructure.CAN_FilterNumber = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterIdHigh = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterIdLow = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterMaskIdHigh = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterMaskIdLow = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterScale = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterMode = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterFIFOAssignment = /*填入对应参数*/;
	CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;
	CAN_FilterInit(&CAN_FilterInitStructure);
}

```

##### 标识符过滤器配置-16位列表

接收ID为：0x234 , 0x345 , 0x567

**STID[10:3]      STID[2:0]       RTR              IDE        EXID[17:15]**
      **8位       |       3位                 1位     |     1位           3位       |**

```c
	CAN_FilterInitTypeDef CAN_FilterInitStructure;

	CAN_FilterInitStructure.CAN_FilterNumber = 0;

	CAN_FilterInitStructure.CAN_FilterIdHigh = 0x234 << 5;
	CAN_FilterInitStructure.CAN_FilterIdLow = 0x345 << 5;

	CAN_FilterInitStructure.CAN_FilterMaskIdHigh = 0x567 << 5;
	CAN_FilterInitStructure.CAN_FilterMaskIdLow = 0x000 << 5;

	CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_16bit;
	CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdList;
	CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_Filter_FIFO0;
	CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;
	CAN_FilterInit(&CAN_FilterInitStructure);
```

##### 标识符过滤器配置-16位屏蔽

接收ID为：0x200~0x2FF,     0x320~0x32F

**STID[10:3]      STID[2:0]       RTR              IDE        EXID[17:15]**
      **8位       |       3位                 1位     |     1位           3位       |**

**RTR：**                              **IDE：**
 **0：数据帧**                      **0：标准格式**      
 **1：遥控帧**                      **1：扩展格式**

**启用屏蔽模式时，在屏蔽寄存器里：**

**0：表示R1里的ID对应位必须一致**
**1：表示R1里的ID对应位1和0均可**

```c
	CAN_FilterInitTypeDef CAN_FilterInitStructure;
 
	CAN_FilterInitStructure.CAN_FilterNumber = 0;
	
	CAN_FilterInitStructure.CAN_FilterIdHigh = 0x200 << 5;
	CAN_FilterInitStructure.CAN_FilterMaskIdHigh = (0x700 << 5) | 0x10 | 0x8;
	
	CAN_FilterInitStructure.CAN_FilterIdLow = 0x320 << 5;
	CAN_FilterInitStructure.CAN_FilterMaskIdLow = (0x7F0 << 5) | 0x10 | 0x8;
	
	CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_16bit;
	CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdMask;
	CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_Filter_FIFO0;
	CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;
	CAN_FilterInit(&CAN_FilterInitStructure);
```

##### 标识符过滤器配置-32位列表

接收ID为：0x123,   0x12345678

**STID[10:3]      STID[2:0]     EXID[17:13]         EXID[12:5]        EXID[4:0]         IDE        RTR         0**
      **8位           |     3位                 5位           |          8位            |       5位              1位         1位       1位    |**

**RTR：**                              **IDE：**
 **0：数据帧**                      **0：标准格式**      
 **1：遥控帧**                      **1：扩展格式**

```c
	CAN_FilterInitTypeDef CAN_FilterInitStructure;
	CAN_FilterInitStructure.CAN_FilterNumber = 0;
	
	uint32_t ID1 = 0x123 << 21;
	CAN_FilterInitStructure.CAN_FilterIdHigh = ID1 >> 16;
	CAN_FilterInitStructure.CAN_FilterIdLow = ID1;
	
	uint32_t ID2 = (0x12345678u << 3) | 0x4;
	CAN_FilterInitStructure.CAN_FilterMaskIdHigh = ID2 >> 16;
	CAN_FilterInitStructure.CAN_FilterMaskIdLow = ID2;
	
	CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_32bit;
	CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdList;
	CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_Filter_FIFO0;
	CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;
	CAN_FilterInit(&CAN_FilterInitStructure);
```

##### 标识符过滤器配置-32位屏蔽

接收ID为：0x12345600~123456FF

**STID[10:3]      STID[2:0]     EXID[17:13]         EXID[12:5]        EXID[4:0]         IDE        RTR         0**
      **8位           |     3位                 5位           |          8位            |       5位              1位         1位       1位    |**

**RTR：**                              **IDE：**
 **0：数据帧**                      **0：标准格式**      
 **1：遥控帧**                      **1：扩展格式**

**启用屏蔽模式时，在屏蔽寄存器里：**

**0：表示R1里的ID对应位必须一致**
**1：表示R1里的ID对应位1和0均可**

```c
	CAN_FilterInitTypeDef CAN_FilterInitStructure;
	CAN_FilterInitStructure.CAN_FilterNumber = 0;
	
	uint32_t ID = (0x12345600u << 3) | 0x4;
	CAN_FilterInitStructure.CAN_FilterIdHigh = ID >> 16;
	CAN_FilterInitStructure.CAN_FilterIdLow = ID;
	
	uint32_t Mask = (0x1FFFFF00u << 3) | 0x4 | 0x2;
	CAN_FilterInitStructure.CAN_FilterMaskIdHigh = Mask >> 16;
	CAN_FilterInitStructure.CAN_FilterMaskIdLow = Mask;
	
	CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_32bit;
	CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdMask;
	CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_Filter_FIFO0;
	CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;
	CAN_FilterInit(&CAN_FilterInitStructure);
```

##### 只要遥控帧

```c
	CAN_FilterInitTypeDef CAN_FilterInitStructure;
	CAN_FilterInitStructure.CAN_FilterNumber = 0;
	
	uint32_t ID = 0x2;
	CAN_FilterInitStructure.CAN_FilterIdHigh = ID >> 16;
	CAN_FilterInitStructure.CAN_FilterIdLow = ID;
	
	uint32_t Mask = 0x2;
	CAN_FilterInitStructure.CAN_FilterMaskIdHigh = Mask >> 16;
	CAN_FilterInitStructure.CAN_FilterMaskIdLow = Mask;
	
	CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_32bit;
	CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdMask;
	CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_Filter_FIFO0;
	CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;
	CAN_FilterInit(&CAN_FilterInitStructure);
```



#### 发送报文函数

```c
void MyCAN_Transmit(CanTxMsg *TxMessage)
{
	uint8_t TransmitMailbox = CAN_Transmit(CAN1, TxMessage); //获取报文存入的邮箱号
	
	uint32_t Timeout = 0;
	while (CAN_TransmitStatus(CAN1, TransmitMailbox) != CAN_TxStatus_Ok)//等待邮箱发送成功
	{
		Timeout ++;
		if (Timeout > 100000)//防止程序卡死
		{
			break;//跳出循环
		}
	}
}

```

#### 接收报文函数

```c
uint8_t MyCAN_ReceiveFlag(void)
{
	if (CAN_MessagePending(CAN1, CAN_FIFO0) > 0)
	{
		return 1;
	}
	return 0;
}

void MyCAN_Receive(CanRxMsg *RxMessage)
{
	CAN_Receive(CAN1, CAN_FIFO0, RxMessage);
}
```

#### 主函数

```c
#include "stm32f10x.h"                  // Device header
#include "Delay.h"
#include "OLED.h"
#include "Key.h"
#include "MyCAN.h"

uint8_t KeyNum;

CanTxMsg TxMsgArray[] = {
/*   StdId     ExtId         IDE             RTR        DLC         Data[8]          */
	{0x555, 0x00000000, CAN_Id_Standard, CAN_RTR_Data,   4, {0x11, 0x22, 0x33, 0x44}},
	{0x000, 0x12345678, CAN_Id_Extended, CAN_RTR_Data,   4, {0xAA, 0xBB, 0xCC, 0xDD}},
	{0x666, 0x00000000, CAN_Id_Standard, CAN_RTR_Remote, 0, {0x00, 0x00, 0x00, 0x00}},
	{0x000, 0x0789ABCD, CAN_Id_Extended, CAN_RTR_Remote, 0, {0x00, 0x00, 0x00, 0x00}},
};

uint8_t pTxMsgArray = 0;

CanRxMsg RxMsg;

int main(void)
{
	OLED_Init();
	Key_Init();
	MyCAN_Init();
	
	OLED_ShowString(1, 1, " Rx :");
	OLED_ShowString(2, 1, "RxID:");
	OLED_ShowString(3, 1, "Leng:");
	OLED_ShowString(4, 1, "Data:");
	
	while (1)
	{
		KeyNum = Key_GetNum();
		
		if (KeyNum == 1)
		{
			MyCAN_Transmit(&TxMsgArray[pTxMsgArray]);
			
			pTxMsgArray ++;
			if (pTxMsgArray >= sizeof(TxMsgArray) / sizeof(CanTxMsg))
			{
				pTxMsgArray = 0;
			}
		}
		
		if (MyCAN_ReceiveFlag())
		{
			MyCAN_Receive(&RxMsg);
			
			if (RxMsg.IDE == CAN_Id_Standard)
			{
				OLED_ShowString(1, 6, "Std");
				
				OLED_ShowHexNum(2, 6, RxMsg.StdId, 8);
			}
			else if (RxMsg.IDE == CAN_Id_Extended)
			{
				OLED_ShowString(1, 6, "Ext");
				
				OLED_ShowHexNum(2, 6, RxMsg.ExtId, 8);
			}
			
			if (RxMsg.RTR == CAN_RTR_Data)
			{
				OLED_ShowString(1, 10, "Data  ");
				
				OLED_ShowHexNum(3, 6, RxMsg.DLC, 1);
				
				OLED_ShowHexNum(4, 6, RxMsg.Data[0], 2);
				OLED_ShowHexNum(4, 9, RxMsg.Data[1], 2);
				OLED_ShowHexNum(4, 12, RxMsg.Data[2], 2);
				OLED_ShowHexNum(4, 15, RxMsg.Data[3], 2);
			}
			else if (RxMsg.RTR == CAN_RTR_Remote)
			{
				OLED_ShowString(1, 10, "Remote");
				
				OLED_ShowHexNum(3, 6, RxMsg.DLC, 1);
				
				OLED_ShowHexNum(4, 6, 0x00, 2);
				OLED_ShowHexNum(4, 9, 0x00, 2);
				OLED_ShowHexNum(4, 12, 0x00, 2);
				OLED_ShowHexNum(4, 15, 0x00, 2);
			}
		}
	}
}

```

##### 主函数-数据传输-发送部分

```c
#include "stm32f10x.h"                  // Device header
#include "Delay.h"
#include "OLED.h"
#include "Key.h"
#include "MyCAN.h"
#include "Timer.h"

uint8_t KeyNum;

uint8_t TimingFlag;
uint8_t TriggerFlag;
uint8_t RequestFlag;

CanTxMsg TxMsg_Timing = {
	.StdId = 0x100,
	.ExtId = 0x00000000,
	.IDE = CAN_Id_Standard,
	.RTR = CAN_RTR_Data,
	.DLC = 4,
	.Data = {0x11, 0x22, 0x33, 0x44}
};

CanTxMsg TxMsg_Trigger = {
	.StdId = 0x200,
	.ExtId = 0x00000000,
	.IDE = CAN_Id_Standard,
	.RTR = CAN_RTR_Data,
	.DLC = 4,
	.Data = {0x11, 0x22, 0x33, 0x44}
};

CanTxMsg TxMsg_Request = {
	.StdId = 0x300,
	.ExtId = 0x00000000,
	.IDE = CAN_Id_Standard,
	.RTR = CAN_RTR_Data,
	.DLC = 4,
	.Data = {0x11, 0x22, 0x33, 0x44}
};

CanRxMsg RxMsg;

int main(void)
{
	OLED_Init();
	Key_Init();
	MyCAN_Init();
	Timer_Init();
	
	OLED_ShowString(1, 1, "Tx");
	OLED_ShowString(2, 1, "Tim:");
	OLED_ShowString(3, 1, "Tri:");
	OLED_ShowString(4, 1, "Req:");
	
	while (1)
	{
		/*定时发送*/
		if (TimingFlag == 1)
		{
			TimingFlag = 0;
			
			TxMsg_Timing.Data[0] ++;
			TxMsg_Timing.Data[1] ++;
			TxMsg_Timing.Data[2] ++;
			TxMsg_Timing.Data[3] ++;
			
			MyCAN_Transmit(&TxMsg_Timing);
			
			OLED_ShowHexNum(2, 5, TxMsg_Timing.Data[0], 2);
			OLED_ShowHexNum(2, 8, TxMsg_Timing.Data[1], 2);
			OLED_ShowHexNum(2, 11, TxMsg_Timing.Data[2], 2);
			OLED_ShowHexNum(2, 14, TxMsg_Timing.Data[3], 2);
		}
		
		/*触发发送*/
		KeyNum = Key_GetNum();
		if (KeyNum == 1)
		{
			TriggerFlag = 1;
		}
		
		if (TriggerFlag == 1)
		{
			TriggerFlag = 0;
			
			TxMsg_Trigger.Data[0] ++;
			TxMsg_Trigger.Data[1] ++;
			TxMsg_Trigger.Data[2] ++;
			TxMsg_Trigger.Data[3] ++;
			
			MyCAN_Transmit(&TxMsg_Trigger);
			
			OLED_ShowHexNum(3, 5, TxMsg_Trigger.Data[0], 2);
			OLED_ShowHexNum(3, 8, TxMsg_Trigger.Data[1], 2);
			OLED_ShowHexNum(3, 11, TxMsg_Trigger.Data[2], 2);
			OLED_ShowHexNum(3, 14, TxMsg_Trigger.Data[3], 2);
		}
		
		/*请求发送*/
		if (MyCAN_ReceiveFlag())
		{
			MyCAN_Receive(&RxMsg);
			
			if (RxMsg.IDE == CAN_Id_Standard &&
				RxMsg.RTR == CAN_RTR_Remote &&
				RxMsg.StdId == 0x300)
			{
				RequestFlag = 1;
			}
			
			if (RxMsg.IDE == CAN_Id_Standard &&
				RxMsg.RTR == CAN_RTR_Data &&
				RxMsg.StdId == 0x3FF)
			{
				RequestFlag = 1;
			}
		}
		
		if (RequestFlag == 1)
		{
			RequestFlag = 0;
			
			TxMsg_Request.Data[0] ++;
			TxMsg_Request.Data[1] ++;
			TxMsg_Request.Data[2] ++;
			TxMsg_Request.Data[3] ++;
			
			MyCAN_Transmit(&TxMsg_Request);
			
			OLED_ShowHexNum(4, 5, TxMsg_Request.Data[0], 2);
			OLED_ShowHexNum(4, 8, TxMsg_Request.Data[1], 2);
			OLED_ShowHexNum(4, 11, TxMsg_Request.Data[2], 2);
			OLED_ShowHexNum(4, 14, TxMsg_Request.Data[3], 2);
		}
	}
}

void TIM2_IRQHandler(void)
{
	if (TIM_GetITStatus(TIM2, TIM_IT_Update) == SET)
	{
		TimingFlag = 1;
		TIM_ClearITPendingBit(TIM2, TIM_IT_Update);
	}
}

```

##### 主函数-数据传输-接收部分

```c
#include "stm32f10x.h"                  // Device header
#include "Delay.h"
#include "OLED.h"
#include "Key.h"
#include "MyCAN.h"

uint8_t KeyNum;

CanTxMsg TxMsg_Request_Remote = {
	.StdId = 0x300,
	.ExtId = 0x00000000,
	.IDE = CAN_Id_Standard,
	.RTR = CAN_RTR_Remote,
	.DLC = 0,
	.Data = {0x00}
};

CanTxMsg TxMsg_Request_Data = {
	.StdId = 0x3FF,
	.ExtId = 0x00000000,
	.IDE = CAN_Id_Standard,
	.RTR = CAN_RTR_Data,
	.DLC = 0,
	.Data = {0x00}
};

CanRxMsg RxMsg;

int main(void)
{
	OLED_Init();
	Key_Init();
	MyCAN_Init();
	
	OLED_ShowString(1, 1, "Rx");
	OLED_ShowString(2, 1, "Tim:");
	OLED_ShowString(3, 1, "Tri:");
	OLED_ShowString(4, 1, "Req:");
	
	while (1)
	{
		/*请求部分*/
		KeyNum = Key_GetNum();
		if (KeyNum == 1)
		{
			MyCAN_Transmit(&TxMsg_Request_Remote);
		}
		if (KeyNum == 2)
		{
			MyCAN_Transmit(&TxMsg_Request_Data);
		}
		
		/*接收部分*/
		if (MyCAN_ReceiveFlag())
		{
			MyCAN_Receive(&RxMsg);
			
			if (RxMsg.RTR == CAN_RTR_Data)
			{
				/*收到定时数据帧*/
				if (RxMsg.StdId == 0x100 && RxMsg.IDE == CAN_Id_Standard)
				{
					OLED_ShowHexNum(2, 5, RxMsg.Data[0], 2);
					OLED_ShowHexNum(2, 8, RxMsg.Data[1], 2);
					OLED_ShowHexNum(2, 11, RxMsg.Data[2], 2);
					OLED_ShowHexNum(2, 14, RxMsg.Data[3], 2);
				}
				
				/*收到触发数据帧*/
				if (RxMsg.StdId == 0x200 && RxMsg.IDE == CAN_Id_Standard)
				{
					OLED_ShowHexNum(3, 5, RxMsg.Data[0], 2);
					OLED_ShowHexNum(3, 8, RxMsg.Data[1], 2);
					OLED_ShowHexNum(3, 11, RxMsg.Data[2], 2);
					OLED_ShowHexNum(3, 14, RxMsg.Data[3], 2);
				}
				
				/*收到请求数据帧*/
				if (RxMsg.StdId == 0x300 && RxMsg.IDE == CAN_Id_Standard)
				{
					OLED_ShowHexNum(4, 5, RxMsg.Data[0], 2);
					OLED_ShowHexNum(4, 8, RxMsg.Data[1], 2);
					OLED_ShowHexNum(4, 11, RxMsg.Data[2], 2);
					OLED_ShowHexNum(4, 14, RxMsg.Data[3], 2);
				}
			}
		}
	}
}

```

#### 中断函数

```c
void USB_LP_CAN1_RX0_IRQHandler(void)
{
	if (CAN_GetITStatus(CAN1, CAN_IT_FMP0) == SET)
	{
		CAN_Receive(CAN1, CAN_FIFO0, &MyCAN_RxMsg);
		MyCAN_RxFlag = 1;
	}
}
```





















## Unix 时间戳

## WDG看门狗

## FLASH闪存



## PID入门教程

### 一、PID简介

>* PID是**比例（Proportional）**、**积分（Integral）**、**微分（Differential）**的缩写。

> PID是一种闭环控制算法，它动态改变施加到被控对象的输出值（Out），使得被控对象某一物理量的实际值（Actual），能够快速、准确、稳定地跟踪到指定的目标值（Target）。

> PID是一种基于误差（Error）调控的算法，其中规定：误差=目标值-实际值，PID的任务是使误差始终为0。

> PID对被控对象模型要求低，无需建模，即使被控对象内部运作规律不明确，PID也能进行调控。

#### 1.1开环与闭环

> 开环（Open Loop）：控制器单向输出值给被控对象，不获取被控对象的反馈，控制器对被控对象的执行状态不清楚。

> 闭环（Closed Loop）：控制器输出值给被控对象，同时获取被控对象的反馈，控制器知道被控对象的执行状态，可以根据反馈修改输出值以优化控制。

#### 1.2PID公式与系统框图

![](图片/PID公式与系统框图.png)

> 目标值-实际值，结果用error表示
>
> Kp为比例系数，Ti为积分时间常数，Td为微分时间常数
>
> 将Kp乘进去就得到下面的公式

### PID各项系数

#### 比例项 P

 只含有比例项的PID输出值：                                            
$$
out(t)=Kp∗error(t)
$$

* 比例项的输出值仅取决于**当前时刻的误差**，与历史时刻无关。当前存在误差时，比例项输出一个与误差呈正比的值，当前不存在误差时，比例项输出0

* Kp越大，比例项权重越大，系统响应越快，但**超调**也会随之增加纯比例项控制时，系统一般会存在稳态误差，**Kp越大，稳态误差越小**

  > 什么是稳态误差？为什么会有稳态误差？

##### 稳态误差

* PID稳态误差：系统进入稳态时，实际值和目标值存在始终一个稳定的差值稳态
* 误差产生原因：纯比例项控制时，若误差为0，则比例项结果也为0。被控对象输入0时，一般会自发地**向一个方向偏移**，产生误差。产生误差后，误差非0，比例项负反馈调控输出，当**调控输出力度**和**自发偏移力度**相同时，系统达到稳态
* 判断是否会产生稳态误差：给被控对象输入0，判断被控对象会不会自发偏移
* 判断稳态误差的方向：给被控对象输入0，自发偏移方向即为稳态误差方向

> 电机定速控制的实验，产生的稳态误差，实际值都是小于目标值的。

#### 积分项 I

含有比例项和积分项的PID输出值：
$$
out(t)=K_p∗error(t)+K_i∗∫_0^terror(t)dt
$$
​    ——>PI控制器

> P项是，error*系数K，只表示当前时刻的一个驱动力
>
> I项是，error*系数K再积分，意思是每次的驱动力，都会累加到上次驱动力的结果上

* 积分项的输出值取决于0~t所有时刻误差的积分，与历史时刻有关。积分项将历史所有时刻的误差累积，乘上积分项系数Ki后作为积分项输出值

  > 每次进行PID调控时，积分项都读取当前的error，然后累加到之前所有的error之和上。

* **积分项用于弥补纯比例项产生的稳态误差**，若系统持续产生误差，则积分项会不断累积误差，直到控制器产生动作，让稳态误差消失

  > 误差为0时，比例项直接输出0，所以此时比例项没有驱动力。但是积分项，误差为0，只是表示积分项的驱动力不再变化，而之前积分项累积的驱动力，不会归0。所以，误差为0时，积分项可以有恒定的驱动力。

* Ki越大，积分项权重越大，稳态误差消失越快，但**系统滞后性**也会随之增加

  > 对于电机控速的例子，只使用积分项控制：
  >
  > 先指定电机正转到指定速度，过一段时间后，积分项累积到了这个正转速度的驱动力，然后突然让电机反转，那么积分项不能立刻输出反抓的驱动力，它必须先负向累积，把正向的驱动力抵消，然后才能反向累积，产生反向的驱动力。

#### 微分项 D

含有比例项、积分项和微分项的PID输出值：
$$
out(t)=K_p∗error(t)+K_i∗∫_0^terror(t)dt+K_d∗derror(t)/dt
$$
——>PID控制器

* 微分项的输出值**取决于当前时刻误差变化的斜率**，与当前时刻附近误差变化的趋势有关。当误差急剧变化时，微分项会负反馈输出相反的作用力，阻碍误差急剧变化
* 斜率一定程度上反映了误差未来的变化趋势，这使得微分项具有 “预测未来，提前调控”的特性
* **微分项给系统增加阻尼**，可以有效**防止系统超调**，尤其是惯性比较大的系统
* Kd越大，微分项权重越大，系统阻尼越大，但**系统卡顿现象**也会随之增加

### 连续形式PID与离散形式PID公式

* 连续形式PID：

$$
out(t)=K_p∗error(t)+K_i∗∫_0^terror(t)dt+K_d∗derror(t)/dt
$$

* 离散形式PID：

$$
out(k)=K_p∗error(k)+K_i∗T\sum\limits_{j=0}^kerror(j)+K_d∗error(k)−error(k−1)/T
$$

* 若**将T并入Ki 和Kd** ，则：

$$
out(k)=K_p∗error(k)+K_i∗\sum\limits_{j=0}^kerror(j)+K_d∗(error(k)−error(k−1))
$$

#### 连续形式PID离散化示意图 





 ### 位置式PID与增量式PID公式

位置式PID：
$$
out(k)=K_p∗error(k)+K_i∗\sum\limits_{j=0}^kerror(j)+K_d∗(error(k)−error(k−1))
$$
当k=k−1时：
$$
out(k−1)=K_p∗error(k−1)+K_i∗\sum\limits_{j=0}^{k-1}error(j)+K_d∗(error(k−1)−error(k−2))
$$
两式相减，得到增量式PID：		

#### 位置式PID与增量式PID比较

* 位置式PID由**连续形式PID直接离散**得到，每次计算得到的是**全量的输出值**，可以直接给被控对象

  > 位置式PID或者称作全量式PID，位置式PID就是离散PID的基本格式。

* 增量式PID由**位置式PID推导**得到，每次计算得到的是**输出值的增量**，如果直接给被控对象，则需要被控对象内部有积分功能

* 增量式PID也可在控制器内进行积分，然后输出积分后的结果，此时增量式PID与位置式PID整体功能没有区别

  > 例子：在阀门控制中
  >
  > ​        位置式PID：阀门状态30%、阀门状态50%、阀门状态40%等等，每次告知完整的阀门状态
  >
  > ​	增量式PID：阀门加大5%、阀门加大8%、阀门减少2%等等，每次告知阀门状态改变的大小，是基于上一次阀门状态进行的。

* 位置式PID和增量式PID计算时产生的中间变量不同，如果对这些变量加以调节，可以实现不同的特性

如果位置式PID，Kp、Ki、Kd给0，则Out必然为0，电机会停止旋转
但增量式PID，Kp、Ki、Kd给0，只会导致公式计算出来的$\Delta$Out为0，又因为增量式PID是Out += $\Delta$Out，所以 $\Delta$Out为0，只会使Out不再变化，而不会导致Out为0。

总结：当增量式PID暂停控制时，Out可以维持在当前值；当增量式PID启动控制时，它也会在当前Out的基础上，继续执行控制。



根据PID计算的过程，输入乘上系数K，是输出。那么系数K的取值数量级，大概就是输出范围/输入范围。



#### 位置式PID定速控制

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分

			/*获取实际速度值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*此值正比于速度，所以可以表示速度，但它的单位并不是速度的标准单位*/
			/*此处每隔40ms获取一次计次值增量，电机旋转一周的计次值增量约为408*/
			/*因此如果想转换为标准单位，比如转/秒*/
			/*则可将此句代码改成Actual = Encoder_Get() / 408.0 / 0.04;*/
			Actual = Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*误差积分（累加）*/
			/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
			/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
			/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
			if (Ki != 0)				//如果Ki不为0
			{
				ErrorInt += Error0;		//进行误差积分
			}
			else						//否则
			{
				ErrorInt = 0;			//误差积分直接归0
			}
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
```

#### 位置式PID定位置控制

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分
			/*获取实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual += Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*误差积分（累加）*/
			/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
			/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
			/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
			if (Ki != 0)				//如果Ki不为0
			{
				ErrorInt += Error0;		//进行误差积分
			}
			else						//否则
			{
				ErrorInt = 0;			//误差积分直接归0
			}
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
```

#### 增量式PID定速控制

```c
```







#### 增量式PID定位置控制

```c
```



### PID算法改进

* 积分限幅：限制积分的幅度，防止积分深度饱和
* 积分分离：误差小于一个限度才开始积分，反之则去掉积分部分
* 变速积分：根据误差的大小调整积分的速度
* 微分先行：将对误差的微分替换为对实际值的微分
* 不完全微分：给微分项加入一阶惯性单元（低通滤波器）
* 输出偏移：在非0输出时，给输出值加一个固定偏移
* 输入死区：误差小于一个限度时不进行调控

#### 积分限幅

* 要解决的问题：如果执行器因为卡住、断电、损坏等原因不能消除误差，则误差积分会无限制加大，进而达到**深度饱和状态**，此时PID控制器会持续输出最大的调控力，即使后续执行器恢复正常，PID控制器在短时间内也会维持最大的调控力，直到误差积分从深度饱和状态退出
* 积分限幅实现思路：对误差积分或积分项输出进行判断，如果幅值超过指定阈值，则进行限制

> ​     积分饱和只会出现在位置式PID中。因为位置式PID，有单独的积分变量，不加限制的话，可能会过度积分。 
> ​     而增量式PID，输出值兼具积分功能，输出限幅会顺便把积分限幅，所以增量式PID一般不会出先积分饱和的问题

##### 积分限幅程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分
			/*获取实际速度值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*此值正比于速度，所以可以表示速度，但它的单位并不是速度的标准单位*/
			/*此处每隔40ms获取一次计次值增量，电机旋转一周的计次值增量约为408*/
			/*因此如果想转换为标准单位，比如转/秒*/
			/*则可将此句代码改成Actual = Encoder_Get() / 408.0 / 0.04;*/
			Actual = Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*误差积分（累加）*/
			ErrorInt += Error0;
			
			/*积分限幅*/
			if (ErrorInt > 500) {ErrorInt = 500;}		//限制误差积分最大为500
			if (ErrorInt < -500) {ErrorInt = -500;}		//限制误差积分最小为-500
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			/*电机标志位模拟电机正常运行或者故障*/
			Motor_SetPWM(Out);			//正常将Out值赋值给电机PWM

		}
```



#### 积分分离

* 要解决的问题：积分项作用一般位于调控后期，用来消除持续的误差，调控前期一般误差较大且不需要积分项作用，如果此时仍然进行积分，则调控进行到后期时，积分项可能已经累积了过大的调控力，这会导致超调
* 积分分离实现思路：对误差大小进行判断，如果误差绝对值小于指定阈值，则加入积分项作用，反之，则直接将误差积分清零或不加入积分项作用

> 定位置控制时：
>           实际值和目标值之间有比较小的误差，这个误差产生的原因是：误差太小，误差×Kp是P项输出的力，这个力太小而无法驱动电机转动；
>           电机受外力而发生位置变化，固定位置的力并不是很强，误差是持续产生的，但是误差比较小，误差×Kp是P项输出的力，光依靠P项的调控力，不足以对抗外力，使转盘位置回正。
>        所以加入积分项后，这两个不足就解决了。
>       但是，改变目标值后，实际值对目标值的跟踪出现了非常大的超调，这个现象就是加入积分项后导致的，并且这个超调，无法通过增大Kd来消除。



> ​       为什么定位置加入积分项会出现超调问题呢？而定速控制加入积分项却没有出现超调问题？
>
> ​    定速控制使用PI控制器，如图所示；
>
> ​     定位置控制使用PD控制器或纯P控制器，但是一旦加入I项，波形就会如图所示，必须冲过目标位置，然后在回来与目标值贴合。
> ​     此时定位置控制的积分过程为： 首先，目标大于实际，且误差很大， 此时P项立刻输出正的比较大的力，I项逐渐累积一个正向的力，随后实际值逐渐靠近目标值，直到实际值等于目标值，此时误差为0，P项立刻就不输出力了，I项由于一直在累加正向的力，当实际值等于目标值时，I项刚达到最大的正向驱动力。
> ​    而定位置控制，要想保持位置恒定，是不需要输出力的，由于I项的驱动力，此时实际值必须超过目标值；超过目标后，误差为负，P项立刻输出反向调控力，而I项仍然会输出正向调控力，不过开始反向累积，用于抵消之前累积过大的正向驱动力，当正反积分抵消后，实际值重新和目标值重合。此时P项输出0，I项经过一正一反的累积抵消，也输出0。
>
> 定速控制，在前面一段时间里，虽然I项也累积了很大的力，但最终要维持速度的稳定，需要对抗摩擦力；而这个I项累积的力，正好抵消摩擦力，所以速度会恒定。
>
> 总结：定位置控制，保持位置恒定，不需要输出力；而定速控制，保持速度恒定，需要持续输出力。



##### 积分分离程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分
			/*获取实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual += Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*误差积分+积分分离*/
			if (fabs(Error0) < 50)		//如果当前误差值小于指定的阈值
			{
				ErrorInt += Error0;		//才进行正常的误差积分
			}
			else						//否则，即当前误差值过大
			{
				ErrorInt = 0;			//此时不进行积分，同时把误差积分直接清零
			}
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
		}
```



#### 变速积分

* 要解决的问题：如果积分分离阈值没有设定好，被控对象正好在阈值之外停下来，则此时控制器完全没有积分作用，误差不能消除
* 变速积分实现思路：变速积分是积分分离的升级版，变速积分需要设计一个函数值随误差绝对值增大而减小的函数，函数值作为调整系数，用于调整误差积分的速度或积分项作用的强度

![](图片/变速积分.png)

##### 变速积分程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分
			/*获取实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual += Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*定义一个系数C，表示积分的速度，C的值与误差绝对值大小呈反比，误差绝对值越大，积分速度越慢*/
			float C = 1 / (0.2 * fabs(Error0) + 1);		//根据公式计算得到系数C
			
			/*误差积分*/
			ErrorInt += C * Error0;		//积分的速度由C确定，C的取值范围是0~1
			
			/*注意：变速积分本身没有防止积分饱和的效果，为了避免积分饱和，此处可以再加入积分限幅的逻辑*/
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
```



#### 微分先行

* 要解决的问题：普通PID的微分项对误差进行微分，当**目标值大幅度跳变时**，误差也会瞬间大幅度跳变，这会导致微分项突然输出一个很大的调控力，如果系统的目标值频繁大幅度切换，则此时的微分项不利于系统稳定

* 微分先行实现思路：**将对误差的微分替换为对实际值的微分**

* 普通PID的微分项输出： 
  $$
  dout(k)=K_d∗(error(k)−error(k−1))
  $$

* 微分先行PID的微分项输出： 
  $$
  dout(k)=−K_d∗(actual(k)−actual(k−1))
  $$

  > ​     在目标值切换的瞬间，误差也瞬间增大，这个误差突变对P项和I项没什么影响，但是，对D项是有影响的。
  > ​      D项的输出，取决于误差变化的斜率，斜率越大，D项输出越大。在目标值切换的瞬间，斜率变得非常大，会导致D项瞬间输出一个非常大的正向调控力；当目标值切换结束后，这个误差斜率瞬间又变成一个负的比较大的值，因此D项又会输出一个比较大的反向调控力；最后，误差变化逐渐放缓，斜率逐渐从负的比较大，变化为负的比较小，D项会输出，从反向比较大的调控力变到反向比较小的调控力。
  >
  > ​     在目标值大幅度切换时，D项的输出有两个问题。
  > ​     第一个是，在切换的瞬间，极短的时间内，D项的输出，突然由正的非常大，变成负的比较大。
  > ​    第二个是，D项的设计初衷，是给系统加阻尼，加阻尼，意思是阻碍系统实际值的变化，而实际值是持续变大的，D项的力应该是负向的。但是在目标值切换的瞬间产生的这个力，它是一个正的、非常大的力，这个力是阻尼的反作用，助长了实际值的变大，可能会增加系统的抖动。



#####  微分先行程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分
float DifOut, Actual1;				//微分项输出，上次实际值

			/*获取本次实际位置值和上次实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual1 = Actual;			//获取上次实际值
			Actual += Encoder_Get();	//获取本次实际值
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*误差积分（累加）*/
			/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
			/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
			/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
			if (Ki != 0)				//如果Ki不为0
			{
				ErrorInt += Error0;		//进行误差积分
			}
			else						//否则
			{
				ErrorInt = 0;			//误差积分直接归0
			}
			
			/*PID计算，先得到微分项*/
//			DifOut = Kd * (Error0 - Error1);		//这一句是普通PID的微分项计算公式
			DifOut = - Kd * (Actual - Actual1);		//这一句是微分先行的微分项计算公式
													//计算结果要取负，因为实际值的变化趋势和误差变化趋势相反
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + DifOut;
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
		}
```



#### 不完全微分

* 要解决的问题：传感器获取的实际值经常会受到**噪声干扰**，而PID控制器中的微分项对噪声最为敏感，这些噪声干扰可能会导致**微分项输出抖动**，进而影响系统性能

* 不完全微分实现思路：给微分项加入**一阶惯性单元（低通滤波器）**

* 普通PID的微分项输出：
  $$
  dout(k)=K_d∗(error(k)−error(k−1))
  $$

* 不完全微分PID的微分项输出：
  $$
  dout(k)=(1−α)∗K_d∗(error(k)−error(k−1))+α∗dout(k−1)
  $$

  > ​      Kd∗(error(k)−error(k−1))可以看作是本次的D项输入，而dout(k−1)，就是上一次的D项输出。
  >
  > ​      其中，α参数用于调节滤波强度，取值范围是0~1、
  >
  > ​      一阶惯性单元的通用公式：y(k) = (1-α) ∗ x(k) + α ∗ y(k-1)
  > ​      意思是，输出为本次输入和上次输出的加权平均

##### 不完全微分程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分
float DifOut;						//微分项输出

			/*获取实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual += Encoder_Get();
			
			/*模拟给实际值添加一些噪声干扰*/
			Actual += rand() % 41 - 20;		//使用随机数生成函数rand生成随机数，并将结果限定在-20~20的范围内
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*误差积分（累加）*/
			/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
			/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
			/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
			if (Ki != 0)				//如果Ki不为0
			{
				ErrorInt += Error0;		//进行误差积分
			}
			else						//否则
			{
				ErrorInt = 0;			//误差积分直接归0
			}
			
			/*PID计算，先得到微分项*/
//			DifOut = Kd * (Error0 - Error1);		//这一句是普通PID的微分项计算公式
			
			/*定义一个滤波强度系数a，a的取值范围是0~1，值越大表示滤波作用越强*/
			float a = 0.9;
			DifOut = (1 - a) * Kd * (Error0 - Error1) + a * DifOut;		//这一句是不完全微分的微分项计算公式
			
			/*PID计算*/
			/*使用位置式PID公式，计算得到输出值*/
			Out = Kp * Error0 + Ki * ErrorInt + DifOut;
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
		}
```



#### 输出偏移

* 要解决的问题：对于一些启动需要一定力度的执行器，若输出值较小，执行器可能完全无动作，这可能会引起调控误差，同时会降低系统响应速度

* 输出偏移实现思路：若输出值为0，则正常输出0，不进行调控；若输出值非0，则给输出值加一个**固定偏移**，跳过执行器无动作的阶段

* 输出偏移的PID输出值：

  

##### 输出偏移程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分

/*获取实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual += Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*输入死区*/
			if (fabs(Error0) < 5)		//如果误差绝对值比较小
			{
				Out = 0;				//则直接输出0，不进行调控
			}
			else						//否则，即误差绝对值比较大，下面进行正常的PID调控
			{
				/*误差积分（累加）*/
				/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
				/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
				/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
				if (Ki != 0)				//如果Ki不为0
				{
					ErrorInt += Error0;		//进行误差积分
				}
				else						//否则
				{
					ErrorInt = 0;			//误差积分直接归0
				}
				
				/*PID计算*/
				/*使用位置式PID公式，计算得到输出值*/
				Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
				
				/*输出偏移*/
				if (Out > 0)		//如果输出为正
				{
					Out += 6;		//则直接给输出值加上一个固定偏移
				}
				else if (Out < 0)	//如果输出为负
				{
					Out -= 6;		//则直接给输出值减去一个固定偏移
				}
				else				//输出为0
				{
					Out = 0;		//输出0
				}
			}
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
		}
```



#### 输出死区

* 要解决的问题：在某些系统中，输入的目标值或实际值有**微小的噪声波动**，或者系统有一定的滞后，这些情况可能会导致执行器在**误差很小时频繁调控**，不能最终稳定下来

* 输入死区实现思路：若**误差绝对值小于一个限度**，则固定输出0，不进行调控

* 输入死区的PID输出值：

  

##### 输出死区程序实现

```c
/*定义变量*/
float Target, Actual, Out;			//目标值，实际值，输出值
float Kp, Ki, Kd;					//比例项，积分项，微分项的权重
float Error0, Error1, ErrorInt;		//本次误差，上次误差，误差积分

/*获取实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*计次值增量进行累加，即可得到计次值本身（即实际位置）*/
			/*这里先获取增量，再进行累加，实际上是绕了个弯子*/
			/*如果只需要得到编码器的位置，而不需要得到速度*/
			/*则Encode_Get函数内部的代码可以修改为return TIM_GetCounter(TIM3);直接返回CNT计数器的值*/
			/*修改后，此处代码改为Actual = Encoder_Get();直接得到位置，就不再需要累加了，这样更直接*/
			Actual += Encoder_Get();
			
			/*获取本次误差和上次误差*/
			Error1 = Error0;			//获取上次误差
			Error0 = Target - Actual;	//获取本次误差，目标值减实际值，即为误差值
			
			/*输入死区*/
			if (fabs(Error0) < 5)		//如果误差绝对值比较小
			{
				Out = 0;				//则直接输出0，不进行调控
			}
			else						//否则，即误差绝对值比较大，下面进行正常的PID调控
			{
				/*误差积分（累加）*/
				/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
				/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
				/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
				if (Ki != 0)				//如果Ki不为0
				{
					ErrorInt += Error0;		//进行误差积分
				}
				else						//否则
				{
					ErrorInt = 0;			//误差积分直接归0
				}
				
				/*PID计算*/
				/*使用位置式PID公式，计算得到输出值*/
				Out = Kp * Error0 + Ki * ErrorInt + Kd * (Error0 - Error1);
				
				/*输出偏移*/
				if (Out > 0)		//如果输出为正
				{
					Out += 6;		//则直接给输出值加上一个固定偏移
				}
				else if (Out < 0)	//如果输出为负
				{
					Out -= 6;		//则直接给输出值减去一个固定偏移
				}
				else				//输出为0
				{
					Out = 0;		//输出0
				}
			}
			
			/*输出限幅*/
			if (Out > 100) {Out = 100;}		//限制输出值最大为100
			if (Out < -100) {Out = -100;}	//限制输出值最小为100
			
			/*执行控制*/
			/*输出值给到电机PWM*/
			/*因为此函数的输入范围是-100~100，所以上面输出限幅，需要给Out值限定在-100~100*/
			Motor_SetPWM(Out);
		}
```



### 双环PID

#### 双环PID的基本原理

* 单环PID只能对被控对象的一个物理量进行闭环控制，而当用户需要对被控对象的多个维度物理量（例如：速度、位置、角度等）进行控制时，则需要多个PID控制环路，即多环PID，多个PID串级连接，因此也称作串级PID
* 多环PID相较于单环PID，功能上，可以实现对更多物理量的控制，性能上，可以使系统拥有更高的准确性、稳定性和响应速度

#### 双环PID程序实现





PID.c

```c
#include "stm32f10x.h"                  // Device header
#include "PID.h"

/**
  * 函    数：PID计算及结构体变量值更新
  * 参    数：PID_t * 指定结构体的地址
  * 返 回 值：无
  */
void PID_Update(PID_t *p)
{
	/*获取本次误差和上次误差*/
	p->Error1 = p->Error0;					//获取上次误差
	p->Error0 = p->Target - p->Actual;		//获取本次误差，目标值减实际值，即为误差值
	
	/*外环误差积分（累加）*/
	/*如果Ki不为0，才进行误差积分，这样做的目的是便于调试*/
	/*因为在调试时，我们可能先把Ki设置为0，这时积分项无作用，误差消除不了，误差积分会积累到很大的值*/
	/*后续一旦Ki不为0，那么因为误差积分已经积累到很大的值了，这就导致积分项疯狂输出，不利于调试*/
	if (p->Ki != 0)					//如果Ki不为0
	{
		p->ErrorInt += p->Error0;	//进行误差积分
	}
	else							//否则
	{
		p->ErrorInt = 0;			//误差积分直接归0
	}
	
	/*PID计算*/
	/*使用位置式PID公式，计算得到输出值*/
	p->Out = p->Kp * p->Error0
		   + p->Ki * p->ErrorInt
		   + p->Kd * (p->Error0 - p->Error1);
	
	/*输出限幅*/
	if (p->Out > p->OutMax) {p->Out = p->OutMax;}	//限制输出值最大为结构体指定的OutMax
	if (p->Out < p->OutMin) {p->Out = p->OutMin;}	//限制输出值最小为结构体指定的OutMin
}

```

PID.h

```c
#ifndef __PID_H
#define __PID_H

typedef struct {
	float Target;
	float Actual;
	float Out;
	
	float Kp;
	float Ki;
	float Kd;
	
	float Error0;
	float Error1;
	float ErrorInt;
	
	float OutMax;
	float OutMin;
} PID_t;

void PID_Update(PID_t *p);

#endif

```

main

```c
int16_t Speed, Location;		//速度，位置

/*定义PID结构体变量*/
PID_t Inner = {					//内环PID结构体变量，定义的时候同时给部分成员赋初值
	.Kp = 0.3,					//比例项权重
	.Ki = 0.3,					//积分项权重
	.Kd = 0,					//微分项权重
	.OutMax = 100,				//输出限幅的最大值
	.OutMin = -100,				//输出限幅的最小值
};

PID_t Outer = {					//外环PID结构体变量，定义的时候同时给部分成员赋初值
	.Kp = 0.3,					//比例项权重
	.Ki = 0,					//积分项权重
	.Kd = 0.4,					//微分项权重
	.OutMax = 20,				//输出限幅的最大值
	.OutMin = -20,				//输出限幅的最小值
};

	
		/*内环计次分频*/
		Count1 ++;				//计次自增
		if (Count1 >= 40)		//如果计次40次，则if成立，即if每隔40ms进一次
		{
			Count1 = 0;			//计次清零，便于下次计次
			
			/*获取实际速度值和实际位置值*/
			/*Encoder_Get函数，可以获取两次读取编码器的计次值增量*/
			/*此值正比于速度，所以可以表示速度，但它的单位并不是速度的标准单位*/
			/*此处每隔40ms获取一次计次值增量，电机旋转一周的计次值增量约为408*/
			/*因此如果想转换为标准单位，比如转/秒*/
			/*则可将此句代码改成Speed = Encoder_Get() / 408.0 / 0.04;*/
			Speed = Encoder_Get();		//获取编码器增量，得到实际速度
			Location += Speed;			//实际速度累加，得到实际位置
			
			/*以下进行内环PID控制*/
			
			/*内环获取实际值*/
			Inner.Actual = Speed;		//内环为速度环，实际值为速度值
			
			/*PID计算及结构体变量值更新*/
			PID_Update(&Inner);			//调用封装好的函数，一步完成PID计算和更新
			
			/*内环执行控制*/
			/*内环输出值给到电机PWM*/
			Motor_SetPWM(Inner.Out);
		}
		
		/*外环计次分频*/
		Count2 ++;				//计次自增
		if (Count2 >= 40)		//如果计次40次，则if成立，即if每隔40ms进一次
		{
			Count2 = 0;			//计次清零，便于下次计次
			
			/*以下进行外环PID控制*/
			
			/*外环获取实际值*/
			Outer.Actual = Location;		//外环为位置环，实际值为位置值
			
			/*PID计算及结构体变量值更新*/
			PID_Update(&Outer);			//调用封装好的函数，一步完成PID计算和更新
			
			/*外环执行控制*/
			/*外环的输出值作用于内环的目标值，组成串级PID结构*/
			Inner.Target = Outer.Out;
		}
		

```



## FOC电机算法控制



### AS5600

#### 1.角度读取函数

##### 1.1 `AS5600_ReadRawAngleTwo()`

```c
//AS5600地址存储
#define  RAW_Angle_Hight    0x0C
#define  RAW_Angle_Low    0x0D
#define  AS5600_Address  0x36
#define  AS5600_CPR      4096
//读取AS5600的角度数据 数据范围：0~4096
uint16_t AS5600_ReadRawAngleTwo(void)
{
	uint8_t Hight,Low;		  	    															 	
	IIC_Start();
	IIC_Send_Byte(AS5600_Address<<1);
	IIC_Wait_Ack();
	IIC_Send_Byte(RAW_Angle_Hight);
	IIC_Wait_Ack();
	IIC_Start();
	IIC_Send_Byte((AS5600_Address<<1)+1);
	IIC_Wait_Ack();
	Hight = IIC_Read_Byte(1);
	Low = IIC_Read_Byte(0);
	IIC_Stop();
	
	return ((Hight<<8)+Low);
}
```

##### 1.2读取角度值（`get_Angle_360()`）

**功能**：

- 读取原始角度值(0-4095)
- 转换为0°-360°范围的角度
- **转换原理**：`360/4096 ≈ 0.08789` (每个LSB对应0.08789度)

```c
//读取磁编码器360度值:(0°-360°) 将读取的模拟值转化为角度值
float get_Angle_360(void)//将读取的模拟值转化为角度值
{
	return AS5600_ReadRawAngleTwo() * 0.08789;
	//得到0~360度角度数据需/4096*360         1/（4096*360）=0.08789
}
```

##### 1.3读取弧度值（`get_Angle_2PI()`）

**功能**：

- 读取原始角度值
- 转换为0-2π弧度值(0-6.28)
- **转换原理**：`180/π ≈ 57.32484` (度到弧度的转换系数)

```c
//读取磁编码器归一化弧度值:(0-6.28) 将读取的模拟值转化为弧度值
float get_Angle_2PI(void)//将读取的模拟值转化为弧度值
{
	return AS5600_ReadRawAngleTwo() * 0.08789 / 57.32484;
	//得到0~6.28的弧度值    180/PI = 57.32484
}
```

#### 2.角度累计函数（`get_Angle()`）

**核心功能**：

1. **跨圈检测**：当角度变化量超过80%圆周(0.8*2π)时
   - 正突变(d_angle>0)：圈数减1（从2π跳变到0）
   - 负突变(d_angle<0)：圈数加1（从0跳变到2π）
2. **累计角度计算**：**总角度 = 整圈数×2π + 当前弧度值**
3. **实现无限角度累计**：突破0-2π限制

```c
//磁编码器弧度制角度累计计算:(0-∞)
float get_Angle(void)
{
	float val = get_Angle_2PI();//获取当前弧度值
	float d_angle = val - angle_prev; //角度的变化 = 前一次循环的角度-当前角度
	//计算旋转的圈数
	//通过判断角度变化是否大于80%的一圈(0.8f*6.28318530718f)来判断是否发生了溢出
	//如果发生了溢出,则将full_rotations增加1(如果d_angle小于0)或减少1(如果d_angle大于0)
	if( fabs(d_angle) > (0.8f*6.28318530718f) )
		full_rotations += (d_angle > 0) ? -1 : 1;
	angle_prev = val;
	return (float)full_rotations * 6.28318530718f + angle_prev;
	//圈数转化为角度的弧度值，再加上未转满一圈的部分，就得到了我们的输出角度
    //总角度 = 整圈数 × 2π + 当前弧度值
}
```

#### 3.速度计算函数

##### 3.1磁编码器速度计算（`getVelocity()`）

**关键技术**：

1. **高精度计时**：使用24位SysTick定时器(0xFFFFFF)
2. **时间间隔计算**：
   - 正常情况：`Ts = (prev - curr)/9e6` (假设9MHz时钟)
   - 计数器溢出处理：`Ts = (MAX - curr + prev)/9e6`
3. **角速度计算**：`ω = Δθ / Δt`
4. **异常保护**：无效时间间隔时使用默认1ms

```c
//磁编码器速度计算:(0-∞)
float getVelocity(void)
{
	float Ts, vel=0.0;

	//计算采样时间
	angle_prev_ts = SysTick->VAL;
	if(angle_prev_ts<vel_angle_prev_ts)Ts = (float)(vel_angle_prev_ts - angle_prev_ts)/9*1e-6;
	else
		Ts = (float)(0xFFFFFF - angle_prev_ts + vel_angle_prev_ts)/9*1e-6;
	//快速修复微小溢出
	if(Ts == 0 || Ts > 0.5) Ts = 1e-3f;
	//记录当前角度
	angle_prev_Velocity = get_Angle();
	//变量存储
	vel = (angle_prev_Velocity - vel_angle_prev_Velocity) / Ts;
	//(此时刻的角度-上一时刻的角度)/走过这个角度的时间
	vel_angle_prev_Velocity = angle_prev_Velocity;
	vel_angle_prev_ts = angle_prev_ts;

	return vel;
}
```

##### 3.2 磁编码器速度低通滤波计算(`get_Speed()`)

**功能**：

1. 获取原始角速度
2. 方向处理：`DIR`系数控制正反转
3. 低通滤波：滤除高频噪声
   - 需实现`LowPass_Filter()`函数（一阶RC滤波等）

```c
//磁编码器速度低通滤波计算:(0-∞)
float get_Speed(void) //返回滤波后的速度
{
	//速度原始数据采集
	float vel_M0_orignal=getVelocity(); //获取原始速度
	//原始数据低通滤波
	float vel_M0_flit=LowPass_Filter(DIR*vel_M0_ori); //经过滤波后的速度
	return vel_M0_flit;
}
```

### FOC核心算法

#### 1.全局变量

- **PP**：电机极对数，决定电角度与机械角度的转换关系
- **DIR**：方向校正系数，用于纠正电机旋转方向

```c
int PP=7;	//极对数
int DIR=1;	//无刷电机纠偏旋转方向
```

#### 2.Systick初始化 (`Systick_CountMode`)




```c
void Systick_CountMode(void)
{
	SysTick->LOAD = 0xFFFFFF-1;
	//设置重装载值为 0xFFFFFE (16777214)。
	//原因：SysTick 是 24 位定时器，最大值为 0xFFFFFF；
	//效果：计数器从 0xFFFFFE 递减到 0，然后自动重置为 0xFFFFFE
	SysTick->VAL  = 0;
	//清空当前计数值，写入任何值都会清除计数器，确保计数器从设定的重装载值开始计数
	SysTick->CTRL = SysTick_CTRL_ENABLE_Msk;
	//只设置使能位（最低位）
	//不选择时钟源（默认使用处理器时钟）
	//不使能中断（SysTick_CTRL_TICKINT_Msk 未设置）
	//不启用计数标志（SysTick_CTRL_COUNTFLAG_Msk 未使用）
}
```

#### 3.角度归一化 (`_normalizeAngle`)

**功能**：将任意角度值归一化到[0, 2π)区间，确保角度值在有效范围内。

```c
float _normalizeAngle(float angle)
{
	float a = fmod(angle,2*PI);
	return a >= 0 ? a : (a+ 2*PI);
	//三目运算符。格式：condition ? expr1 : expr2
	//其中,condition式要求值的条件表达式,如果条件成立,则返回 expr1 的值。可以将三目运算符看作if-else的简化形式
}
```



#### 4.电角度计算 (`_electricalAngle`)

**公式**：
           **电角度 = (方向 × 极对数 × 机械角度) - 初始电角度**

- `get_Angle_2PI()`：获取0-2π的机械角度（弧度）
- `zero_electric_angle`：初始电角度偏移（用于电机校准）

```c
float _electricalAngle(void)
{
	return _normalizeAngle((float)(DIR * PP) * get_Angle_2PI()-zero_electric_angle);
}
```



#### 5. 力矩控制 (`setTorque`)

* **输入参数**：
  * `Uq`:决定了给电机施加一个多大的力。(一般给`voltage_power_supply/3`,最大不超过`voltage_power_supply/2`)
  * `angle_el`: 电角度。

* Ua,Ub,Uc每项加入了一个：`voltage_power_supply/2`项，这个是什么呢？

* 这个其实是供电电压/2，比如，如果给板子的供电电压是12V，那么这个`voltage_power_supply/2=12/2=6`,它的存在主要是将生成的Ua,Ub,Uc曲线平移到供电电压的中间，因为原始的Ua,Ub,Uc一个类似正弦曲线的输出形式，会有电压 < 0的部分，**避免产生电压< 0部分**（实际的电路中我们是没办法生成负电压的），因此我们需要把所有的电压都维持在正的情况，这也是为什么我们要将电压平移。
* **总结**：添加V/2偏置将双极性信号转换为单极性（0-V范围）

**关键数学关系**

| 坐标系   | 变换类型 | 公式                                                         |
| :------- | :------- | :----------------------------------------------------------- |
| 旋转(dq) | 反Park   | Uα = -Uq·sinθ           Uβ = Uq·cosθ                         |
| 静止(αβ) | 反Clark  | Ua = Uα + V/2           Ub = (√3·Uβ - Uα)/2 + V/2         Uc = (-Uα - √3·Uβ)/2 + V/2 |

```c
void setTorque(float Uq,float angle_el)
{
	//力矩限幅
	Uq = _constrain(Uq,-voltage_power_supply/2,voltage_power_supply/2); 
	/*float Ud=0;*/
	angle_el = _normalizeAngle(angle_el);
	//帕克逆变换
	Ualpha = -Uq*sin(angle_el);
	Ubeta  = Uq*cos(angle_el); 
	//克拉克逆变换
	Ua = Ualpha + voltage_power_supply/2;
	Ub = (sqrt(3)*Ubeta-Ualpha)/2 + voltage_power_supply/2;
	Uc = (-Ualpha-sqrt(3)*Ubeta)/2 + voltage_power_supply/2;
	//PWM赋值
	setPWM(Ua,Ub,Uc);
}
```

**电压范围说明**

| 参数       | 范围        | 说明           |
| :--------- | :---------- | :------------- |
| Uq         | [-V/2, V/2] | q轴电压指令    |
| Uα, Uβ     | [-V/2, V/2] | 静止坐标系电压 |
| Ua, Ub, Uc | [0, V]      | 三相相电压     |

**`_constrain(amt,low,high)`**

```c
#define _constrain(amt, low, high) ((amt) < (low) ? (low) : ((amt) > (high) ? (high) : (amt)))
```

**功能说明**

1. **作用**：将输入值 `amt` 限制在 `[low, high]` 范围内
2. **逻辑**：
   - 如果 `amt < low`，返回 `low`（下限值）
   - 如果 `amt > high`，返回 `high`（上限值）
   - 如果 `low ≤ amt ≤ high`，返回 `amt` 本身

**等效函数表示**

```c
float constrain(float amt, float low, float high) {
    if (amt < low) return low;
    else if (amt > high) return high;
    else return amt;
}
```

**FOC控制流程**：

1. **输入处理**：

   - 限制q轴电压在±V/2范围内
   - 归一化电角度到[0, 2π)区间

2. **坐标变换**：

   - **反Park变换**：将旋转坐标系(q轴)转换为静止坐标系(αβ)

     ```
     Uα = -Uq × sin(θ)
     Uβ = Uq × cos(θ)
     ```

   - **反Clark变换**：将αβ坐标系转换为三相电压(Ua,Ub,Uc)

     ```
     Ua = Uα + V/2
     Ub = (√3·Uβ - Uα)/2 + V/2
     Uc = (-Uα - √3·Uβ)/2 + V/2
     ```

     *注：添加V/2偏置将双极性信号转换为单极性PWM可输出的范围*

3. **PWM输出**：调用setPWM函数生成三相PWM信号

**关键数学变换图示**

```
力矩控制流程：
  Uq (扭矩指令) 
      │
      ▼
  ┌─────────┐
  │ 反Park变换 │ → [Uα, Uβ]
  └─────────┘
      │
      ▼
  ┌─────────┐
  │ 反Clark变换 │ → [Ua, Ub, Uc]
  └─────────┘
      │
      ▼
  ┌─────────┐
  │  PWM输出 │ → 电机三相驱动
  └─────────┘
```
#### 6. PWM输出 (`setPWM`)

**函数功能**

- 将FOC算法计算出的三相电压值(Ua, Ub, Uc)转换为PWM占空比
- 设置到对应的PWM通道

**关键参数**：

- `voltage_limit`：最大允许相电压, 即10V
- `voltage_power_supply`：电源电压，即12V
- `2400`：PWM计数器的自动重装载值（ARR）

```c
void setPWM(float Ua, float Ub, float Uc) {
    // 电压限幅 [0, voltage_limit]
    Ua = _constrain(Ua, 0.0f, voltage_limit);
    Ub = _constrain(Ub, 0.0f, voltage_limit);
    Uc = _constrain(Uc, 0.0f, voltage_limit);
    
    // 计算占空比 [0,1]     占空比 = 相电压 / 电源电压
    dc_a = _constrain(Ua / voltage_power_supply, 0.0f, 1.0f);
    dc_b = _constrain(Ub / voltage_power_supply, 0.0f, 1.0f);
    dc_c = _constrain(Uc / voltage_power_supply, 0.0f, 1.0f);
    
    // 设置PWM比较值CCR（假设PWM计数器周期为2400）   CCR = 占空比 × ARR
    PWM_SetCompare1(dc_a * 2400);
    PWM_SetCompare2(dc_b * 2400);
    PWM_SetCompare3(dc_c * 2400);
}
```









### SVPWM 扇区判断与矢量作用时间计算表格

#### 1. 扇区判断方法 (N = A + 2B + 4C)

| 条件  | 判断表达式        | 条件说明     | 权重 |
| ----- | ----------------- | ------------ | ---- |
| **A** | Vβ > 0            | β分量正方向  | 1    |
| **B** | (√3·Vα - Vβ) > 0  | 60°方向边界  | 2    |
| **C** | (-√3·Vα - Vβ) > 0 | 300°方向边界 | 4    |

| N值   | A    | B    | C    | 对应扇区 | 角度范围  | 基本矢量             |
| ----- | ---- | ---- | ---- | -------- | --------- | -------------------- |
| **3** | 1    | 1    | 0    | 扇区1    | 0°-60°    | U0(100), U60(110)    |
| **1** | 1    | 0    | 0    | 扇区2    | 60°-120°  | U60(110), U120(010)  |
| **2** | 0    | 1    | 0    | 扇区3    | 120°-180° | U120(010), U180(011) |
| **6** | 0    | 1    | 1    | 扇区4    | 180°-240° | U180(011), U240(001) |
| **4** | 0    | 0    | 1    | 扇区5    | 240°-300° | U240(001), U300(101) |
| **5** | 1    | 0    | 1    | 扇区6    | 300°-360° | U300(101), U0(100)   |
| **0** | 0    | 0    | 0    | 零矢量   | -         | U0(000), U7(111)     |
| **7** | 1    | 1    | 1    | 零矢量   | -         | U0(000), U7(111)     |

#### 2. 非零矢量作用时间计算公式 (Tx, Ty)

| 扇区                    | Tx (时间1)                                                   | Ty (时间2)                                                   | 对应矢量                       | 物理意义                             |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------ | ------------------------------------ |
| **扇区1**<br>(0-60°)    | $\frac{T_{pwm}}{U_{dc}} \left( -\frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | $\frac{T_{pwm}}{U_{dc}} \left( \frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | Tx: U60(110)<br>Ty: U0(100)    | Tx: 60°矢量时间<br>Ty: 0°矢量时间    |
| **扇区2**<br>(60-120°)  | $\frac{T_{pwm}}{U_{dc}} \left( \frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | $-\frac{T_{pwm}}{U_{dc}} \left( \sqrt{3}V_\beta \right)$     | Tx: U60(110)<br>Ty: U120(010)  | Tx: 60°矢量时间<br>Ty: 120°矢量时间  |
| **扇区3**<br>(120-180°) | $-\frac{T_{pwm}}{U_{dc}} \left( -\frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | $\frac{T_{pwm}}{U_{dc}} \left( \sqrt{3}V_\beta \right)$      | Tx: U120(010)<br>Ty: U180(011) | Tx: 120°矢量时间<br>Ty: 180°矢量时间 |
| **扇区4**<br>(180-240°) | $-\frac{T_{pwm}}{U_{dc}} \left( \sqrt{3}V_\beta \right)$     | $\frac{T_{pwm}}{U_{dc}} \left( -\frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | Tx: U180(011)<br>Ty: U240(001) | Tx: 180°矢量时间<br>Ty: 240°矢量时间 |
| **扇区5**<br>(240-300°) | $\frac{T_{pwm}}{U_{dc}} \left( \sqrt{3}V_\beta \right)$      | $-\frac{T_{pwm}}{U_{dc}} \left( \frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | Tx: U240(001)<br>Ty: U300(101) | Tx: 240°矢量时间<br>Ty: 300°矢量时间 |
| **扇区6**<br>(300-360°) | $-\frac{T_{pwm}}{U_{dc}} \left( \frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | $-\frac{T_{pwm}}{U_{dc}} \left( -\frac{3}{2}V_\alpha + \frac{\sqrt{3}}{2}V_\beta \right)$ | Tx: U300(101)<br>Ty: U0(100)   | Tx: 300°矢量时间<br>Ty: 0°矢量时间   |

#### 3. 零矢量时间计算

| 参数           | 公式                                                         | 说明                                  |
| -------------- | ------------------------------------------------------------ | ------------------------------------- |
| **总时间**     | $T_{total} = T_x + T_y$                                      | 两个非零矢量作用时间之和              |
| **零矢量时间** | $T_0 = T_{pwm} - T_{total}$                                  | PWM周期剩余时间                       |
| **过调制处理** | $T_x' = T_x \times \frac{T_{pwm}}{T_{total}}$<br>$T_y' = T_y \times \frac{T_{pwm}}{T_{total}}$ | 当 $T_{total} > T_{pwm}$ 时等比例缩放 |

#### 4. 时间节点计算 (七段式PWM)

| 参数   | 计算公式                    | 物理意义               |
| ------ | --------------------------- | ---------------------- |
| **Ta** | $T_a = \frac{T_0}{4}$       | 第一个零矢量段结束点   |
| **Tb** | $T_b = \frac{T_x}{2} + T_a$ | 第一个有效矢量段结束点 |
| **Tc** | $T_c = \frac{T_y}{2} + T_b$ | 第二个有效矢量段结束点 |

#### 5. 计算实例 (扇区1, 30°方向)

| 参数         | 值                                                           | 计算说明           |
| ------------ | ------------------------------------------------------------ | ------------------ |
| **输入**     | Vα = 100V, Vβ = 57.7V<br>Udc = 300V, Tpwm = 100μs            | 30°方向矢量        |
| **扇区判断** | N = 3 (扇区1)                                                | Vβ>0, (√3·Vα-Vβ)>0 |
| **Tx计算**   | $T_x = \frac{100}{300} \left( -1.5×100 + 0.866×57.7 \right) = -33.3μs$ | U60矢量时间        |
| **Ty计算**   | $T_y = \frac{100}{300} \left( 1.5×100 + 0.866×57.7 \right) = 66.7μs$ | U0矢量时间         |
| **时间节点** | $T_a = \frac{100 - (-33.3+66.7)}{4} = 16.65μs$<br>$T_b = \frac{-33.3}{2} + 16.65 = 0μs$<br>$T_c = \frac{66.7}{2} + 0 = 33.35μs$ | PWM切换点          |

#### 6. 物理意义总结

1. **矢量作用时间原理**：
   - 基于伏秒平衡：$U_{ref} \times T_{pwm} = U_x \times T_x + U_y \times T_y$
   - 每个扇区使用两个相邻基本矢量合成参考矢量
   - Tx和Ty的时间比例决定参考矢量的方向
   - Tx和Ty的时间长度决定参考矢量的大小

2. **公式系数含义**：
   - $\frac{3}{2} = 1.5$：d-q到α-β变换的缩放系数
   - $\frac{\sqrt{3}}{2} ≈ 0.866$：60°方向投影系数
   - $\sqrt{3} ≈ 1.732$：120°方向投影系数

3. **符号处理**：
   - 负值表示矢量作用顺序调整
   - 在后续时间分配步骤中自然处理
   - 最终PWM波形确保正确的矢量合成

此表格提供了完整的SVPWM扇区判断和矢量作用时间计算方法，适用于实时嵌入式系统实现。

## FreeRTOS

### 第9章 任务管理

在本章中，会涉及如下内容：

- FreeRTOS如何给每个任务分配CPU时间
- 如何选择某个任务来运行
- 任务优先级如何起作用
- 任务有哪些状态
- 如何实现任务
- 如何使用任务参数
- 怎么修改任务优先级
- 怎么删除任务
- 怎么实现周期性的任务
- 如何使用空闲任务

#### 9.1 基本概念

对于整个单片机程序，我们称之为application，应用程序。

使用FreeRTOS时，我们可以在application中创建多个任务(task)，有些文档把任务也称为线程(thread)。

![img](https://rtos.100ask.net/assets/image1-d6bc179a.png)

以日常生活为例，比如这个母亲要同时做两件事：

- 喂饭：这是一个任务
- 回信息：这是另一个任务 这可以引入很多概念：
- 任务状态(State)：
  - 当前正在喂饭，它是running状态；另一个"回信息"的任务就是"not running"状态
  - "not running"状态还可以细分：
    - ready：就绪，随时可以运行
    - blocked：阻塞，卡住了，母亲在等待同事回信息
    - suspended：挂起，同事废话太多，不管他了
- 优先级(Priority)
  - 我工作生活兼顾：喂饭、回信息优先级一样，轮流做
  - 我忙里偷闲：还有空闲任务，休息一下
  - 厨房着火了，什么都别说了，先灭火：优先级更高
- 栈(Stack)
  - 喂小孩时，我要记得上一口喂了米饭，这口要喂青菜了
  - 回信息时，我要记得刚才聊的是啥
  - 做不同的任务，这些细节不一样
  - 对于人来说，当然是记在脑子里
  - 对于程序，是记在栈里
  - 每个任务有自己的栈
- 事件驱动
  - 孩子吃饭太慢：先休息一会，等他咽下去了、等他提醒我了，再喂下一口
- 协助式调度(Co-operative Scheduling)
  - 你在给同事回信息
    - 同事说：好了，你先去给小孩喂一口饭吧，你才能离开
    - 同事不放你走，即使孩子哭了你也不能走
  - 你好不容易可以给孩子喂饭了
    - 孩子说：好了，妈妈你去处理一下工作吧，你才能离开
    - 孩子不放你走，即使同事连发信息你也不能走 这涉及很多概念，后续章节详细分析。

#### 9.2 任务创建与删除

##### 9.2.1 什么是任务

在FreeRTOS中，任务就是一个函数，原型如下：

```c
void ATaskFunction( void *pvParameters );
```

要注意的是：

- 这个函数不能返回
- 同一个函数，可以用来创建多个任务；换句话说，多个任务可以运行同一个函数
- 函数内部，尽量使用局部变量：
  - 每个任务都有自己的栈
  - 每个任务运行这个函数时
    - 任务A的局部变量放在任务A的栈里、任务B的局部变量放在任务B的栈里
    - 不同任务的局部变量，有自己的副本
  - 函数使用全局变量、静态变量的话
    - 只有一个副本：多个任务使用的是同一个副本
    - 要防止冲突(后续会讲) 下面是一个示例：

```c
void ATaskFunction( void *pvParameters )
{
	/* 对于不同的任务，局部变量放在任务的栈里，有各自的副本 */
	int32_t lVariableExample = 0;
	
    /* 任务函数通常实现为一个无限循环 */
	for( ;; )
	{
		/* 任务的代码 */
	}

    /* 如果程序从循环中退出，一定要使用vTaskDelete删除自己
     * NULL表示删除的是自己
     */
	vTaskDelete( NULL );
    
    /* 程序不会执行到这里, 如果执行到这里就出错了 */
}
```

##### 9.2.2 创建任务

创建任务时使用的函数如下：

```c
BaseType_t xTaskCreate( TaskFunction_t pxTaskCode, // 函数指针, 任务函数
                        const char * const pcName, // 任务的名字
                        const configSTACK_DEPTH_TYPE usStackDepth, // 栈大小,单位为word,10表示40字节
                        void * const pvParameters, // 调用任务函数时传入的参数
                        UBaseType_t uxPriority,    // 优先级
                        TaskHandle_t * const pxCreatedTask ); // 任务句柄, 以后使用它来操作这个任务
```

参数说明：

| **参数**      | **描述**                                                     |
| ------------- | ------------------------------------------------------------ |
| pvTaskCode    | 函数指针，任务对应的 C 函数。任务应该永远不退出，或者在退出时调用 "vTaskDelete(NULL)"。 |
| pcName        | 任务的名称，仅用于调试目的，FreeRTOS 内部不使用。pcName 的长度为 configMAX_TASK_NAME_LEN。 |
| usStackDepth  | 每个任务都有自己的栈，usStackDepth 指定了栈的大小，单位为 word。例如，如果传入 100，表示栈的大小为 100 word，即 400 字节。最大值为 uint16_t 的最大值。确定栈的大小并不容易，通常是根据估计来设定。精确的办法是查看反汇编代码。 |
| pvParameters  | 调用 pvTaskCode 函数指针时使用的参数：pvTaskCode(pvParameters)。 |
| uxPriority    | 任务的优先级范围为 0~(configMAX_PRIORITIES – 1)。数值越小，优先级越低。如果传入的值过大，xTaskCreate 会将其调整为 (configMAX_PRIORITIES – 1)。 |
| pxCreatedTask | 用于保存 xTaskCreate 的输出结果，即任务的句柄（task handle）。如果以后需要对该任务进行操作，如修改优先级，则需要使用此句柄。如果不需要使用该句柄，可以传入 NULL。 |
| 返回值        | 成功时返回 pdPASS，失败时返回 errCOULD_NOT_ALLOCATE_REQUIRED_MEMORY（失败原因是内存不足）。请注意，文档中提到的失败返回值是 pdFAIL 是不正确的。pdFAIL 的值为 0，而 errCOULD_NOT_ALLOCATE_REQUIRED_MEMORY 的值为 -1。 |

使用静态分配内存的函数如下：

```c
TaskHandle_t xTaskCreateStatic ( 
    TaskFunction_t pxTaskCode,   // 函数指针, 任务函数
    const char * const pcName,   // 任务的名字
    const uint32_t ulStackDepth, // 栈大小,单位为word,10表示40字节
    void * const pvParameters,   // 调用任务函数时传入的参数
    UBaseType_t uxPriority,      // 优先级
    StackType_t * const puxStackBuffer, // 静态分配的栈，就是一个buffer
    StaticTask_t * const pxTaskBuffer // 静态分配的任务结构体的指针，用它来操作这个任务
);
```

相比于使用动态分配内存创建任务的函数，最后2个参数不一样：

| **参数**       | **描述**                                                     |
| -------------- | ------------------------------------------------------------ |
| pvTaskCode     | 函数指针，可以简单地认为任务就是一个C函数。 它稍微特殊一点：永远不退出，或者退出时要调用"vTaskDelete(NULL)" |
| pcName         | 任务的名字，FreeRTOS内部不使用它，仅仅起调试作用。 长度为：configMAX_TASK_NAME_LEN |
| usStackDepth   | 每个任务都有自己的栈，这里指定栈大小。 单位是word，比如传入100，表示栈大小为100 word，也就是400字节。 最大值为uint16_t的最大值。 怎么确定栈的大小，并不容易，很多时候是估计。 精确的办法是看反汇编码。 |
| pvParameters   | 调用pvTaskCode函数指针时用到：pvTaskCode(pvParameters)       |
| uxPriority     | 优先级范围：0~(configMAX_PRIORITIES – 1) 数值越小优先级越低， 如果传入过大的值，xTaskCreate会把它调整为(configMAX_PRIORITIES – 1) |
| puxStackBuffer | 静态分配的栈内存，比如可以传入一个数组， 它的大小是usStackDepth*4。 |
| pxTaskBuffer   | 静态分配的StaticTask_t结构体的指针                           |
| 返回值         | 成功：返回任务句柄； 失败：NULL                              |

##### 9.2.3 示例1: 创建任务

代码为： **05_create_task**

使用动态、静态分配内存的方式，分别创建多个任务：监测遥控器并在LCD上显示、LED闪烁、全彩LED渐变颜色、使用无源蜂鸣器播放音乐。

##### 9.2.4 示例2: 使用任务参数

代码为：06_create_task_use_params

我们说过，多个任务可以使用同一个函数，怎么体现它们的差别？

- 栈不同
- 创建任务时可以传入不同的参数

我们创建2个任务，使用同一个函数，但是在LCD上打印不一样的信息。

```c
struct  DisplayInfo {
    int x;
    int y;
    const char *str;
};
void vTaskFunction( void *pvParameters )
{
	struct  DisplayInfo *info = pvParameters;
	uint32_t cnt = 0;
uint32_t len;
	
	/* 任务函数的主体一般都是无限循环 */
	for( ;; )
	{
		/* 打印任务的信息 */
		len = LCD_PrintString(info->x, info->y, info->str);
		LCD_PrintSignedVal(len+1, info->y, cnt++);

		mdelay(500);
	}
}
```

上述代码中的info来自参数pvParameters，pvParameters来自哪里？创建任务时传入的。

代码如下：

- 使用xTaskCreate创建任务时，第4个参数就是pvParameters
- 不同的任务，pvParameters不一样

```c
/* 使用同一个函数创建不同的任务 */
  xTaskCreate(LcdPrintTask, "task1", 128, &g_Task1Info, osPriorityNormal, NULL);
  xTaskCreate(LcdPrintTask, "task2", 128, &g_Task2Info, osPriorityNormal, NULL);
  xTaskCreate(LcdPrintTask, "task3", 128, &g_Task3Info, osPriorityNormal, NULL);
```

##### 9.2.5 任务的删除

删除任务时使用的函数如下：

```c
void vTaskDelete( TaskHandle_t xTaskToDelete );
```

参数说明：

| **参数**   | **描述**                                                     |
| ---------- | ------------------------------------------------------------ |
| pvTaskCode | 任务句柄，使用xTaskCreate创建任务时可以得到一个句柄。 也可传入NULL，这表示删除自己。 |

怎么删除任务？举个不好的例子：

- 自杀：vTaskDelete(NULL)
- 被杀：别的任务执行vTaskDelete(pvTaskCode)，pvTaskCode是自己的句柄
- 杀人：执行vTaskDelete(pvTaskCode)，pvTaskCode是别的任务的句柄

##### 9.2.6 示例3: 删除任务

代码为： **07_delete_task**

功能为：当监测到遥控器的Power按键被按下后，删除音乐播放任务。

代码如下：

```c
while (1)
    {
        /* 读取红外遥控器 */
		if (0 == IRReceiver_Read(&dev, &data))
		{		
			if (data == 0xa8) /* play */
			{
				/* 创建播放音乐的任务 */
			  extern void PlayMusic(void *params);
			  if (xSoundTaskHandle == NULL)
			  {
					LCD_ClearLine(0, 0);
					LCD_PrintString(0, 0, "Create Task");
					ret = xTaskCreate(PlayMusic, "SoundTask", 128, NULL, osPriorityNormal, &xSoundTaskHandle);
			  }
			}
			
			else if (data == 0xa2) /* power */
			{
				/* 删除播放音乐的任务 */
				if (xSoundTaskHandle != NULL)
				{
					LCD_ClearLine(0, 0);
					LCD_PrintString(0, 0, "Delete Task");
					vTaskDelete(xSoundTaskHandle);
					PassiveBuzzer_Control(0); /* 停止蜂鸣器 */
					xSoundTaskHandle = NULL;
				}
			}
		}
    }
```

任务运行图：

#### 9.3 任务优先级和Tick

##### 9.3.1 任务优先级

怎么让播放的音乐更动听？提高优先级。

优先级的取值范围是：0~(configMAX_PRIORITIES – 1)，数值越大优先级越高。

FreeRTOS的调度器可以使用2种方法来快速找出优先级最高的、可以运行的任务。使用不同的方法时，configMAX_PRIORITIES 的取值有所不同。

- 通用方法

使用C函数实现，对所有的架构都是同样的代码。对configMAX_PRIORITIES的取值没有限制。但是configMAX_PRIORITIES的取值还是尽量小，因为取值越大越浪费内存，也浪费时间。

configUSE_PORT_OPTIMISED_TASK_SELECTION被定义为0、或者未定义时，使用此方法。

- 架构相关的优化的方法

架构相关的汇编指令，可以从一个32位的数里快速地找出为1的最高位。使用这些指令，可以快速找出优先级最高的、可以运行的任务。使用这种方法时，configMAX_PRIORITIES的取值不能超过32。

configUSE_PORT_OPTIMISED_TASK_SELECTION被定义为1时，使用此方法。

在学习调度方法之前，你只要初略地知道：

- FreeRTOS会确保最高优先级的、可运行的任务，马上就能执行
- 对于相同优先级的、可运行的任务，轮流执行

这无需记忆，就像我们举的例子：

- 厨房着火了，当然优先灭火
- 喂饭、回复信息同样重要，轮流做

##### 9.3.2 Tick

对于同优先级的任务，它们“轮流”执行。怎么轮流？你执行一会，我执行一会。

"一会"怎么定义？

人有心跳，心跳间隔基本恒定。

FreeRTOS中也有心跳，它使用定时器产生固定间隔的中断。这叫Tick、滴答，比如每10ms发生一次时钟中断。

如下图：

- 假设t1、t2、t3发生时钟中断
- 两次中断之间的时间被称为时间片(time slice、tick period)
- 时间片的长度由configTICK_RATE_HZ 决定，假设configTICK_RATE_HZ为100，那么时间片长度就是10ms

![img](https://rtos.100ask.net/assets/image2-81cc3ffe.png)

相同优先级的任务怎么切换呢？请看下图：

- 任务2从t1执行到t2
- 在t2发生tick中断，进入tick中断处理函数：
  - 选择下一个要运行的任务
  - 执行完中断处理函数后，切换到新的任务：任务1
- 任务1从t2执行到t3
- 从图中可以看出，任务运行的时间并不是严格从t1,t2,t3哪里开始

![img](https://rtos.100ask.net/assets/image3-9cf8848b.png)

有了Tick的概念后，我们就可以使用Tick来衡量时间了，比如：

```c
vTaskDelay(2);  // 等待2个Tick，假设configTICK_RATE_HZ=100, Tick周期时10ms, 等待20ms

// 还可以使用pdMS_TO_TICKS宏把ms转换为tick
vTaskDelay(pdMS_TO_TICKS(100));	 // 等待100ms
```

注意，基于Tick实现的延时并不精确，比如vTaskDelay(2)的本意是延迟2个Tick周期，有可能经过1个Tick多一点就返回了。 如下图：

![img](https://rtos.100ask.net/assets/image4-37734d17.png)

使用vTaskDelay函数时，建议以ms为单位，使用pdMS_TO_TICKS把时间转换为Tick。

这样的代码就与configTICK_RATE_HZ无关，即使配置项configTICK_RATE_HZ改变了，我们也不用去修改代码。

##### 9.3.3 示例4: 优先级实验

代码为：08_task_priority 本程序会：提高音乐播放任务的优先级，使用vTaskDelay进行延时。

代码如下：

```c
 while (1)
    {
        /* 读取红外遥控器 */
		if (0 == IRReceiver_Read(&dev, &data))
		{		
			if (data == 0xa8) /* play */
			{
				/* 创建播放音乐的任务 */
			  extern void PlayMusic(void *params);
			  if (xSoundTaskHandle == NULL)
			  {
					LCD_ClearLine(0, 0);
					LCD_PrintString(0, 0, "Create Task");
					ret = xTaskCreate(PlayMusic, "SoundTask", 128, NULL, osPriorityNormal+1, &xSoundTaskHandle);
			  }
			}
			
			else if (data == 0xa2) /* power */
			{
				/* 删除播放音乐的任务 */
				if (xSoundTaskHandle != NULL)
				{
					LCD_ClearLine(0, 0);
					LCD_PrintString(0, 0, "Delete Task");
					vTaskDelete(xSoundTaskHandle);
					PassiveBuzzer_Control(0); /* 停止蜂鸣器 */
					xSoundTaskHandle = NULL;
				}
			}
		}
    }
```

调度情况如下图所示：

##### 9.3.4 修改优先级

使用uxTaskPriorityGet来获得任务的优先级：

```c
UBaseType_t uxTaskPriorityGet( const TaskHandle_t xTask );
```

使用参数xTask来指定任务，设置为NULL表示获取自己的优先级。

使用vTaskPrioritySet 来设置任务的优先级：

```c
void vTaskPrioritySet( TaskHandle_t xTask,
                       UBaseType_t uxNewPriority );
```

使用参数xTask来指定任务，设置为NULL表示获取自己的优先级。

使用vTaskPrioritySet 来设置任务的优先级：

```c
void vTaskPrioritySet( TaskHandle_t xTask,
                       UBaseType_t uxNewPriority );
```

使用参数xTask来指定任务，设置为NULL表示设置自己的优先级；

参数uxNewPriority表示新的优先级，取值范围是0~(configMAX_PRIORITIES – 1)。

#### 9.4 任务状态

以前我们很简单地把任务的状态分为2中：运行(Runing)、非运行(Not Running)。 对于非运行的状态，还可以继续细分，比如前面的FreeRTOS_04_task_priority中：

- Task3执行vTaskDelay后：处于非运行状态，要过3秒种才能再次运行
- Task3运行期间，Task1、Task2也处于非运行状态，但是它们随时可以运行
- 这两种"非运行"状态就不一样，可以细分为：
- 阻塞状态(Blocked)
- 暂停状态(Suspended)
- 就绪状态(Ready)

##### 9.4.1 阻塞状态(Blocked)

在日常生活的例子中，母亲在电脑前跟同事沟通时，如果同事一直没回复，那么母亲的工作就被卡住了、被堵住了、处于阻塞状态(Blocked)。重点在于：母亲在等待。

在FreeRTOS_04_task_priority实验中，如果把任务3中的vTaskDelay调用注释掉，那么任务1、任务2根本没有执行的机会，任务1、任务2被"饿死"了(starve)。

在实际产品中，我们不会让一个任务一直运行，而是使用"事件驱动"的方法让它运行：

- 任务要等待某个事件，事件发生后它才能运行
- 在等待事件过程中，它不消耗CPU资源
- 在等待事件的过程中，这个任务就处于阻塞状态(Blocked)

在阻塞状态的任务，它可以等待两种类型的事件：

- 时间相关的事件
  - 可以等待一段时间：我等2分钟
  - 也可以一直等待，直到某个绝对时间：我等到下午3点
- 同步事件：这事件由别的任务，或者是中断程序产生
  - 例子1：任务A等待任务B给它发送数据
  - 例子2：任务A等待用户按下按键
  - 同步事件的来源有很多(这些概念在后面会细讲)：
    - 队列(queue)
    - 二进制信号量(binary semaphores)
    - 计数信号量(counting semaphores)
    - 互斥量(mutexes)
    - 递归互斥量、递归锁(recursive mutexes)
    - 事件组(event groups)
    - 任务通知(task notifications)

在等待一个同步事件时，可以加上超时时间。比如等待队里数据，超时时间设为10ms：

- 10ms之内有数据到来：成功返回
- 10ms到了，还是没有数据：超时返回

##### 9.4.2 暂停状态(Suspended)

在日常生活的例子中，母亲正在电脑前跟同事沟通，母亲可以暂停：

- 好烦啊，我暂停一会
- 领导说：你暂停一下

FreeRTOS中的任务也可以进入暂停状态，唯一的方法是通过vTaskSuspend函数。函数原型如下：

```c
void vTaskSuspend( TaskHandle_t xTaskToSuspend );
```

参数xTaskToSuspend表示要暂停的任务，如果为NULL，表示暂停自己。

要退出暂停状态，只能由别人来操作：

- 别的任务调用：vTaskResume
- 中断程序调用：xTaskResumeFromISR

实际开发中，暂停状态用得不多。

##### 9.4.3 就绪状态(Ready)

这个任务完全准备好了，随时可以运行：只是还轮不到它。这时，它就处于就绪态(Ready)。

##### 9.4.4 完整的状态转换图

![img](https://rtos.100ask.net/assets/image5-44e16105.png)

#### 9.5 示例5: 任务暂停

代码为：09_task_suspend

本程序会：使用vTaskSuspend暂停音乐播放任务，使用vTaskResume恢复它，实现音乐的暂停播放、继续播放功能。

关键代码如下:

```c
01 while (1)

02 {

03   /* 读取红外遥控器 */

04		if (0 == IRReceiver_Read(&dev, &data))

05		{		

06			if (data == 0xa8) /* play */

07			{

08				/* 创建播放音乐的任务 */

09			 extern void PlayMusic(void *params);

10			 if (xSoundTaskHandle == NULL)

11			 {

12					LCD_ClearLine(0, 0);

13					LCD_PrintString(0, 0, "Create Task");

14					ret = xTaskCreate(PlayMusic, "SoundTask", 128, NULL, osPriorityNormal+1, &xSoundTaskHandle);

15					bRunning = 1;

16			 }

17			 else

18			 {

19				 /* 要么suspend要么resume */

20				 if (bRunning)

21				 {

22					 LCD_ClearLine(0, 0);

23					 LCD_PrintString(0, 0, "Suspend Task");

24					 vTaskSuspend(xSoundTaskHandle);

25					 PassiveBuzzer_Control(0); /* 停止蜂鸣器 */

26					 bRunning = 0;

27				 }

28				 else

29				 {

30					 LCD_ClearLine(0, 0);

31					 LCD_PrintString(0, 0, "Resume Task");

32					 vTaskResume(xSoundTaskHandle);

33					 bRunning = 1;

34				 }

35			 }

36			}

37			

38			else if (data == 0xa2) /* power */

39			{

40				/* 删除播放音乐的任务 */

41				if (xSoundTaskHandle != NULL)

42				{

43					LCD_ClearLine(0, 0);

44					LCD_PrintString(0, 0, "Delete Task");

45					vTaskDelete(xSoundTaskHandle);

46					PassiveBuzzer_Control(0); /* 停止蜂鸣器 */

47					xSoundTaskHandle = NULL;

48				}

49			}

50		}

51  }
```

第1次按下红外遥控器的播放按钮时，执行第14行的代码来创建音乐任务。

后续按下红外遥控器的播放按钮时，要么使用第24行的代码来暂停音乐任务，要么使用第32行的代码来恢复音乐任务。

按下红外遥控器的电源按钮时，执行第46行的代码来删除音乐任务。

#### 9.6 Delay函数

##### 9.6.1 两个Delay函数

有两个Delay函数：

- vTaskDelay：至少等待指定个数的Tick Interrupt才能变为就绪状态
- vTaskDelayUntil：等待到指定的绝对时刻，才能变为就绪态。

这2个函数原型如下：

```c
void vTaskDelay( const TickType_t xTicksToDelay ); /* xTicksToDelay: 等待多少给Tick */

/* pxPreviousWakeTime: 上一次被唤醒的时间
 * xTimeIncrement: 要阻塞到(pxPreviousWakeTime + xTimeIncrement)
 * 单位都是Tick Count
 */
BaseType_t xTaskDelayUntil( TickType_t * const pxPreviousWakeTime,
                            const TickType_t xTimeIncrement );
```

下面画图说明：

- 使用vTaskDelay(n)时，进入、退出vTaskDelay的时间间隔至少是n个Tick中断
- 使用xTaskDelayUntil(&Pre, n)时，前后两次退出xTaskDelayUntil的时间至少是n个Tick中断
  - 退出xTaskDelayUntil时任务就进入的就绪状态，一般都能得到执行机会
  - 所以可以使用xTaskDelayUntil来让任务周期性地运行

![img](https://rtos.100ask.net/assets/image6-8f4a665a.png)

##### 9.6.2 示例5: Delay

本节代码为：11_taskdelay。 本程序会比较vTaskDelay和vTaskDelayUntil实际阻塞的时间，并在LCD上打印出来。

代码如下：

```c
void LcdPrintTask(void *params)
{
	struct TaskPrintInfo *pInfo = params;
	uint32_t cnt = 0;
	int len;
	BaseType_t preTime;
	uint64_t t1, t2;
	
	preTime = xTaskGetTickCount();
	while (1)
	{
		/* 打印信息 */
		if (g_LCDCanUse)
		{
			g_LCDCanUse = 0;
			len = LCD_PrintString(pInfo->x, pInfo->y, pInfo->name);
			len += LCD_PrintString(len, pInfo->y, ":");
			LCD_PrintSignedVal(len, pInfo->y, cnt++);
			g_LCDCanUse = 1;
			mdelay(cnt & 0x3);
		}
		
		t1 = system_get_ns();
		//vTaskDelay(500);  // 500000000
		
		vTaskDelayUntil(&preTime, 500);
		t2 = system_get_ns();
		
		LCD_ClearLine(pInfo->x, pInfo->y+2);
		LCD_PrintSignedVal(pInfo->x, pInfo->y+2, t2-t1);
	}
}
```

#### 9.7 空闲任务及其钩子函数

##### 9.7.1 介绍

空闲任务(Idle任务)的作用之一：释放被删除的任务的内存。

除了上述目的之外，为什么必须要有空闲任务？一个良好的程序，它的任务都是事件驱动的：平时大部分时间处于阻塞状态。有可能我们自己创建的所有任务都无法执行，但是调度器必须能找到一个可以运行的任务：所以，我们要提供空闲任务。在使用vTaskStartScheduler()函数来创建、启动调度器时，这个函数内部会创建空闲任务：

- 空闲任务优先级为0：它不能阻碍用户任务运行
- 空闲任务要么处于就绪态，要么处于运行态，永远不会阻塞

空闲任务的优先级为0，这意味着一旦某个用户的任务变为就绪态，那么空闲任务马上被切换出去，让这个用户任务运行。在这种情况下，我们说用户任务"抢占"(pre-empt)了空闲任务，这是由调度器实现的。

要注意的是：如果使用vTaskDelete()来删除任务，那么你就要确保空闲任务有机会执行，否则就无法释放被删除任务的内存。

我们可以添加一个空闲任务的钩子函数(Idle Task Hook Functions)，空闲任务的循环每执行一次，就会调用一次钩子函数。钩子函数的作用有这些：

- 执行一些低优先级的、后台的、需要连续执行的函数
- 测量系统的空闲时间：空闲任务能被执行就意味着所有的高优先级任务都停止了，所以测量空闲任务占据的时间，就可以算出处理器占用率。
- 让系统进入省电模式：空闲任务能被执行就意味着没有重要的事情要做，当然可以进入省电模式了。
- 空闲任务的钩子函数的限制：
- 不能导致空闲任务进入阻塞状态、暂停状态
- 如果你会使用vTaskDelete()来删除任务，那么钩子函数要非常高效地执行。如果空闲任务移植卡在钩子函数里的话，它就无法释放内存。

##### 9.7.2 使用钩子函数的前提

在FreeRTOS\Source\tasks.c中，可以看到如下代码，所以前提就是：

- 把这个宏定义为1：configUSE_IDLE_HOOK
- 实现vApplicationIdleHook函数

![img](https://rtos.100ask.net/assets/image7-53264c3b.png)

#### 9.8 调度算法

##### 9.8.1 重要概念

这些知识在前面都提到过了，这里总结一下。

正在运行的任务，被称为"正在使用处理器"，它处于运行状态。在单处理系统中，任何时间里只能有一个任务处于运行状态。

非运行状态的任务，它处于这3中状态之一：阻塞(Blocked)、暂停(Suspended)、就绪(Ready)。就绪态的任务，可以被调度器挑选出来切换为运行状态，调度器永远都是挑选最高优先级的就绪态任务并让它进入运行状态。

阻塞状态的任务，它在等待"事件"，当事件发生时任务就会进入就绪状态。事件分为两类：时间相关的事件、同步事件。所谓时间相关的事件，就是设置超时时间：在指定时间内阻塞，时间到了就进入就绪状态。使用时间相关的事件，可以实现周期性的功能、可以实现超时功能。同步事件就是：某个任务在等待某些信息，别的任务或者中断服务程序会给它发送信息。怎么"发送信息"？方法很多，有：任务通知(task notification)、队列(queue)、事件组(event group)、信号量(semaphoe)、互斥量(mutex)等。这些方法用来发送同步信息，比如表示某个外设得到了数据。

##### 9.8.2 配置调度算法

所谓调度算法，就是怎么确定哪个就绪态的任务可以切换为运行状态。

通过配置文件FreeRTOSConfig.h的两个配置项来配置调度算法：configUSE_PREEMPTION、configUSE_TIME_SLICING。

还有第三个配置项：configUSE_TICKLESS_IDLE，它是一个高级选项，用于关闭Tick中断来实现省电，后续单独讲解。现在我们假设configUSE_TICKLESS_IDLE被设为0，先不使用这个功能。 调度算法的行为主要体现在两方面：高优先级的任务先运行、同优先级的就绪态任务如何被选中。调度算法要确保同优先级的就绪态任务，能"轮流"运行，策略是"轮转调度"(Round Robin Scheduling)。轮转调度并不保证任务的运行时间是公平分配的，我们还可以细化时间的分配方法。 从3个角度统一理解多种调度算法：

- 可否抢占？高优先级的任务能否优先执行(配置项: configUSE_PREEMPTION)
  - 可以：被称作"可抢占调度"(Pre-emptive)，高优先级的就绪任务马上执行，下面再细化。
  - 不可以：不能抢就只能协商了，被称作"合作调度模式"(Co-operative Scheduling)
    - 当前任务执行时，更高优先级的任务就绪了也不能马上运行，只能等待当前任务主动让出CPU资源。
    - 其他同优先级的任务也只能等待：更高优先级的任务都不能抢占，平级的更应该老实点
- 可抢占的前提下，同优先级的任务是否轮流执行(配置项：configUSE_TIME_SLICING)
  - 轮流执行：被称为"时间片轮转"(Time Slicing)，同优先级的任务轮流执行，你执行一个时间片、我再执行一个时间片
  - 不轮流执行：英文为"without Time Slicing"，当前任务会一直执行，直到主动放弃、或者被高优先级任务抢占
- 在"可抢占"+"时间片轮转"的前提下，进一步细化：空闲任务是否让步于用户任务(配置项：configIDLE_SHOULD_YIELD)
  - 空闲任务低人一等，每执行一次循环，就看看是否主动让位给用户任务
  - 空闲任务跟用户任务一样，大家轮流执行，没有谁更特殊 列表如下：

| **配置项**              | **A** | **B**  | **C**  | **D**  | **E**    |
| ----------------------- | ----- | ------ | ------ | ------ | -------- |
| configUSE_PREEMPTION    | 1     | 1      | 1      | 1      | 0        |
| configUSE_TIME_SLICING  | 1     | 1      | 0      | 0      | x        |
| configIDLE_SHOULD_YIELD | 1     | 0      | 1      | 0      | x        |
| 说明                    | 常用  | 很少用 | 很少用 | 很少用 | 几乎不用 |

注：

- A：可抢占+时间片轮转+空闲任务让步
- B：可抢占+时间片轮转+空闲任务不让步
- C：可抢占+非时间片轮转+空闲任务让步
- D：可抢占+非时间片轮转+空闲任务不让步
- E：合作调度

##### 9.8.3 示例6: 调度

##### 9.8.4 对比效果: 抢占与否

在 **FreeRTOSConfig.h** 中，定义这样的宏，对比逻辑分析仪的效果：

```c
// 实验1：抢占
##define configUSE_PREEMPTION		1
##define configUSE_TIME_SLICING      1
##define configIDLE_SHOULD_YIELD		1

// 实验2：不抢占
##define configUSE_PREEMPTION		0
##define configUSE_TIME_SLICING      1
##define configIDLE_SHOULD_YIELD		1
```

对比结果为：

- 抢占时：高优先级任务就绪时，就可以马上执行
- 不抢占时：优先级失去意义了，既然不能抢占就只能协商了，图中任务1一直在运行(一点都没有协商精神)，其他任务都无法执行。即使任务3的vTaskDelay已经超时、即使它的优先级更高，都没办法执行。

##### 9.8.5 对比效果: 时间片轮转与否

在 **FreeRTOSConfig.h** 中，定义这样的宏，对比逻辑分析仪的效果：

```c
// 实验1：时间片轮转
##define configUSE_PREEMPTION		1
##define configUSE_TIME_SLICING      1
##define configIDLE_SHOULD_YIELD		1

// 实验2：时间片不轮转
##define configUSE_PREEMPTION		1
##define configUSE_TIME_SLICING      0
##define configIDLE_SHOULD_YIELD		1
```

从下面的对比图可以知道：

- 时间片轮转：在Tick中断中会引起任务切换
- 时间片不轮转：高优先级任务就绪时会引起任务切换，高优先级任务不再运行时也会引起任务切换。可以看到任务3就绪后可以马上执行，它运行完毕后导致任务切换。其他时间没有任务切换，可以看到任务1、任务2都运行了很长时间。

##### 9.8.6 对比效果: 空闲任务让步

在 **FreeRTOSConfig.h** 中，定义这样的宏，对比逻辑分析仪的效果：

```c
// 实验1：空闲任务让步
##define configUSE_PREEMPTION		1
##define configUSE_TIME_SLICING      1
##define configIDLE_SHOULD_YIELD		1

// 实验2：空闲任务不让步
##define configUSE_PREEMPTION		1
##define configUSE_TIME_SLICING      1
##define configIDLE_SHOULD_YIELD		0
```

从下面的对比图可以知道：

- 让步时：在空闲任务的每个循环中，会主动让出处理器，从图中可以看到flagIdelTaskrun的波形很小
- 不让步时：空闲任务跟任务1、任务2同等待遇，它们的波形宽度是差不多的

[在 GitHub 上编辑此页 ](https://github.com/100askTeam/RTOS-Docs/edit/master/docs/zh/FreeRTOS/DShanMCU-F103/chapter9.md)

上次更新: 2024/8/20 10:59:14

贡献者: myj020329, YobeZhou

### 信号量(Semaphore)

#### 二值信号量

​    信号量【满(1)】时，执行获取(Take)操作，成功后信号量值为0【空(0)】；执行释放(Give)操作无效。
​    信号量【空(0)】时，执行释放Give)操作，成功后信号量值为1【满(1)】；执行获取(Take)操作会阻塞。

> 类似于一个标志位，传递执行或者终止操作。

```c
/* 创建一个二进制信号量，返回它的句柄。
 * 此函数内部会分配信号量结构体 
 * 返回值: 返回句柄，非NULL表示成功
 */
SemaphoreHandle_t xSemaphoreCreateBinary( void );

/* 创建一个二进制信号量，返回它的句柄。
 * 此函数无需动态分配内存，所以需要先有一个StaticSemaphore_t结构体，并传入它的指针
 * 返回值: 返回句柄，非NULL表示成功
 */
SemaphoreHandle_t xSemaphoreCreateBinaryStatic( StaticSemaphore_t *pxSemaphoreBuffer );
```

#### 计数信号量





