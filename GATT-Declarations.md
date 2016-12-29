<br />

## SIG-defined GATT Declarations

A [**Declaration**](https://www.bluetooth.com/specifications/gatt/declarations) is an attribute to indicate the type of a GATT profile attribute. There are four types of GATT profile attributes defined by SIG, they are **Primary Service**(0x2800), **Secondary Service**(0x2801), **Include**(0x2802), and **Characteristic**(0x2803).  

In **ble-packet**, a **Declaration** attribute can be parsed into an object with **Field Names**(keys) listed in the following table and **Field types** tells each data type of the corresponding field.  

<br />

| UUID | Field Names | Field types | 
|  -------------  |  -------------  |  -------------  | 
| 0x2800 | uuid | uuid | 
| 0x2801 | uuid | uuid | 
| 0x2802 | serviceAttrHandle, endGroupHandle, uuid | uint16, uint16, uuid | 
| 0x2803 | properties, handle, uuid | uint8, uint16, uuid | 