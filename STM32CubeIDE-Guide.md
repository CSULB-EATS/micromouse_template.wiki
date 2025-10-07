# STM32CubeIDE Guide  

## Overview  
STM32CubeIDE is used for configuring and programming the Nucleo board.

---

## Setup Steps  
1. Install [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)  
2. Create a new project → “Board Selector” → **Nucleo-F411RE**  
3. Configure I/O pins in `.ioc` file  
4. Generate code → open `main.c`

---

## First Test  
Example: LED toggle using built-in button  
```c
if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);