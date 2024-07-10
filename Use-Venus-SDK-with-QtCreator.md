## 1 Setup the device

TODO

## Setup the Qt Kit

### 2.1. Add the debugger

* Goto *Tools->Options->Kits->Debuggers*
  * Click add and point it to:
```
/opt/venus/current/sysroots/x86_64-ve-linux/usr/bin/arm-ve-linux-gnueabi/arm-ve-linux-gnueabi-gdb
```

### 2.2. Add the cross-compiler

* Same screen, but then one tab to the left: *Compilers*. 
  * press *Add* Select *GCC->C* as the type
  * point it to:  
    `/opt/venus/current/sysroots/x86_64-ve-linux/usr/bin/arm-ve-linux-gnueabi/arm-ve-linux-gnueabi-gcc`

Then do the same for the C++ compiler:  
Select *GCC->C++* as the type. And point it to `arm-ve-linux-gnueabi-g++`

Result will look like this:

### 2.3. Add the Qt 6 version

Same screen, but then one tab to the left, *Qt Versions*.  
Point it to
```    
/opt/venus/current/sysroots/x86_64-ve-linux/usr/bin/qt6/qmake
```

### 2.4 Press Apply

### 2.5

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/222e41fe-1ba4-45a0-8648-e3f971c1fa47)
