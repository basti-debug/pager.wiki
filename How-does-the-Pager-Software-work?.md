The [Software of the Pager](https://github.com/basti-debug/pager/blob/main/pager%20software/screen_pager/screen_pager.ino) is quite complex, but its easily expandable and customizable. 

# Menu Switching

The Menu Switching was one of the more complex things:
It uses one main function for every Page so: 
```cpp
void menupage(int e1, int e2, int e3, int sc){..}   

```
for the Settings Menu Page, with the first 3 parameters corresponding to the 3 different settings so: Bluetooth (on[1]/off[0]), Discoverable (on[1]/off[0]) and the e3 is for the status of the Bluetooth Module, (0==error, 1==connected, 2==open, 3==closed) with the last 2 variables not correctly implemented as of version 6). The sc variable is the cursor so has 2 states,  1 = Bluetooth selected, 2 = discoverable selected.

```cpp
void sendpage(int cursor){..}
```
with just the cursor 
and:

```cpp
void mainpage(bool read){..}
```

with the parameter read, which is used in combination of the _SWPower_ Button to clear Messages and Alerts.

