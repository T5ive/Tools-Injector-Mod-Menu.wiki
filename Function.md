## Patch

### **Toggle**, **Button On/Off** and **Patch** are hex patch

* Available to turn on/off

* Only Patch unavailable to turn on/off

* Offset and Hex must be entered.

## Hook

### **Toggle Hook** and **Button On/Off Hook** are offset hooking

* Available to turn on/off

* Offset must be entered.

**Property Type** (get, set)

1. You don't have to add the Field Offsets

2. Offset in Menu Patch is Property Offsets (ex. get_invisible address="0x1234567")

**Field Type**

1. You have to add the Field Offsets (ex. invisible address="0x50")

2. Offset in Menu Patch is "Update" Method (Search in the dnSpy. Must be the same class)

### **Toggle Seek Bar** is hex hooking

* Available to turn on/off and Change the value bar

* Offset must be entered.

* Multiple is enabled

**Property Type** (get, set)

1. You have to setting the Min and Max Value

2. You don't have to add the Field Offsets

3. Offset in Menu Patch is Property Offsets (ex. get_hp address="0x1234567")

**Field Type**

1. You have to setting the Min and Max Value

2. You have to add the Field Offsets (ex. hp address="0x50")

2. Offset in Menu Patch is "Update" Method (Search in the dnSpy. Must be the same class)

**Toggle Input Value** is hex hooking



**Button On/Off SeekBar** is hex hooking

**Button On/Off Input Value** is hex hooking

**Button** is hex hooking

## Category

**Category** is Category
