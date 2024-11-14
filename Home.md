Welcome to the Nucleo-G071RB_GPIO_Delay500 wiki!

### Objective 
* When **Index** = 0, then PB12 = 0 
  * PA10 = 1 for 500ms and then back to 0
* When **Index** > 0 then PB12 = 1 
  * PA10 is no action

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