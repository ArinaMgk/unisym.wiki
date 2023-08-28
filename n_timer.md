
|   |   |
|---|---|
|Name|Date and Time and device timer.|
|Used|NASM 2.07|
|Author|The forever Arina|
|Check|Haruno|
|Release|Haruno|

### MACRO

#### Date

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>GetMoexDayIdentity</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
			ax year, cx month STACK DS->DataSegm
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			?SI String, AH/I Style
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
			BX=PastDays DL=HowManyDaysInTheMonth
		</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>
			Get the days between month 1st 00:00 through herday 24:00.
		</td>
    </tr>
    <tr>
        <th>Environment</th>
        <td>
			[Bits16] [ModeNoPE]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>
		</td>
    </tr>	
</table>

#### Time

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>TimerInit16</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
			STACK
		</td>
	</tr>
    <tr>
        <th>Parameter</th>
        <td>
			CS/I CodeSeg, RoutintINT70
		</td>
    </tr>
    <tr>
        <th>Return</th>
        <td>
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
			[Bits16] [ModeNoPE]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>
		</td>
    </tr>	
</table>

---

<table border="1px">
    <tr>
        <th>Proc</th>
        <td>TimerReadTime</td>
    </tr>
	<tr>
		<th>Preset</th>
		<td>
			after calling TimerInit16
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
			HH:MM:SS → DH:DL:AL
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
			[Bits16] [ModeNoPE]
		</td>
    </tr>
    <tr>
        <th>Nest Call</th>
        <td>
		</td>
    </tr>	
</table>


