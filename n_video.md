
|   |   |
|---|---|
|Name|Kira Engine Macro Notes for Text mode.|
|Used|BIOS : TEXT MODE, NASM 2.07|
|Author|The forever Arina|
|Check|Haruno Dosconio|
|Release|Haruno Dosconio|

### MACRO

%define video_cols 80
%define video_rows 25

#### Cursor Operation

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>ConCursor</td>
    </tr>
    <tr>
        <th>Parameter</th>
        <td>AX posi=~ yo ~\|[0~video_rows*video_cols-1]</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>%1==~ Get: AX=AfterPosition Volatile{DX}<br>%1!=~ Set: Volatile{AX, DX} BX=%1=AfterPosition</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Get or set the cursor.</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>[BIN.BIOS.TextMode.16BIT Non-Protection][CPU Intel 8086]</td>
    </tr>
</table>


#### Screen Other Operation

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>ConRoll</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>ES=VideoBufferSegment(0xB800)</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>AL rows=1 yo [1~video_rows]</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>Volatile{AX, CX, SI, DI}</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Roll the screen.</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>[BIN.BIOS.TextMode.16BIT Non-Protection][CPU Intel 8086]</td>
    </tr>
</table>

#### Print Collection

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>ConPrintChar</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>ES=VideoBufferSegment(0xB800) STACK</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>AL/I char > ~AH/I style=0x07 > ~BX/I posi=~</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>BX=NextPosi(automatic mode)</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Print a char on screen. <br>
			If bx is invalid or out of the range, bx will be set 0. <br>
			"posi" starts from 0. <br>
			Special chars for automatic position mode: '\n' '\r'</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>[BIN.BIOS.TextMode.16BIT Non-Protection][CPU Intel 8086]</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>ConCursor(2 versions)</td>
    </tr>	
</table>


---

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>ConPrint</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>ES=VideoBufferSegment(0xB800) DS=SegofString STACK</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>?SI <i>String</i>, AH/I <i>Style</i></td>
    </tr>
    <tr>
        <th>Return</th>
        <td>BX=NextPosi Vola{?AX}</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Print a string on console screen. <br>
			Accept '\n' '\r' for controlling and '\0' for end.
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>[BIN.BIOS.TextMode.16BIT Non-Protection][CPU Intel 8086(SI),80386(ESI)]</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>ConCursor(2 versions)</td>
    </tr>	
</table>

`RFE221530`のArinaMgk replace `PUSHAD` and `POPAD` to meet 8086 mode;


---

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>ConPrintWord</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>STACK</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			BX/I word , Proc(ConPrintChar AL,AH,~)
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>NONE</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[BIN.BIOS.TextMode.16BIT Non-Protection][CPU Intel 8086]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>ConCursor yo ConPrintChar(Extern)</td>
    </tr>	
</table>


---

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>ConPrintDword</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>STACK</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			EBX/I word , Proc(ConPrintChar AL,AH,~)
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>NONE</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[BIN.BIOS.TextMode.16BIT Non-Protection][CPU Intel 80386]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>ConCursor yo ConPrintChar(Extern)</td>
    </tr>	
</table>

