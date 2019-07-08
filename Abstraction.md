## LED Example(tags: LED_example)

This uses PD0 and PD1. One blinks every 500ms and the other blinks every 1s program. When you run this program. You have to add the driver folder to your project properties include setting!

![LED Test Video](https://github.com/BlaCkinkGJ/Atmega128-SimpleProject-FreeRTOS/blob/master/Video/LED_test.gif)

## USART Example(tags: USART_example)

This uses PD2(RX) and PD3(TX). You can change the options in the `usart.h` and `usart.c`. Unfortunately, this example doesn't support any kinds of the queue which stores your input. So, you have to set your delay time as I do in `main.c` files.

In this example, I use the PL2303HX USB to TTL converter module.

<img src="https://www.deltakit.net/wp-content/uploads/2018/12/PL2303-PL2303HX-USB-To-TTLSerial-Converter-Module-%E2%80%93-5-Pin.jpg" width= 25%>

I recommend the [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/) to communicate with ATMega128 by serial. I think [this site](https://www.techwalla.com/articles/how-to-send-a-serial-command-line) can help you to set up the communication between Putty and ATMega128 machine. If you connect correctly, then you can see the image like below.

![Putty image](https://github.com/BlaCkinkGJ/Atmega128-SimpleProject-FreeRTOS/blob/master/Video/serial.gif)

## Interrupt and Message Queue Example(tags: msg_queue)

This shows how to use the interrupt in ATMega128 with FreeRTOS. Most important things in this repository are below code.

```c
ISR(USART_RX_VECT){
    BaseType_t xHigherPriorityTaskWoken = pdTRUE;
    xQueueSendFromISR(usart_interrupt_queue,
                      (const void *) &USART_UDR,
                      &xHigherPriorityTaskWoken);
    if (xHigherPriorityTaskWoken)
        taskYIELD();
}
```
You need to significantly analyze this part to fully understand this feature.