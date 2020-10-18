Student: { <br>
&nbsp;&nbsp; firstName: str, <br>
&nbsp;&nbsp; lastName: str, <br>
&nbsp;&nbsp; classIds: []int fk  <br>
&nbsp;&nbsp; schoolId: int, fk  <br>
&nbsp;&nbsp;&nbsp;&nbsp; category: [] { <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; categoryId: int fk,  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; rank: int,  <br>
&nbsp;&nbsp;} <br>
} <br>

Class: { <br>
&nbsp;&nbsp; title: str, <br>
&nbsp;&nbsp; studentIds: []int fk, <br>
&nbsp;&nbsp; teacherIds: []int fk,  <br>
&nbsp;&nbsp; seatingChartIds: []int fk,  <br>
}

School: { <br>
&nbsp;&nbsp; name: str, <br>
&nbsp;&nbsp; address: str, <br>
&nbsp;&nbsp; city: str, <br>
&nbsp;&nbsp; state: str, <br>
&nbsp;&nbsp; zip: int, <br>
&nbsp;&nbsp; phoneNumber: int, <br>
&nbsp;&nbsp; studentIds: []int fk, <br>
&nbsp;&nbsp; teacherIds: []int fk  <br>
}

Teacher: { <br>
&nbsp;&nbsp; firstName: str, <br>
&nbsp;&nbsp; lastName: str, <br>
&nbsp;&nbsp; classIds: []int fk,  <br>
&nbsp;&nbsp; schoolId: int fk  <br>
}

seatingChart: { <br>
&nbsp;&nbsp; name: str, <br>
&nbsp;&nbsp; studentSeats: [][]int fk <br>
}

Category: { <br>
&nbsp;&nbsp; name: str, <br>
} <br>


