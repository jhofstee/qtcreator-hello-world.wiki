## 1 Setup the device

TODO

## Setup the Qt Kit for Cross Compiling

### 2.1. Add the debugger

* Goto *Tools->Options->Kits->Debuggers*
  * Click add and point it to:
```
/opt/venus/current/sysroots/x86_64-ve-linux/usr/bin/arm-ve-linux-gnueabi/arm-ve-linux-gnueabi-gdb
```

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/2ab7a801-5362-41b9-ba6f-d2e6ac06064a)

### 2.2. Add the cross-compiler

* Same screen, but then one tab to the left: *Compilers*. 
  * press *Add* Select *GCC->C* as the type
  * point it to:  
    `/opt/venus/current/sysroots/x86_64-ve-linux/usr/bin/arm-ve-linux-gnueabi/arm-ve-linux-gnueabi-gcc`

Then do the same for the C++ compiler:  
Select *GCC->C++* as the type. And point it to `arm-ve-linux-gnueabi-g++`

Result will look like this:

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/31488d4e-e959-47bf-a58c-4a30edad72c5)


### 2.3. Add the Qt 6 version

Same screen, but then one tab to the left, *Qt Versions*.  
Point it to
```    
/opt/venus/current/sysroots/x86_64-ve-linux/usr/bin/qt6/qmake
```

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/9ac6fe55-096b-4cc1-9eb2-163c394d9304)

### 2.4 Press Apply
The previous settings won't be available in the next step otherwise.

### 2.5

Next add a new kit:

* select the *Compiler*, *Debugger* and *Qt Version* which you have created in the previous steps.
* select a sysroot: `/opt/venus/current/sysroots/cortexa8hf-neon-ve-linux-gnueabi`
* DO change the CMake configuration and add
```-DCMAKE_TOOLCHAIN_FILE:UNINITIALIZED=/opt/venus/current/sysroots/x86_64-ve-linux/usr/share/cmake/Qt6Toolchain.cmake```

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/222e41fe-1ba4-45a0-8648-e3f971c1fa47)

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/c2171f0c-dc25-48be-a156-afc73a9a6d6e)

## 3 Run an example cmake project

### 3.1 CMake config

If above is done correctly, the CMake Initial Configuration should look something like:

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/bfe0579b-4efa-4cea-86c0-068df60f0ecc)

End the current configuration like:

![image](https://github.com/jhofstee/qtcreator-hello-world/assets/1315205/20741737-b8ac-43c0-a36a-5a6b54d5c1e1)

Note that the directory point to the Venus SDK.

### 3.2 Running on the target

Pressing run or debug from Qt Creator should now run on the target. Make sure no other application is using the screen!

### 3.3 Something went wrong, now what?

TODO...


