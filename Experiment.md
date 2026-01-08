## 实验1,2

1. **程并通过正确的硬件的接线，尝试控制8个LED等，点亮其中4个，熄灭另外4个，请画出接线示意图并写出对应程序；**

```assembly
ORG 0000H
SJMP MAIN
ORG 0030H
MAIN:
    MOV P1,#11110000B
    SJMP $
END
```

2. **基于第1小题，采用延时程序，实现LED间隔一秒循环闪烁，请写出闪烁实现程序，（提示：单片机晶振可按12Mhz计算，延时程序可参考书本P86例4-8，子程序调用可采用LCALL。）**

```assembly
;1/12MHz=1us ==>djnz 2us  500000次循环 =>1s
ORG 0000H
SJMP MAIN
ORG 0030H
MAIN:
LOOP:
    MOV A,#01H
    MOV P1,#0FFH
    LCALL DELAY
    MOV P1,#00H
    LCALL DELAY
    SJMP LOOP
DELAY:
    MOV R7,#10
DELAY1:
    MOV R6,#250
DELAY2:
    MOV R5,#200
DELAY3:
    DJNZ R5,DELAY3
    DJNZ R6,DELAY2
    DJNZ R7,DELAY1
    RET
END
```

3. **基于前两小题，采用延时程序，实现单个LED间隔一秒顺序点亮，即一号灯点亮，停顿一秒后，二号灯亮，停顿一秒后，三号灯亮……；请写出闪烁实现程序。（提示：可采用不同编码或RL命令实现）**

```assembly
;1/12MHz=1us ==>djnz 2us  500000次循环 =>1s
ORG 0000H
SJMP MAIN
ORG 0030H
MAIN:
MOV A,#01H
LOOP:
    MOV P1,A
    LCALL DELAY
    RL A
    SJMP LOOP
DELAY:
    MOV R7,#10
DELAY1:
    MOV R6,#250
DELAY2:
    MOV R5,#200
DELAY3:
    DJNZ R5,DELAY3
    DJNZ R6,DELAY2
    DJNZ R7,DELAY1
    RET
END
```

4. **基于前三小题，任意顺序输入5个数进行连续相加（不考虑进位），通过LED显示每次加法后的结果，间隔一秒后进行下一次结果显示,所有加法完成后，LED停留于最后的加法结果。例如，输入1,2,3,4,5；首先计算1+2，将结果3转换为16进制数后显示，间隔1S后计算3+3，将结果6转换为16进制显示……依此类推。**

```assembly
ORG 0000H
SJMP MAIN
ORG 0030H
MAIN:
	MOV 30H,#1
	MOV 31H,#2
	MOV 32H,#3
	MOV 33H,#4
	MOV 34H,#5
	
	MOV A,30H
	ADD A,31H
	MOV P1,A
	LCALL DELAY
	
	ADD A,32H
	MOV P1,A
	LCALL DELAY
	
	ADD A,33H
	MOV P1,A
	LCALL DELAY
	
	ADD A,34H
	MOV P1,A
	LCALL DELAY
	SJMP $


DELAY:
	MOV R7,#10
DELAY1:
	MOV R6,#250
DELAY2:
	MOV R5,#200
DELAY3:
	DJNZ R5,DELAY3
	DJNZ R6,DELAY2
	DJNZ R7,DELAY1
	RET
END
```

或者

```assembly
ORG 0000H
SJMP MAIN
ORG 0030H
MAIN:
	MOV 30H,#1
	MOV 31H,#2
	MOV 32H,#3
	MOV 33H,#4
	MOV 34H,#5
	
	MOV A,30H
	MOV R0,#4 ;控制循环次数
	MOV R1,#31H
LOOP:
	ADD A,@R1
	MOV P1,A
	LCALL DELAY
	INC R1
	DJNZ R0,LOOP
	
	SJMP $


DELAY:
	MOV R7,#10
DELAY1:
	MOV R6,#250
DELAY2:
	MOV R5,#200
DELAY3:
	DJNZ R5,DELAY3
	DJNZ R6,DELAY2
	DJNZ R7,DELAY1
	RET
END
```



## 实验3

1. **编程实现LED闪烁程序，闪烁间隔1S，同时打开外部中断0，以下降沿触发，中断引脚连接按键，通过触发外部中断功能实现闪烁间隔的改变，按键按下后，闪烁间隔变为300ms。（与作业-3最后一题相同，采用硬件验证效果）**

