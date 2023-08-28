
|   |   |
|---|---|
|Name|Operating System Develop.|
|Used|NASM 2.07|
|Author|The forever Arina|
|Check|Haruno|
|Release|Haruno|

### MACRO

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>Addr20Enable</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
			AL=Port[0x92]
		</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
			Enable A20 to avoid automatic setting zero.
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[CPU 8086]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>
		</td>
    </tr>	
</table>



<table border="1px">
    <tr>
        <th>Proc</th>
        <td>GDTDptrStruct</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			EAX BASEADDR, EBX LIMIT, ECX PROPERTY
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
			EDX`EAX=FULL_DESCRIPTOR Vola{C,B}
		</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
			[No demo]
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[CPU 80386]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>
		</td>
    </tr>	
</table>


<table border="1px">
    <tr>
        <th>Proc</th>
        <td>GateStruct</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			EAX=OffsetOfSegment, BX=SegDptr, CX=Property
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
			Vola(ecx,ebx) (edx`eax=Dptr)
		</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
			[No demo]
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[CPU 80386]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>
		</td>
    </tr>	
</table>

