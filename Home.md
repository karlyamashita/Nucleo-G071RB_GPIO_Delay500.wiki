Welcome to the Nucleo-G071RB_GPIO_Delay500 wiki!

### Objective 
* When **Index** = 0, then PB12 = 0 
  * PA10 = 1 for 500ms and then back to 0
* When **Index** > 0 then PB12 = 1 
  * PA10 is no action
* We use the System Tick so we don't need to duplicate a timer that does the same thing by interrupting every 1ms. No need to recreate the wheel.
  * By using the System Tick and a TimerCallback driver, we avoid using a blocking delay.
### Truth Table
Index | PC13 | PA2 | PA1 |  | PB12 | PA10 |
| --- | --- | --- | --- | --- | --- | --- |
0 | 0 | 0 | 0 | | 0 | 1 for 500ms, then 0
1 | 0 | 0 | 1 |  | 1 | x
2 | 0 | 1 | 0 |  | 1 | x
3 | 0 | 1 | 1 |  | 1 | x
4 | 1 | 0 | 0 |  | 1 | x
5 | 1 | 0 | 1 |  | 1 | x
6 | 1 | 1 | 0 |  | 1 | x
7 | 1 | 1 | 1 |  | 1 | x

### Create Data structure
We represent the input pins in a binary structure to match the look-up table.
```
typedef union
{
	struct
	{
		uint8_t data[2]; // byte 0 is current state, byte 1 is last state
	}Byte;
	struct
	{
		uint8_t pa1:1;
		uint8_t pa2:1;
		uint8_t pc13:1;
		uint8_t :5;
	}Status;
}InputStatus_t;
```
By doing it with this approach, we can use a state machine to control the outputs. This avoids having to use nested if-else to determine the pin states.
```
void GPIO_Check(InputStatus_t *input)
{
	if(input->Byte.data[1] != input->Byte.data[0]) // check for change, else do nothing.
	{
		input->Byte.data[1] = input->Byte.data[0]; // copy current state to last state

		switch(input->Byte.data[0]) // index of truth table
		{
		case 0:
			PB12_Off(); // pin is low
			PA10_On(); // pin is high
			TimerCallbackTimerStart(&timerCallback, PA10_Off, 500, TIMER_NO_REPEAT); // start timer to turn off PA10
			break;
		case 1: // all other case, PA12 is On (high state)
		case 2:
		case 3:
		case 4:
		case 5:
		case 6:
		case 7:
		default:
			PB12_On(); // pin is high
			break;
		}
	}
}
```
## Note: 
* Remember that EXTI inputs need to have **NVIC enabled** in order for HAL callbacks to work.
  * The EXTI pin mode needs to be **External Interrupt Mode with Rising and Falling edge trigger detection**
  * If you have external pull-up resistors on your board, then you don't need to enable pull-ups like I did in the IOC.
* Be sure to check **stm32g0xx_it.c** file for the call to **TimerCallbackTick(&timerCallback)**. 
  * For your STM32 that you're using, you'll need to add the same call in your specific stm32xxxx_it.c file.