```assembly
ORG 0000H
SJMP MAIN
ORG 0003H
SJMP INTP
MAIN:
  SETB IT0
  SETB EX0
  SETB EA
  MOV A,#10
LOOP:
  MOV P1,#0FFH
  LCALL DELAY
  MOV P1,#00H
  LCALL DELAY
  SJMP LOOP 
INTP:
  MOV A,#3
  RETI 
DELAY:
  MOV R7,A
  DELAY1:
  MOV R6,#200
  DELAY2:
  MOV R5,#250
  DELAY3:
    DJNZ R5,DELAY3
    DJNZ R6,DELAY2
    DJNZ R7,DELAY1
    RET
END   
```

2.  **添加一个按键作为输入，通过外部中断检测按键输入次数，按键短按，计次+1，通过LED灯显示结果，按键长按(超过2S)，计次清0；**

```assembly
 ORG 0000H
 SJMP MAIN
 ORG 0003H
 SJMP INTP
 ORG 0030H
 MAIN:
     SETB IT0
     SETB EX0
     SETB EA
     MOV A,#00H
     MOV P1,#00H
 LOOP:
     MOV R1,#00H
     JB P3.2,LOOP
     LCALL DELAY2S
     CJNE R1,#1,LOOP
     LCALL ZERO
     SJMP LOOP

 INTP:
     INC A
     MOV P1,A
     INC R1
     RETI
 ZERO:
     CLR A
     MOV P1,A
     MOV R1,#00H
     RET

 DELAY2S:
     MOV R7,#20
 DELAY1:
     MOV R6,#200
 DELAY2:
     MOV R5,#250
 DELAY3:
     DJNZ R5,DELAY3
     DJNZ R6,DELAY2
     DJNZ R7,DELAY1
     RET
END  
```

## 实验4

1. **采用P1口连接8个LED灯，模拟0%-100%的进度条，从0%开始，每隔200ms增加一个单位，LED依次点亮，到100%后清零。在此基础上，采用外部中断0作为暂停/继续按键，按键按下，LED停止增长，再次按下，继续增长。**

```assembly
ORG 0000H
SJMP MAIN
ORG 0003H
SJMP INTP
ORG 0030H
MAIN:
    SETB IT0
    SETB EX0
    SETB EA
    MOV P1,#00H
    MOV A,#01H
    SETB F0
LOOP:
    JNB F0,LOOP
    LCALL DELAY
    ORL P1,A
    RL A
    CJNE A,#80H,LOOP
    LCALL DELAY
    MOV P1,#0FFH
    LCALL DELAY
    MOV P1,#00H
    MOV A,#01H
    SJMP LOOP

INTP:
    CPL F0
    RETI

DELAY:
    MOV R7,#2
DELAY1:
    MOV R6,#200
DELAY2:
    MOV R5,#250
DELAY3:
    DJNZ R5,DELAY3
    DJNZ R6,DELAY2
    DJNZ R7,DELAY1
    RET
END
```

2. **采用P1口连接8个LED灯设置两种流水灯功能，第一种：LED左到右依次流水闪烁，第二种，LED间隔500ms亮灭闪烁；在此基础上，采用外部中断0作为模式切换按键，按下外部中断0后，循环切换闪烁功能；采用外部中断1作为紧急停止按键，外部中断1按下，LED立即全部熄灭，并且外部中断0失去作用；再次按下外部中断1按键，LED恢复之前的模式并继续运行。**

```assembly
ORG 0000H
SJMP MAIN
ORG 0003H
SJMP INTP0
ORG 0013H
SJMP INTP1
ORG 0030H
MAIN:
    SETB IT0
    SETB EX0
    SETB IT1
    SETB EX1
    SETB EA
    SETB PX1
    FLAG1 EQU 20H ;flag1: 0->mode1,1->mode2
    FLAG2 EQU 21H ;flag2: 0->normal(restore), 1->stop,lights go off
    CLR FLAG1 
    CLR FLAG2
    MOV A,#80H
    MOV R2,A 
    MOV R3,#0 
LOOP:
    JNB FLAG1,MODE1
    JB FLAG1,MODE2
    SJMP LOOP

MODE1:
    LCALL DELAY
    MOV P1,A
    JB FLAG1,LOOP
    RR A
    SJMP LOOP

MODE2:
    MOV P1,#00H
    LCALL DELAY
    JNB FLAG1,LOOP
    MOV P1,A
    LCALL DELAY
    SJMP LOOP


INTP0:
    CPL FLAG1
    RETI

INTP1:
    CPL FLAG2
    JB FLAG2,STOP     
  SJMP RESTORE    


STOP:
    MOV R2,A ;save the status of LED
    MOV R3,FLAG1  ;store mode 
    MOV A,#00H
    MOV P1,A   
    CLR EX0         
    RETI

RESTORE:
    SETB EX0       
    MOV FLAG1,R3       
    MOV A,R2 
    RETI

DELAY:
    MOV R7,#5
DELAY1:
    MOV R6,#200
DELAY2:
    MOV R5,#250
DELAY3:
    DJNZ R5,DELAY3
    DJNZ R6,DELAY2
    DJNZ R7,DELAY1
    RET
END
```

