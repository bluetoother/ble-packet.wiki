<br />

## SIG-defined GATT Descriptors

A **Descriptor** is an attribute that describes a Characteristic Value.  

In **ble-packet**, a **Descriptor** will be parsed into an object with **Field Names**(keys) listed in the following table.  

**Note**:  

* A field type of **_list(type)_** indicates that value of this field is an array and _(type)_ tells the data type of each entry in it.  

<br />

| UUID | Field Names | Field types | 
| ------------- | ------------- | ------------- | 
| 0x2900 | properties | uint16 | 
| 0x2901 | userDescription | string | 
| 0x2902 | properties | uint16 | 
| 0x2903 | properties | uint16 | 
| 0x2904 | format, exponent, unit, namespace, description | uint8, int8, uint16, uint8, uint16 | 
| 0x2905 | listOfHandles | list(uint16) | 
| 0x2907 | extReportRef | uuid | 
| 0x2908 | reportID, reportType | uint8, uint8 | 
| 0x2909 | noOfDigitals | uint8 | 
| 0x290a | **condition**, analog(`1,2,3`), bitMask(`4`), analogInterval(`5,6`) | uint8, uint16, uint8, uint32 | 
| 0x290b | triggerLogic | uint8 | 
| 0x290c | flags, samplFunc, measurePeriod, updateInterval, application, measureUncertainty | uint16, uint8, uint24, uint24, uint8, uint8 | 
| 0x290e | **condition**, none(`0`), timeInterval(`1,2`), count(`3`) | uint8, uint8, uint24, uint16 | 

* Note about the **'condition'** field
    - The `'condition'` field is used to pick which fields should be parsed into the result object.  
    - For example, analogInterval(`5,6`) indicates that the result object will have `analogInterval` field if `condition` equals to 5 or 6.  
    - Here is an example of the result object. (The Descriptor with UUID 0x290a **may** have fields: `analog`, `bitMask`, and `analogInterval`, and which one will be picked depends on the value of `condition`)  

    ```JavaScript
    {   // Result object of Descriptor with UUID 0x290a
        condition: 5,
        analogInterval: 3000    // analogInterval(5,6)
    }
    ```