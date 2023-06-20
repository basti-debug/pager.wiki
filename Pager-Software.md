With the pager it is possible to send data over LORA to another pager or get incoming messages from lora and forwarding to the windows app.

# How to Use the Pager:

The Pager has 3 Pages which you can nicely can scroll threw with the **left **and **right buttons** on the board.
You can select Items (like sending a message or changing a setting) with the **Enter button**
and scroll threw vertically with the **Return button**.

## Home Page

The first Page, the "Home Page" hosts the current messages, nothing else

![image](https://github.com/basti-debug/pager/assets/84239503/58143dae-3e69-455b-a244-0c5e735094e2)

If a message is displayed, you can clear it with the button in the left top corner of the board. 
With this Button you can also acknowledge incoming Alerts.

Alternatively you can send a ```%``` over the LORA Serial Line, this will also clear the Home Page and acknowledge incoming alerts.
This is defined in the following [code on Line 91](https://github.com/basti-debug/pager/blob/main/pager%20software/screen_pager/screen_pager.ino).

## Settings Menu

Now if you switch to the righthand menu, the settings menu you will see the following settings:

![image](https://github.com/basti-debug/pager/assets/84239503/6de6dcfe-40c5-4c08-a9aa-9336c6ef44d6)

Here it is possible to see the current name of the device and the status of the Bluetooth. 
You can toggle Bluetooth on/off with the previously mentioned Enter button.
When Bluetooth is toggled on, the blue led illuminates.

As of Version v6 of the [Pagers Software](https://github.com/basti-debug/pager/blob/main/pager%20software/screen_pager/screen_pager.ino) it is only possible to use the first toggle, the discoverable toggle is reserved for future use.

The Name of the Pager can be changed in the [Code](https://github.com/basti-debug/pager/blob/main/pager%20software/screen_pager/screen_pager.ino) on Line 136 ```String blname = "pager";``` 

