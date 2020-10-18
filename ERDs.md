Student: { <br>
&nbsp;&nbsp; firstName: str, <br>
&nbsp;&nbsp; lastName: str, <br>
&nbsp;&nbsp; classes: []int fk  <br>
&nbsp;&nbsp; school: int, fk  <br>
&nbsp;&nbsp;&nbsp;&nbsp; category: { <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; name: int fk,  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; rank: int,  <br>
&nbsp;&nbsp;} <br>
} <br>

Class: { <br>
&nbsp;&nbsp; title: str, <br>
&nbsp;&nbsp; students: []int fk, <br>
&nbsp;&nbsp; teachers: []int fk,  <br>
&nbsp;&nbsp; seatingCharts: []int fk,  <br>
}

School: { <br>
&nbsp;&nbsp; name: str, <br>
&nbsp;&nbsp; address: str, <br>
&nbsp;&nbsp; city: str, <br>
&nbsp;&nbsp; state: str, <br>
&nbsp;&nbsp; zip: int, <br>
&nbsp;&nbsp; phoneNumber: int, <br>
&nbsp;&nbsp; students: []int fk, <br>
&nbsp;&nbsp; teachers: []int fk  <br>
}

Teacher: { <br>
&nbsp;&nbsp; firstName: str, <br>
&nbsp;&nbsp; lastName: str, <br>
&nbsp;&nbsp; classes: []int fk,  <br>
&nbsp;&nbsp; school: int fk  <br>
}

seatingChart: { <br>
&nbsp;&nbsp; name: str, <br>
&nbsp;&nbsp; studentSeats: [][]int fk <br>
}

Categories???

