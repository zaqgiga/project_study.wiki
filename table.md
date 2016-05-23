# table

````
<(구) table>
<table border="1" width="100%" >
		<tr>
			<td>text</td>
			<td>text</td>
			<td>text</td>
			<td>text</td>
		</tr>
		<tr>
			<td>text</td>
			<td>text</td>
			<td>text</td>
			<td>text</td>
		</tr>


	</table>
````

***

````
		< (신)테이블 >
	<table border="1" width="100%" >
		<thead>
			<tr>
				<th>text</th>                <---  <th></th>인 이유는 제목이기 때문에
				<th>text</th>
				<th>text</th>
				<th>text</th>
			</tr>
		</thead>
		<tfoot>
			<tr>
				<td>foot</td>
				<td>foot</td>
				<td>foot</td>
				<td>foot</td>
			</tr>
		</tfoot>
		<tbody>
			<tr>
				<td>text</td>
				<td>text</td>
				<td>text</td>
				<td>text</td>
			</tr>
		</tbody>
		<tbody>
			<tr>
				<td>text</td>
				<td>text</td>
				<td>text</td>
				<td>text</td>
			</tr>
		</tbody>

	</table>

````
````
 ※ 첫번째 재목줄은 td가 아니라 th(thead) 텍스트 가운데정렬 / B 효과

순서는
	1.<thead></thead>
	2.<tfoot></tfoot>
	3.<tbody></tbody>

풋이 중간에 들어가는 이유는 영수증을 예로 들어서 타이틀과 총 금액만 볼수있도록 먼저 밑으로 빼주는것
가운데 바디는 확인할 사람만 확인할수있도록 하려고 (접근성과 관련)

	<tfoot>은 확실하게 들어가는건 아님
	<thead>도 필수요소는 아님 = <td>를<th>로 하면 그게 바로 제목이 될 수 있음.
	<tbody>만 필수요소
````
```
	<table border="5" width="100%" summary="세부내용">
		<caption><h1>표의 제목</h1></caption>
		<colgroup>
			<col width="100">/
			<col />
			<col width="100">/
			<col />
		</colgroup>
			<tbody>
				<tr>
					<th colspan="2">text</th>
					<th>text</th>
					<td>text</td>
				</tr>
				<tr>
					<th rowspan="2">text</th>
					<td>text1</td>
					<th>text2</th>
					<td>text3</td>
				</tr>
				<tr>

					<td>text1</td>
					<th>text2</th>
					<td>text3</td>
				</tr>
			</tbody>
	</table>

※<th colspan="2">text</th>  ->   colspan 가로 2 칸을 합친다.
  <th rowspan="2">text</th>  ->   rowspan 세로 2 칸을 합친다.
```
***

````

	<table border="5" width="100%" summary="세부내용">  =    <summary 모니터에 노출되진 않음
		<caption><h1>표의 제목</h1></caption>                             소스에만 나오는 내용임>
		<colgroup>
			<col width="100">/
			<col />
			<col width="100">/
			<col />
		</colgroup>


	<caption> = 표의제목
	<cogroup>
		<col width="100">     =  이 값을 준 위치만 넓이의 값이 주어짐(100px)
		<col />
		<col width="100">/
		<col />
	</cogroup>



	<th colspan="2">text</th>  =  <th나td>의 값에 colspan을 넣을시 주는 값에 따라 (가로칸 수)를 없앰
	<th rowspan="2">text</th> = <th나td>의 값에 rowspan을 넣을시 주는 값에 따라 (세로칸)수를없앰
````