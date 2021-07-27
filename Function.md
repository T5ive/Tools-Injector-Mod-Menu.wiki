# Patch

## **Button On/Off**, **Toggle** and **Label**

![](https://i.imgur.com/1HhOGLj.png)

* Available to turn on/off

* Only **Label** unavailable to turn on/off

* Offset and Hex must be entered.

# Hook

## **Toggle Hook** and **Button On/Off Hook**

* Available to turn on/off

* Offset must be entered.

**Property Type** (get, set)

1. You don't have to add the Field Offsets

2. Offset in Menu Patch is Property Offsets (ex. get_invisible address="0x1234567")

**Field Type**

1. You have to add the Field Offsets (ex. invisible address="0x50")

2. Offset in Menu Patch is "Update" Method (Search in the dnSpy. Must be the same class)

## **Toggle Seek Bar** and **Button On/Off SeekBar**

* Available to turn on/off and Change the value bar

* Offset must be entered.

* Multiple is enabled

* **You have to setting the Min and Max Value**

**Property Type** (get, set)

1. You don't have to add the Field Offsets

2. Offset in Menu Patch is Property Offsets (ex. get_hp address="0x1234567")

**Field Type**

1. You have to add the Field Offsets (ex. hp address="0x50")

2. Offset in Menu Patch is "Update" Method (Search in the dnSpy. Must be the same class)

## **Toggle Input Value** and **Button On/Off Input Value**

* Available to turn on/off and Change the value bar

* Offset must be entered.

* Multiple is enabled

**Property Type** (get, set)

1. You don't have to add the Field Offsets

2. Offset in Menu Patch is Property Offsets (ex. get_hp address="0x1234567")

**Field Type**

1. You have to add the Field Offsets (ex. hp address="0x50")

2. Offset in Menu Patch is "Update" Method (Search in the dnSpy. Must be the same class)

## **Button**

* Offset must be entered.

1. You have to add the Method Offsets (ex. Getgold(int gold, bool giveAways) address="0x1234567")

2. You have to add the Method Args 

* **Type** = bool, int

* **Value** = true, 100, seekbar_0_100, inputvalue

## Category

**Category** is Category

## Others

**Multiple** is Multiple Values. If not set, it means that the value is equal to the set value.