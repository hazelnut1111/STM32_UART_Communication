# STM32 UART Communication

## Part 3 — UART Reception and Echo (Interrupt Mode)

### 3.1 Project Overview

In this project, I changed UART communication from polling mode to interrupt mode.

When I type a character in the serial terminal, the STM32 receives it, toggles the onboard LED, and sends the character back to the terminal.

Unlike Part 2, UART communication is handled by interrupts instead of polling in the main loop.

### 3.2 Project Objectives

* Learn how UART interrupts work.
* Use interrupt-based UART RX and TX.
* Understand interrupt handlers and callback functions.
* Practice debugging with CLion.

### 3.3 Hardware and Software

**Hardware**

* STM32F103C8T6
* ST-Link V2
* CH340 USB-to-TTL adapter
* Breadboard and jumper wires

**Software**

* STM32CubeMX
* STM32CubeCLT
* CLion
* OpenOCD
* macOS Terminal (screen)

**Wiring**

| CH340 | STM32 |
|-------|-------|
| TXD   | PA10 (RX) |
| RXD   | PA9 (TX) |
| GND   | GND |

The wiring is the same as in Part 2.

<img src="docs/images/HW_setup.png" width="500">

*Figure 1. Hardware setup.*

The STM32 is powered by the ST-Link, and the CH340 is powered through USB.

### 3.4 STM32CubeMX Configuration

**USART1 Settings**

| Parameter | Setting |
|-----------|---------|
| Mode | Asynchronous |
| Baud Rate | 115200 |
| Word Length | 8 Bits |
| Parity | None |
| Stop Bits | 1 |
| Hardware Flow Control | None |

#### NVIC Settings

Enable the USART1 global interrupt under NVIC Settings.

* Preemption Priority: 0
* Sub Priority: 0

<img src="docs/images/PIN.png" width="500">

*Figure 2. STM32CubeMX pin configuration.*

The other UART settings remain the same as in Part 2.

### 3.5 Software Implementation

#### 3.5.1 Variable Declaration

```c
static uint8_t rxData;
static uint8_t txData;
```

- `rxData`: Stores the received character.
- `txData`: Stores the character to be transmitted.

Both variables are declared as static to keep them available during interrupt-based communication.

#### 3.5.2 Start UART Reception

```c
HAL_UART_Receive_IT(&huart1, &rxData, 1);
```

This function enables interrupt-based reception for one byte.

Unlike polling mode, it does not wait for data to arrive. The CPU can continue running other tasks.

The main loop remains empty in this project.

#### 3.5.3 UART Receive Callback

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);

        if (huart->gState == HAL_UART_STATE_READY)
        {
            txData = rxData;
            HAL_UART_Transmit_IT(huart, &txData, 1);
        }

        HAL_UART_Receive_IT(huart, &rxData, 1);
    }
}
```

When a character is received:

1. Check if the interrupt comes from USART1.
2. Toggle the onboard LED.
3. Check if UART transmission is ready.
4. Copy the received data and send it back using interrupt mode.
5. Re-enable UART reception for the next character.

Separate RX and TX buffers are used to prevent new received data from directly overwriting the TX buffer.
### 3.6 Interrupt Execution Flow

#### 3.6.1 UART Interrupt Handler

After enabling the USART1 global interrupt in CubeMX,
the following function is generated in `stm32f1xx_it.c`.

```c
void USART1_IRQHandler(void)
{
    HAL_UART_IRQHandler(&huart1);
}
```

When a UART interrupt occurs, the CPU enters
`USART1_IRQHandler()`.

`HAL_UART_IRQHandler()` checks the UART interrupt flags
and handles the corresponding RX or TX event.
#### 3.6.2 Interrupt Execution Flow

```text
PC sends a character
        |
        v
STM32 receives data (RXNE)
        |
        v
USART1_IRQHandler()
        |
        v
HAL_UART_IRQHandler()
        |
        v
HAL_UART_RxCpltCallback()
        |
        +--> Toggle LED
        |
        +--> Start UART TX interrupt (if ready)
        |
        +--> Re-enable UART RX
```

The TX interrupt then handles data transmission.

The CPU returns to the main loop after handling
each interrupt.

#### 3.6.3 Main Loop

```c
while (1)
{
}
```

Unlike polling mode, the main loop does not need to
continuously check for incoming data.

UART reception and transmission are handled by interrupts,
allowing the CPU to perform other tasks in the main loop.
### 3.7 HAL Driver Analysis

During debugging, I checked the following UART states,
flags, and registers in the HAL driver.

| Name | Description |
|------|-------------|
| `gState` | UART transmission state |
| `RxState` | UART reception state |
| `RXNE` | Received data is ready to read |
| `TXE` | Transmit data register is empty |
| `TC` | Transmission is complete |
| `DR` | UART data register |

Inside `UART_Transmit_IT()`, the HAL driver writes
the data from the TX buffer into the data register.

```c
huart->Instance->DR =
    (uint8_t)(*huart->pTxBuffPtr++ & (uint8_t)0x00FF);
```

`HAL_UART_Transmit_IT()` returns `HAL_OK` when the
transmission request is accepted, not when the
transmission is complete.
### 3.8 Build and Flash

The build, flash, and serial terminal setup
are the same as in Part 2.
### 3.9 Experimental Results

- Characters were successfully received and echoed back.
- The onboard LED toggled with each received character.
- UART communication worked without polling in the main loop.

<img src="docs/images/Demo_result.png" width="500">

*Figure 3. Successful UART echo in interrupt mode.*

#### Demo Video



https://github.com/user-attachments/assets/622d0cb5-e135-45e8-9f02-52d266393350



### 3.10 Troubleshooting

#### UART RX Worked but TX Echo Failed

At first, the onboard LED toggled when I typed
a character, but no character was echoed back.

I tried the following steps:

1. Checked the UART configuration and GPIO settings.
2. Tested both polling and interrupt-based transmission.
3. Sent a test message directly from `main()`.
4. Used the CLion debugger to check `gState` and the
   return value of `HAL_UART_Transmit_IT()`.
5. Set breakpoints in the HAL driver to check the
   TX buffer and data register write operation.

The debugger showed that:

- `gState` was `HAL_UART_STATE_READY`.
- `HAL_UART_Transmit_IT()` returned `HAL_OK`.
- The RX and TX buffer values matched.
- The TX interrupt reached the data register write operation.

Finally, I disconnected the power and reconnected
the jumper wires. UART echo then worked normally.

The issue was likely caused by a loose hardware
connection, although the exact connection was not identified.

This experience helped me learn how to use breakpoints,
inspect variables, and separate software problems
from hardware problems.

### 3.11 Polling vs. Interrupt Mode

| Feature | Polling Mode | Interrupt Mode |
|---------|--------------|----------------|
| Data reception | Checks UART status | Triggered by interrupts |
| CPU usage | Waits for data | Can perform other tasks |
| Main loop | Handles UART | Available for other tasks |
| Implementation | Simpler | More complex |

Interrupt mode allows the CPU to perform other tasks
while waiting for incoming data.
