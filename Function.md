# Category

![](https://i.imgur.com/02MQgbR.png)

***

# Hook

## **Hook Button**

**Button** and **Input Button**

![](https://i.imgur.com/l5maXGC.png)

* **Input Button** set 0 for unlimited value

* **Input Button** in Values (Args) have to set "value" for Input Button Value

* Ex. Type(Args) = int, int, int

* Values(Args) = 50, value, 100

## **Hook Button On/Off & Toggle**

**Button On/Off Hook** and **Toggle Hook**

![](https://i.imgur.com/7EmHpAW.png)

## **Hook Input**

**Seek Bar**, **SeekBar Toggle**, **Input Value** and **Input On/Off**

![](https://i.imgur.com/lLn7Cp5.png)

* **Seek Bar** and **Input Value** Available to Change the value bar

* **Toggle** and **On/Off** Available to turn on/off and Change the value bar by hold click value

* 'Input Valuetype' set 0 for unlimited value

***

# Patch

**Button On/Off**, **Toggle** and **Label**

![](https://i.imgur.com/1HhOGLj.png)

* Only **Label** unavailable to turn on/off

***

## Explain

### Name Cheat

* Show in menu

### Name (notice)

* It doesn't matter, just give you a name to remember

### Offset

* Method target offset

* If target is "Field Type" the **Offset** must be PlayerLoop Method (EarlyUpdate, FixedUpdate, Initialization, PostLateUpdate, PreLateUpdate, PreUpdate, TimeUpdate and Update) ([Field Tutorial](https://polarmods.com/threads/%F0%9F%8E%83-hooking-part-1-how-to-hook-a-field-with-mod-menu-%F0%9F%8E%83.1536/)) ([PlayerLoop](https://docs.unity3d.com/ScriptReference/PlayerLoop.Update.html))

### Type

* Property tartget type ([Property Tutorial](https://polarmods.com/threads/%F0%9F%8E%83-hooking-part-2-how-to-hook-a-function-with-menu-%F0%9F%8E%83.1539/))

* If target is "Field Type" select **"void"**

* **Links** just check the value of the Property target

### Field Type

* Field tartget Type

### Field Offset

* Field tartget offset

### Value

* The value you want to change 

### Links

* Enter the number of table rows that you want to link ([Unlink Tutorail](https://platinmods.com/threads/how-to-unlink-functions-in-il2cpp-and-other-native-games.130436/))

* Ex. First row = Multiple Damage

* (Second row): The **Field Type** = bool (your turn)

* Enter the number 1