
|   |   |
|---|---|
|Name|Pseudo macros for NASM.|
|Used|NASM 2.07|
|Author|The forever Arina|
|Check|Haruno|
|Release|Haruno|

### MACRO

|   |   |
|---|---|
|Proc|File|
|Description|Use at the beginning of the file.|

|   |   |
|---|---|
|Proc|Endf|
|Description|Use at the end of the file.|

|   |   |
|---|---|
|Proc|DefineStack16|
|Parameter|SS, SP|
|Return|Vola{AX}|
|Description|[16Bit] [Non-Protect]|

``` NASM
CLI
MOV AX,%1
MOV SS,AX
MOV SP,%2
STI
```


