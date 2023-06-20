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


## Button Input Handling

The Button Input is handled the following:
### left/right scrolling
```cpp
if (digitalRead(RIGHT_PIN) == LOW) {  // Scroll Right
    if(selectedMenu >2){}
    else{selectedMenu++;}
  }

  if(digitalRead(LEFT_PIN) == LOW){   // Scroll Left
    if(selectedMenu < 0){}
    else{selectedMenu--;}
  }
```

### Enter Button

```cpp
 // Event when enter is pressed - so setting is changed 
  if(digitalRead(ENTER_PIN) == LOW){ 
    if(selectedMenu == 2){  // When Settings Menu selected
      switch (sc){ // switch case where cursor is
      case 1: // Cursor position 1 
        e1++;
        if (e1 == 2){e1 = 0;}
      break;
      case 2: // Cursor position 2
        e2 ++;
        if (e2 == 2){e2= 0;}
      break;
    }
    }
    if(selectedMenu == 0){  // When in send Menu
    Serial.print("send");
    Serial.print(cursor);
      switch (cursor)
      {
      case 1:
        sendDataLORA(msg1);
        break;
      case 2:
        sendDataLORA(msg2);
        break;	
      case 3:
        sendDataLORA(msg3);
        break;
      case 4: 
        sendDataLORA(String(alertmacro));
        break;
      default:
        break;
      }
    }

```
Here you can see that the action of the enter button depends on which page he is and which item is selected. 

# Bluetooth

for our Bluetooth usage we used 
```cpp
#include "BluetoothSerial.h" ```

this made it fairly easy to use the Bluetooth Serial as it is implemented very easily: 
```cpp
// BLUETOOTH STATE HANDLER

  if(e1 == 1){ // Bluetooth ON
    SerialBT.begin(blname); // Start Bluetooth service
    digitalWrite(bleLED, HIGH);
    blstatus = 2; 
  }
  if(e1 == 0){ // Bluetooth off
    SerialBT.end();
    digitalWrite(bleLED, LOW);
    blstatus = 3;
  }
```
Messages are sent like this:
```cpp
BluetoothSerial SerialBT;

SerialBT.println("HELLO");
```
and recived like this:
```cpp
btdata = SerialBT.read(); 
```
For reading the Bluetooth line I created the following function:
```cpp
void rdBluetooth(){
    btdata = SerialBT.read(); 
    Serial.println(btdata);
    if (btdataIndex < MAX_DATA_LENGTH && isAscii(btdata)) {
      Serial.println(btdata);
      receivedData[btdataIndex] = btdata;
      btdataIndex++;
    } 
}
``` 
This function automatically writes the incoming Bluetooth Data onto the receivedData Array


#LORA

The Lora implementation is not very complex: 

Because our board connects the Serial2 of the ESP to the LORA module, we can talk to the line with these Simple Commands

## Read Data LORA
```cpp
var = Serial2.read();
```
## Write Data LORA 
```cpp
void sendDataLORA(String data){ // send Data over LORA
  Serial2.print(data);
}
```



