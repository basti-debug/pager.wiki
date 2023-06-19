We built a hardware, for the LORA Module, Screen and some Buttons [see here](https://github.com/basti-debug/pager/tree/main/pcb)

The board is configured with the help of the E220 [configuration-software](https://www.ebyte.com/en/pdf-down.aspx?id=2461) to the following values: 
![image](https://github.com/basti-debug/pager/assets/84239503/ff37a480-0833-4740-a3f8-2f2c436172ae)


For Configuration it is required to open the pins PR1,PR2,PR3: (which are located on the bottom right corner of every board) 

![image](https://github.com/basti-debug/pager/assets/84239503/deb9a559-2f08-4f01-977d-597ddb4dda54)

The left Pins labeled "LORA config" left side of the module, can be used to use the lora module without the esp, designed mainly for debugging it can be used with the cp2102 usb to ttl module: **Important for direct communication with the module, the pins PR2, PR3 need to be opened, PR1 is required to be shorted.**

![image](https://github.com/basti-debug/pager/assets/84239503/b5213033-c0ba-4f40-8121-1eefa0afb01e)


The Board accommodates pins for external I2C, Power delivery (3.3V) and the Piezo buzzer.  