## 实验5

1. **晶振频率12MHz,采用定时器0，工作方式1，编程实现LED闪烁程序，闪烁间隔1S，延时需通过定时器实现。**

```assembly
;分成20个50ms
ORG 0000H
AJMP MAIN
ORG 000BH
AJMP CTM
ORG 0030H
MAIN:
    MOV TMOD,#01H;采用工作方式1
    MOV TH0,#03CH    
    MOV TL0,#0B0H
    SETB ET0
    SETB TR0
    SETB EA
    MOV R0,#20;一百次中断后即20*50ms=1s后取反
    SJMP $

CTM:
    MOV TH0,#03CH
    MOV TL0,#0B0H
    DJNZ R0,EXT
    MOV R0,#20
    CPL P1.3
EXT:
    RETI
END
```

2. **晶振频率12MHz,采用定时器1，工作方式2，编程实现LED闪烁程序，闪烁间隔1S，延时需通过定时器实现。**

```assembly
;4000次 250us
ORG 0000H
AJMP MAIN
ORG 001BH
AJMP CTM
ORG 0030H
MAIN:
    CLR P1.3
    MOV R0,#40
    MOV R1,#100
    MOV TMOD,#20H  ;定时器1的工作方式设置为2
    MOV TH1,#06H
    MOV TL1,#06H
    SETB ET1
    SETB TR1
    SETB EA
    SJMP $
CTM:
    DJNZ R1,EXIT ;如果完成一次100中断就进入下一步
    MOV R1,#100 ;重置为100，继续
    DJNZ R0,EXIT  ;40次上面的操作即40*100进入下一步
    CPL P1.3
    MOV R0,#40
EXIT:
    RETI

END                     
```

## 实验6

1. **以T0口连接按键，通过定时器0采用计数器模式，检测按键的按下次数，按下的次数通过LED亮灭显示，即按下一次，LED显示01H，按下两次，LED显示02H，依此类推，当按键按下5次后，LED全灭并重新计数。**

```assembly
ORG 0000H
AJMP MAIN
ORG 000BH
AJMP CTM
ORG 0030H
MAIN:
    MOV TMOD,#06H
    MOV TL0,#0FFH
    MOV TH0,#0FFH

    MOV A,#00
    MOV P1,#00H

    SETB ET0
    SETB TR0
    SETB EA
    SJMP $
CTM:
    INC A
    MOV P1,A
    CJNE A,#05,EXIT
    LCALL DELAY
    MOV P1,#00H
    MOV A,#00H
EXIT:
    RETI

DELAY:
    MOV R7,#5
DELAY1:
    MOV R6,#250
DELAY2:
    MOV R5,#200
DELAY3:
    DJNZ R5,DELAY3
    DJNZ R6,DELAY2
    DJNZ R7,DELAY1
    RET

END
```

2. **采用定时器T0的定时器模式生成一个周期为1S的PWM波，通过P1.0口输出；设置一个按键能够切换PWM波的周期，按键按下，周期变为2S，再次按下，周期重新变回1S，以此反复。采用定时器T1的计数器模式测量所生成PWM波的下降沿，每测得5个下降沿，LED亮灭翻转。**

