![](https://user-images.githubusercontent.com/24724059/27254459-40adfe2e-5380-11e7-96b0-6d11c9174cb0.jpg)  **Modelo E.A.** 

**Modelo Relacional:**

       •	programme (name [varchar (100)], _acronym [varchar(5)]_, numSemester [int])
                o 	name cannot be null.
                o	numSemester must be greater than 0.

       •	academicSemester (_academicYear [char(4)], semesterTime [in('winter', 'summer')]_)
       •	curricularSemester (_curricularSemester [int]_)
                o	curricularSemester must be greater than 0

       •	teacher (_email [varchar(50)], number [int]_)
                o	number must be greater than 0.
                o	email is foreign key to users.email.

       •	student (_email [varchar(50)], number [int]_, pid [varchar(5)])
                o	email is foreign key to users.email.
                o	pid is foreign key to programme.acronym.

       •	course (_name [varchar(50)]_, acronym [varchar(10)], tEmail [varchar(50)], tNumber [int])
                o	Acronym cannot be null.
                o	The set of attributes (tEmail, tNumber) is foreign key to teacher.

       •	courProgrCurr (_pid [varchar(5)], cName [varchar(50)], curricularSemester [int]_,  mandatory[bit])
                o	mandatory cannot be null.
                o	curricularSemester is foreign key to curricular_Semester.curricularSemester.
                o	pid is foreign key to programme.acronym.
                o	cName is foreign key to course.name.

       •	semCour (_cName [varchar(50)], aYear [int], aSemester [varchar(6)]_)
                o	cName is foreign key to course.name.
                o	The set of attributes (aYear, aSemester) is foreign key to academic_semester.

       •	class (_id [char(2)], cName [varchar (50)], aYear [int], aSemester [varchar(6)]_)
                o	The set of attributes (cName, aYear, aSemester) is foreign key to semCour.

       •	classTeacher (_cId [char(2)], cName [varchar(50)], aYear [int], aSemester [varchar(6)], tEmail [varchar (50)], tNumber [int]_)
                o	The set of attributes (tEmail, tNumber) is foreign key to teacher.
                o	The set of attributes (cId, cName, aYear, aSemester) is foreign key to class.

       •	classStudent (_cId [char(2)], cName [varchar(50)], aYear [int], aSemester [varchar(6)], sEmail [varchar (50)], sNumber [int]_)
                o	The set of attributes (sEmail, sNumber) is foreign key to student.
                o	The set of attributes (cId, cName, aYear, aSemester) is foreign key to class.

