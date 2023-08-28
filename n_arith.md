
|   |   |
|---|---|
|Name|Silver Garden Arithmetic Implement.|
|Used|NASM 2.07|
|Author|The forever Arina|
|Check|Haruno Dosconio|
|Release|Haruno Dosconio|


### MACRO
#### External Basic Operation

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>Divx</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
			DS:EBX=dest STACK
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			BL or BX
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
			EBX+=sectors*512
		</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
			BL: AX/BL=AX...DL <br>
			BX: DX`AX/BX=CX`AX...DX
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


#### Char Code

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>BCD2ASCII</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
			AL
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			None
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
			AH`AL
		</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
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
