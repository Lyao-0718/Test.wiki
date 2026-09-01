###  任务管理函数

| 函数名称              | 函数原型与参数                                               | 返回值                                                       | 使用示例                                                     |
| :-------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **`xTaskCreate`**     | `BaseType_t xTaskCreate(` `TaskFunction_t pvTaskCode,` // 任务函数名 `const char * const pcName,` // 任务描述名，用于调试 `const configSTACK_DEPTH_TYPE uxStackDepth,` // 任务栈大小 `void *pvParameters,` // 传递给任务的参数 `UBaseType_t uxPriority,` // 任务优先级 `TaskHandle_t *pxCreatedTask` // 返回任务句柄 `)` | - **`pdPASS`**: 创建成功 - **`errCOULD_NOT_ALLOCATE_REQUIRED_MEMORY`**: 堆内存不足 | `c<br>TaskHandle_t xHandle = NULL;<br>xTaskCreate(vTaskCode, "Task1", 128, NULL, 1, &xHandle);<br>` |
| **`vTaskDelete`**     | `void vTaskDelete(` `TaskHandle_t xTask` // 待删除任务的句柄，传NULL则删除自身 `)` | 无                                                           | `c<br>// 删除由xHandle指向的任务<br>vTaskDelete(xHandle);<br>// 删除自身<br>vTaskDelete(NULL);<br>` |
| **`vTaskDelay`**      | `void vTaskDelay(` `TickType_t xTicksToDelay` // 延时的时钟节拍数 `)` | 无                                                           | `c<br>// 阻塞延时100个Tick<br>vTaskDelay(100);<br>// 延时100ms (需configTICK_RATE_HZ为1000)<br>vTaskDelay(pdMS_TO_TICKS(100));<br>` |
| **`vTaskDelayUntil`** | `void vTaskDelayUntil(` `TickType_t *pxPreviousWakeTime,` // 指向上次唤醒时间变量的指针 `TickType_t xTimeIncrement` // 固定的周期时间 `)` | 无                                                           | `c<br>TickType_t xLastWakeTime = xTaskGetTickCount();<br>while(1) {<br> // 任务代码<br> vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(100));<br>}<br>` |

### 队列管理函数

| 函数名称            | 函数原型与参数                                               | 返回值                                                       | 使用示例                                                     |
| :------------------ | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **`xQueueCreate`**  | `QueueHandle_t xQueueCreate(` `UBaseType_t uxQueueLength,` // 队列最大容量 `UBaseType_t uxItemSize` // 每个元素的大小(字节) `)` | - **队列句柄**: 创建成功 - **`NULL`**: 创建失败              | `c<br>// 创建可存5个int的队列<br>QueueHandle_t xQueue = xQueueCreate(5, sizeof(int));<br>` |
| **`xQueueSend`**    | `BaseType_t xQueueSend(` `QueueHandle_t xQueue,` // 目标队列句柄 `const void *pvItemToQueue,` // 待发送数据的指针 `TickType_t xTicksToWait` // 等待队列空间的超时时间 `)` | - **`pdPASS`**: 发送成功 - **`errQUEUE_FULL`**: 发送失败，队列已满 | `c<br>int data = 100;<br>// 发送data到队列，等待10个Tick<br>if(xQueueSend(xQueue, (void*)&data, 10) == pdPASS) {<br> // 发送成功<br>}<br>` |
| **`xQueueReceive`** | `BaseType_t xQueueReceive(` `QueueHandle_t xQueue,` // 目标队列句柄 `void * const pvBuffer,` // 接收数据的缓冲区指针 `TickType_t xTicksToWait` // 等待数据的超时时间 `)` | - **`pdTRUE`**: 接收成功 - **`pdFALSE`**: 接收失败，队列为空 | `c<br>int received = 0;<br>// 从队列接收数据，阻塞等待<br>if(xQueueReceive(xQueue, &received, portMAX_DELAY) == pdTRUE) {<br> // 处理received<br>}<br>` |
| **`vQueueDelete`**  | `void vQueueDelete(` `QueueHandle_t xQueue` // 待删除的队列句柄 `)` | 无                                                           | `c<br>// 删除队列<br>vQueueDelete(xQueue);<br>xQueue = NULL; // 建议置NULL<br>` |

### 信号量与互斥量函数

