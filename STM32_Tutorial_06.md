* [참고사이트](https://www.youtube.com/watch?v=34ebHtXamNU&list=PLUaCOzp6U-RqMo-QEJQOkVOl1Us8BNgXk&index=6)

---

### 코드 생성하기

![이미지](STM32_Tutorial_06_Image_01.png)

> CubeMX의 Configuration -> USART2 클릭

![이미지](STM32_Tutorial_06_Image_02.png)

> NVIC Settings -> Enabled 클릭

![이미지](STM32_Tutorial_06_Image_03.png)

> 다시 CubeMX의 Configuration -> NVIC 클릭

![이미지](STM32_Tutorial_06_Image_04.png)

> NVIC Configuration -> Code generation -> USART2 global interrupt 클릭

> Project -> Generate Code

---

### 코드설명

```c
/* Initialize interrupts */
MX_NVIC_Init();
```

> NVIC 관련 Init이 됨을 확인 가능하다.

> 인터럽트 코드를 생성하는 방법은

```c
static void MX_NVIC_Init(void)
{
  /* USART2_IRQn interrupt configuration */
  HAL_NVIC_SetPriority(USART2_IRQn, 0, 0);
  HAL_NVIC_EnableIRQ(USART2_IRQn);
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */
```

> `MX_NVIC_Init`정의 아래부분에 코드를 다음과 같이 추가하면된다.

```c
uint8_t rx2_data;

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if(huart->Instance == USART2)
    {
        HAL_UART_Receive_IT(&huart2, &rx2_data, 1);
        // UART2에 rx2_data에 1바이트 읽어라
    }
}
```

> 정리하자면 외부에서 UART메시지가 들어오면 `HAL_UART_RxCpltCallback`가 호출이 되어 `HAL_UART_Receive_IT` 호출
>
> 마지막으로 인터럽트를 사용하겠다고 선언을 해줘야한다.

```c
// main
HAL_UART_Receive_IT(&huart2, &rx2_data, 1);
// 위 선언을 처음하면 인터럽트로 쓰겠다고 선언하는 부분임.

while(1)
{
    // ...
}
```

---

### UART를 받을시 배열로 받고 싶다면??

```c
uint8_t rx2_data[10];

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if(huart->Instance == USART2)
    {
        HAL_UART_Receive_IT(&huart2, &rx2_data, 10);
        // UART2에 rx2_data에 1바이트 읽어라
    }
}
```