```assembly
;1S--> 500MS ON 500MS OFF 500ms-->分成10个50ms
;2S--> 1S ON 1S OFF     1S-->分成20个50ms
;MOV TH0,#0D8H
;MOV TL0,#0F0H
ORG 0000H
AJMP MAIN
ORG 0003H
AJMP INTP
ORG 000BH
AJMP CTM0
ORG 001BH
AJMP CTM1
ORG 0030H
MAIN:
    CLR P1.0
    CLR P1.2
    MOV R0,#10
    MOV A,R0
    MOV R1,#05
    CLR F0

    MOV TMOD,#51H ;t1对应50h,t0对应01h
    MOV TH0,#3CH
    MOV TL0,#0B0H
    MOV TH1,#0FFH
    MOV TL1,#0FFH
    SETB ET0
    SETB TR0 ;开t0

    SETB ET1
    SETB TR1 ;开t1

    SETB IT0
    SETB EX0 ;开中断0
    SETB EA

    SJMP $

CTM0:
    MOV TH0,#3CH
    MOV TL0,#0B0H
    DEC A
    CJNE A,#00,EXT
    MOV A,R0
    CPL P1.0

EXT: RETI

INTP:
    CPL F0
    JB F0,PERIOD_2S
    JNB F0,PERIOD_1S

PERIOD_2S:
    MOV R0,#20
    MOV A,R0
    RETI

PERIOD_1S:
    MOV R0,#10
    MOV A,R0
    RETI

CTM1:
        DJNZ R1,EXT
    MOV R1,#05
        CPL P1.2
        RETI

END
```

## 实验7,8

1. **分别为两个单片机系统设计收发数据程序，A单片机采用12Mhz晶振，定时器1工作在方式1，SMOD=0，产生4800bits/s的波特率，串口工作在方式3，间隔2S，向外发送0x00，0x01, 0xFE, 0xEE, 0x04, 0x05。B单片机接收这些数据，并用LED灯显示接收到的数据结果。（试验报告仅写发送或接收程序即可）**

```assembly
;transmit.s
;4800=[(2^0)/32 ] * (Fosc/12) * [1/(256-x)] 
;4800= (1/32) *1e6 * [1/(256-x)] 
;256-x =1e6/4800/32=6.5~ 6
;x=250   0faH
ORG 0000H
SJMP MAIN
ORG 000BH
SJMP INTP_T0
ORG 0023H
SJMP INTP_S 
ORG 0030H
MAIN:
    MOV R6,#40
    MOV A,#00H
    MOV R7,#00H
    MOV DPTR,#DATA_T


    MOV PCON,#00H ;SMOD=0;
    MOV TMOD,#21H ;T1 method2  T0 
    MOV SCON,#0D0H ;串口方式3，ren=1 ,1101  13 d
    MOV TH1,#0FAH
    MOV TL1,#0FAH
    MOV TH0,#3CH
    MOV TL0,#0B0H
    SETB ET0
    SETB ES
    SETB PS
    SETB EA
    SETB TR0
    SETB TR1


    SJMP $

INTP_T0:
    MOV TH0,#3CH
    MOV TL0,#0B0H
    DEC R6
    CJNE R6,#00,EXIT
    MOV R6,#40
    MOV A,R7
    MOVC A,@A+DPTR
    MOV P1,A
    MOV SBUF,A
    INC R7
    CJNE R7,#06,EXIT
    MOV R7,#00H

    RETI
INTP_S:
  JNB TI,EXIT      ;先判断TI，避免RI干扰
  CLR TI
  RETI
EXIT:
    RETI


DATA_T:
DB 00H,01H,0FEH,0EEH,04H,05H

END
```

```assembly
;receive.s
;4800=[(2^0)/32 ] * (Fosc/12) * [1/(256-x)] 
;4800= (1/32) *1e6 * [1/(256-x)] 
;256-x =1e6/4800/32=6.5~ 6
;x=250   0faH
ORG 0000H
SJMP MAIN
ORG 0023H
SJMP INTP_S 
ORG 0030H
MAIN:
    MOV P1,#00H
    MOV PCON,#00H ;SMOD=0;
    MOV TMOD,#20H ;T1 method2  T0 
    MOV SCON,#0D0H ;串口方式3，ren=1 ,1101  13 d
    MOV TH1,#0FAH
    MOV TL1,#0FAH
    SETB ES
    SETB EA
    SETB TR1

LOOP:
        MOV P1,A
        SJMP LOOP

INTP_S:
    JNB RI,EXIT
    CLR RI
    MOV A,SBUF
    RETI
EXIT:
    RETI

END
```

