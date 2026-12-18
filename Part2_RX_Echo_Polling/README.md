# STM32 UART Communication

## Part 2 — UART Reception and Echo (Polling Mode)

### 2.1 Project Overview

This project extends Part 1 to bidirectional UART communication using polling mode.

The STM32 receives characters from the PC, echoes them back, and toggles the onboard PC13 LED upon successful reception.

### Objectives

* Implement UART reception and echo.
* Understand RXNE, polling, and timeout management.
* Analyze the HAL UART reception process.

### 2.2 Hardware Setup

The hardware setup is the same as Part 1, with an additional connection from CH340 TXD to STM32 PA10 for UART reception.

| CH340 | STM32 | Function |
|-------|-------|----------|
| TXD | PA10 | USART1_RX |
| RXD | PA9 | USART1_TX |
| GND | GND | Common Ground |

The STM32 is powered by the ST-Link, while the CH340 is powered through USB.

![Hardware Setup](docs/images/Hardware_Setup.png)

*Figure 1. Hardware setup for bidirectional UART communication.*

### 2.3 UART Configuration

The UART configuration remains unchanged from Part 1.

| Parameter | Setting |
|-----------|---------|
| Peripheral | USART1 |
| Mode | Asynchronous (TX/RX) |
| Baud Rate | 115200 bps |
| Word Length | 8 Bits |
| Parity | None |
| Stop Bits | 1 |
| Hardware Flow Control | None |

Both TX (PA9) and RX (PA10) are enabled.

### 2.4 Software Implementation

Declare a variable to store the received character:

```c
uint8_t rxData;
```

Implement UART reception and echo inside the main loop:

```c
while (1)
{
    if (HAL_UART_Receive(&huart1, &rxData, 1, 1000) == HAL_OK)
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
        HAL_UART_Transmit(&huart1, &rxData, 1, 100);
    }
}
```

**Program Flow**

1. Wait for one byte from the PC with a timeout of 1000 ms.
2. Check whether reception is successful (`HAL_OK`).
3. Toggle the onboard PC13 LED.
4. Echo the received character back to the PC.
5. Repeat the process.

If reception times out, the program returns to the beginning of the loop without toggling the LED or transmitting data.

### 2.5 HAL Driver Analysis

#### 2.5.1 UART State and Initialization

```c
huart->RxState = HAL_UART_STATE_BUSY_RX;

tickstart = HAL_GetTick();

huart->RxXferSize = Size;
huart->RxXferCount = Size;
```

- `RxState`: Tracks the UART reception state.
- `tickstart`: Records the starting time for timeout management.
- `RxXferSize`: Total number of data elements to receive.
- `RxXferCount`: Remaining number of data elements.

#### 2.5.2 Polling and RXNE Flag

```c
UART_WaitOnFlagUntilTimeout(
    huart, UART_FLAG_RXNE, RESET, tickstart, Timeout);
```

The CPU continuously checks the RXNE flag in the USART Status Register (SR).

- RXNE = 0: No new data is available.
- RXNE = 1: Received data is ready to be read.

RXNE is located at bit 5 of USART_SR.

#### 2.5.3 Bit Mask Operation

```c
#define __HAL_UART_GET_FLAG(__HANDLE__, __FLAG__) \
    (((__HANDLE__)->Instance->SR & (__FLAG__)) == (__FLAG__))
```

The HAL driver uses bitwise AND to check a specific flag without affecting other register bits.

For RXNE, the bit mask is `0x0020` (`1U << 5`).

#### 2.5.4 Data Register and Pointer Operation

```c
*pdata8bits =
    (uint8_t)(huart->Instance->DR & (uint8_t)0x00FF);

pdata8bits++;
huart->RxXferCount--;
```

- Read the received data from USART_DR.
- Extract the lower 8 bits using a bit mask.
- Store the data through pointer dereferencing.
- Move the pointer to the next memory location.
- Decrease the remaining reception count.

Reading USART_DR clears the RXNE flag.

#### 2.5.5 Timeout and Overrun Error

The HAL driver checks the elapsed time using:

```c
HAL_GetTick() - Tickstart
```

If the waiting time exceeds the timeout, the reception process returns `HAL_TIMEOUT`.

An Overrun Error (ORE) may occur when new data arrives before the previous data is read.

#### 2.5.6 Reception Completion

```c
huart->RxState = HAL_UART_STATE_READY;

return HAL_OK;
```

After all requested data is received, the HAL driver restores the reception state to READY and returns HAL_OK.

### 2.6 Build and Flash

The project was built using CLion with the STM32CubeCLT toolchain and flashed using OpenOCD and ST-Link.

**Flash Command**

```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
-c "program ./build/Debug/STM32_UART_Communication.elf verify reset exit"
```

The firmware was successfully programmed and verified.

### 2.7 Testing and Results

#### 2.7.1 Serial Terminal

Connect to the CH340 serial port using:

```bash
screen /dev/cu.usbserial-2110 115200
```

#### 2.7.2 Test Results

- Characters entered in the serial terminal were successfully received and echoed back.
- The onboard PC13 LED toggled after each received character.
- Bidirectional UART communication was successfully verified.

![UART Echo Test](docs/images/Test_Result.PNG)

*Figure 2. Successful UART echo test with the onboard PC13 LED turned on.*

#### 2.7.3 Demo Video

The following video demonstrates UART reception, echo, and LED toggling.



https://github.com/user-attachments/assets/e6d133dd-1097-4a3f-a0e4-b82a907d3c7a



### 2.8 Troubleshooting

#### 2.8.1 Unexpected Characters at Startup

Unexpected characters appeared when the serial terminal was first opened.

However, UART reception and echo worked normally during subsequent testing.

The exact cause was not confirmed.

#### 2.8.2 Serial Port Access

The existing screen session was closed before reopening
the serial port to avoid access conflicts.

### 2.9 Conclusion

In this project, I successfully implemented UART reception and echo using polling mode.

I learned how the RXNE flag, data register, pointers, and timeout work in the HAL driver.

Since polling keeps the CPU busy while waiting for data, I will try interrupt mode in the next project.

### 2.10 中文小結

這次主要是在 Part 1 的基礎上增加 RX 功能，讓 STM32 可以接收電腦傳來的資料，再將收到的資料回傳，並透過 LED 的切換確認是否成功接收。

這次也花了一些時間閱讀 HAL Driver 的原始碼，順便複習 C 語言的指標、位元運算和型別轉換，了解這些觀念在韌體中的實際應用。
