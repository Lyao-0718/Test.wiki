# GPIO

## GPIO模式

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

## GPIO基本函数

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

## GPIO初始化

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA,ENABLE);  //开始时钟
	
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0| GPIO_Pin_1;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA,&GPIO_InitStructure);
	
```

## LED驱动函数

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

## 蜂鸣器驱动函数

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