2. **分别为两个单片机系统设计收发数据程序，A单片机采用12Mhz晶振，定时器1工作在方式1，SMOD=0，产生4800bits/s的波特率，串口工作在方式3，向外发送0x00，0x01, 0xFE,0xEE, 0x04, 0x05，采用按键发送方式，按键每按下一次，向外发送一个数据。B单片机接收这些数据，并用LED灯显示接收到的数据结果。（试验报告仅写发送或接收程序即可）**

```assembly
;transmit.s
;4800=[(2^0)/32 ] * (Fosc/12) * [1/(256-x)] 
;4800= (1/32) *1e6 * [1/(256-x)] 
;256-x =1e6/4800/32=6.5~ 6
;x=250   0faH
ORG 0000H
SJMP MAIN
ORG 0003H
SJMP INTP0
ORG 0023H
SJMP INTP_S 
ORG 0030H
MAIN:
    MOV R7,#00H
    MOV DPTR,#DATA_T


    MOV PCON,#00H ;SMOD=0;
    MOV TMOD,#20H ;T1 method2  T0 
    MOV SCON,#0D0H ;串口方式3，ren=1 ,1101  13 d
    MOV TH1,#0FAH
    MOV TL1,#0FAH

    SETB IT0 ;外部中断0
    SETB EX0

    SETB ES
    SETB EA
    SETB TR1

    SJMP $

INTP0:
        MOV A,R7     
    MOVC A,@A+DPTR 
    MOV SBUF,A   
    INC R7
        CJNE R7,#06,EXIT
        MOV R7,#00H
        RETI

INTP_S:
    JNB TI,EXIT  ; 只处理发送中断（过滤RI）
    CLR TI       ; 清除发送完成标志
        RETI
EXIT:
    RETI


DATA_T:
DB 00H,01H,0FEH,0EEH,04H,05H

END
```

第2题的receive.s同题1

3. **分别为两个单片机系统设计收发数据程序，A单片机采用12Mhz晶振，定时器1工作在方式1，SMOD=0，产生4800bits/s的波特率，串口工作在方式3，向外发送0x00，0x01, 0xFE,
   0xEE, 0x04, 0x05，采用按键发送方式，按键每按下一次，向外发送一个数据。B单片机接收这些数据，接收到对应数据后，将接收到的数据+1并回传给A机，A接收到对应数据后采用LED灯显示对应的结果。（试验报告仅写A或B机程序即可）**

**transmit.s**

```assembly
;transmit.s
ORG 0000H
SJMP MAIN
ORG 0003H
SJMP INTP0
ORG 0023H
SJMP INTP_S 
ORG 0030H
MAIN:
    MOV P1,#00H
    MOV R7,#00H
    MOV DPTR,#DATA_T


    MOV PCON,#00H ;SMOD=0;
    MOV TMOD,#20H ;T1 method2  T0 
    MOV SCON,#0D0H ;串口方式3，ren=1 ,1101  13 d
    MOV TH1,#0FAH
    MOV TL1,#0FAH

    SETB IT0 ;外部中断0
    SETB EX0

    SETB ES
    SETB EA
    SETB TR1

    SJMP $

INTP0:
        MOV A,R7     
    MOVC A,@A+DPTR 
    MOV SBUF,A   
    INC R7
        CJNE R7,#06,EXIT
        MOV R7,#00H
        RETI

INTP_S:
    JNB TI,RECEIVE  ; 先处理发送完成（清TI）
    CLR TI           ; 清除发送完成标志
    RETI
RECEIVE:
    JNB RI,EXIT  
    CLR RI          
    MOV A,SBUF       
    MOV P1,A        

EXIT:
    RETI


DATA_T:
DB 00H,01H,0FEH,0EEH,04H,05H

END
```

**receive.s**

```assembly
;receive.s
ORG 0000H
SJMP MAIN
ORG 0023H
SJMP INTP_S 
ORG 0030H
MAIN:
    MOV P1,#00H
    MOV PCON,#00H ;SMOD=0;
    MOV TMOD,#20H ;T1 method2  T0 
    MOV SCON,#0D0H ;串口方式3，ren=1 ,1101  13 d
    MOV TH1,#0FAH
    MOV TL1,#0FAH

    SETB ES
    SETB EA
    SETB TR1

    SJMP $


INTP_S:
    JNB RI,EXIT      ; 过滤TI，避免发送完成干扰
    CLR RI        
    MOV A,SBUF 
        MOV P1,A
    INC A      ; +1发送回去      
    MOV SBUF,A
        RETI

EXIT:
    RETI


END
```