| 函数名称                       | 函数原型与参数                                               | 返回值                                                   | 使用示例                                                     |
| :----------------------------- | :----------------------------------------------------------- | :------------------------------------------------------- | :----------------------------------------------------------- |
| **`xSemaphoreCreateBinary`**   | `SemaphoreHandle_t xSemaphoreCreateBinary(void)`             | - **信号量句柄**: 创建成功 - **`NULL`**: 创建失败        | `c<br>SemaphoreHandle_t xSemaphore = xSemaphoreCreateBinary();<br>` |
| **`xSemaphoreCreateCounting`** | `SemaphoreHandle_t xSemaphoreCreateCounting(` `UBaseType_t uxMaxCount,` // 最大计数值 `UBaseType_t uxInitialCount` // 初始计数值 `)` | - **信号量句柄**: 创建成功 - **`NULL`**: 创建失败        | `c<br>// 最大计数值5，初始值3<br>SemaphoreHandle_t xSemaphore = xSemaphoreCreateCounting(5, 3);<br>` |
| **`xSemaphoreCreateMutex`**    | `SemaphoreHandle_t xSemaphoreCreateMutex(void)`              | - **互斥量句柄**: 创建成功 - **`NULL`**: 创建失败        | `c<br>SemaphoreHandle_t xMutex = xSemaphoreCreateMutex();<br>` |
| **`xSemaphoreTake`**           | `BaseType_t xSemaphoreTake(` `SemaphoreHandle_t xSemaphore,` // 信号量/互斥量句柄 `TickType_t xTicksToWait` // 等待超时时间 `)` | - **`pdTRUE`**: 获取成功 - **`pdFALSE`**: 获取失败，超时 | `c<br>// 获取互斥量，阻塞等待<br>if(xSemaphoreTake(xMutex, portMAX_DELAY) == pdTRUE) {<br> // 访问共享资源<br> xSemaphoreGive(xMutex); // 释放<br>}<br>` |
| **`xSemaphoreGive`**           | `BaseType_t xSemaphoreGive(` `SemaphoreHandle_t xSemaphore` // 信号量/互斥量句柄 `)` | - **`pdTRUE`**: 释放成功 - **`pdFALSE`**: 释放失败       | `c<br>// 释放信号量<br>xSemaphoreGive(xSemaphore);<br>`      |

### 事件组函数

| 函数名称                  | 函数原型与参数                                               | 返回值                                            | 使用示例                                                     |
| :------------------------ | :----------------------------------------------------------- | :------------------------------------------------ | :----------------------------------------------------------- |
| **`xEventGroupCreate`**   | `EventGroupHandle_t xEventGroupCreate(void)`                 | - **事件组句柄**: 创建成功 - **`NULL`**: 创建失败 | `c<br>EventGroupHandle_t xEventGroup = xEventGroupCreate();<br>` |
| **`xEventGroupSetBits`**  | `EventBits_t xEventGroupSetBits(` `EventGroupHandle_t xEventGroup,` // 事件组句柄 `const EventBits_t uxBitsToSet` // 要置位的事件位 `)` | **设置后的事件组状态** (EventBits_t)              | `c<br>#define BIT0 (1 << 0)<br>// 设置BIT0<br>xEventGroupSetBits(xEventGroup, BIT0);<br>` |
| **`xEventGroupWaitBits`** | `EventBits_t xEventGroupWaitBits(` `EventGroupHandle_t xEventGroup,` // 事件组句柄 `const EventBits_t uxBitsToWaitFor,` // 等待的事件位 `const BaseType_t xClearOnExit,` // 退出时是否清除位 `const BaseType_t xWaitForAllBits,` // 等待所有位还是任一位 `TickType_t xTicksToWait` // 等待超时时间 `)` | **触发等待的事件位** (EventBits_t)                | `c<br>// 等待BIT0和BIT1都被置位，成功后自动清除<br>EventBits_t uxBits = xEventGroupWaitBits(<br> xEventGroup,<br> BIT0 | BIT1,<br> pdTRUE,<br> pdTRUE,<br> portMAX_DELAY);<br>` |

### 任务通知函数

| 函数名称               | 函数原型与参数                                               | 返回值                | 使用示例                                                     |
| :--------------------- | :----------------------------------------------------------- | :-------------------- | :----------------------------------------------------------- |
| **`xTaskNotifyGive`**  | `BaseType_t xTaskNotifyGive(` `TaskHandle_t xTaskToNotify` // 要通知的任务句柄 `)` | 总是返回 `pdPASS`     | `c<br>// 通知由xHandle指向的任务<br>xTaskNotifyGive(xHandle);<br>` |
| **`ulTaskNotifyTake`** | `uint32_t ulTaskNotifyTake(` `BaseType_t xClearCountOnExit,` // 退出时清零(pdTRUE)或减1(pdFALSE) `TickType_t xTicksToWait` // 等待超时时间 `)` | **通知值** (uint32_t) | `c<br>// 等待通知，相当于获取信号量，获取后清零<br>ulTaskNotifyTake(pdTRUE, portMAX_DELAY);<br>` |

### 软件定时器函数

| 函数名称           | 函数原型与参数                                               | 返回值                                             | 使用示例                                                     |
| :----------------- | :----------------------------------------------------------- | :------------------------------------------------- | :----------------------------------------------------------- |
| **`xTimerCreate`** | `TimerHandle_t xTimerCreate(` `const char * const pcTimerName,` // 定时器名称 `TickType_t xTimerPeriodInTicks,` // 定时周期(Tick) `BaseType_t xAutoReload,` // 是否自动重载(pdTRUE/pdFALSE) `void *pvTimerID,` // 定时器ID `TimerCallbackFunction_t pxCallbackFunction` // 回调函数 `)` | - **定时器句柄**: 创建成功 - **`NULL`**: 创建失败  | `c<br>// 创建周期为100ms的自动重载定时器<br>TimerHandle_t xTimer = xTimerCreate(<br> "Timer1", pdMS_TO_TICKS(100), pdTRUE, 0, vTimerCallback);<br>` |
| **`xTimerStart`**  | `BaseType_t xTimerStart(` `TimerHandle_t xTimer,` // 定时器句柄 `TickType_t xTicksToWait` // 等待命令执行的超时时间 `)` | - **`pdPASS`**: 启动成功 - **`pdFALSE`**: 启动失败 | `c<br>// 启动定时器<br>xTimerStart(xTimer, 0);<br>`          |
