
|   |   |
|---|---|
|Name|Hard disk.|
|Used|NASM 2.07|
|Author|The forever Arina|
|Check|Haruno|
|Release|Haruno|

### MACRO

#### Read from Disk

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>HdiskLoadLBA28</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>DS:EBX=dest STACK</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			EAX/I logi < CL/I sectors=1
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>EBX+=sectors*512</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[CPU 80386] Harddisk[SectorSize 512Byte]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td></td>
    </tr>	
</table>

