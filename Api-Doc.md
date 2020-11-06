> Chat (/chat)
##### Get
```diff
 / #Get All message Info - _id(Course id) , courseCode , chatList [_id,userId,message,date]
```
##### Get
```diff
 /:courseCode #Get message by course code - _id(Course id) , courseCode , chatList [_id,userId,message,date]
```
##### Post
```diff
 /message:courseCode #send a message - userId,message
```



> Library (/library)
###### 📚 bookid **( ex 5f962f6f258b8e0ee8b1c5a4 [_id])**
##### Get
```diff
 / #Get All Book Info - name , author , edition(- by default) , category,total , available , students[] , 
```
##### Get
```diff
 /:bookid #Get single Book Info - name , author , edition(- by default) , category , total , available , students[] , 
```
##### Get
```diff
 /category/:bookid # Book Info based on category- name , author , edition(- by default) , category , total , available , students[] , 
```
##### Post
```diff
 / # Add New book - name , author , edition(- by default) ,category , total
```

##### Patch
```diff
 /:bookid # update book info 
```
##### Patch
```diff
 /borrow/:bookid # borrow a book to a student - studentId(ex 16255008)
```
##### Patch
```diff
 /borrowreturn/:bookid # remove student from a book - studentId(ex 16255008) 
```
##### Delete
```diff
 /:bookid # remove a book 
```
> Faculty (/faculty)
##### Get
```diff
 / #Get All Faculty Info - userId , name , more (link to get individual info)
```
```diff
 /:facultyId #Get All Faculty Info - userId , name , password , phone , mail ,dept
```
##### Post
```diff
 / # Add New Faculty - userId , name , password, phone, mail ,dept
```
##### Patch
```diff
 /:facultyId # update single Faculty info - userId , name , password, phone, mail ,dept
```
##### Delete
```diff
 /:facultyId # Remove single Faculty 
```

> Course (/course)
##### Get
```diff
 /all # Get All course Info - Number Of course , Courses[id , CourseCode,CourseName,CourseCredit,Faculty,FacultyInfo(link to get that faculty) 
```
```diff
 /:courseCode # Get single course Info -  _id , CourseCode , courseName , courseCredit , facultyId
```
```diff
 /all/faculty/:facultyId # Get courses by faculty -  _id , CourseCode , courseName , courseCredit
```
##### Post
```diff
 / # add new course -  code , name , credit , faculty
```
##### Patch
```diff
 /:courseCode # update single course info - code , name , credit , faculty
```
##### Delete
```diff
 /remove/:courseCode # remove single course info
```
```diff
 /remove/all # remove all course info
```
> Course Notice (/coursenotice)
##### Get
```diff
 / # get All notice - Number of notice , NoticeTitle, NoticeDetails , CourseCode , Faculty , Date , more [course(link - Get that course info) , faculty(link - get faculty of that notice)]
```
```diff
 /recent # get recent notice(5) - NoticeTitle, NoticeDetails , CourseCode , Faculty , Date , more [course(link - Get that course info) , faculty(link - get faculty of that notice)]
```
```diff
 /:courseCode # all notice by course - Number of Notice ,  NoticeTitle, NoticeDetails , CourseCode , Faculty , Date
```
```diff
 /:courseCode/:title # all single notice - noticeTitle, noticeDetails , courseCode , faculty , date
```
##### Post
```diff
 / # add new notice - NoticeTitle, NoticeDetails , CourseCode , Faculty "At the same time , notice will be send to students mail ,registar this course"
```
##### Patch
```diff
 /:noticeId # update notice info -  noticeTitle, noticeDetails , courseCode , faculty , date
```
##### Delete
```diff
 /:noticeId # remove a notice 
```
> Student (/student)
##### Get
```diff
 / # Get All Student info -  Number Of Student , id , Name ,Dept ,Phone , Mail , TotalCourse , CourseList
```
```diff
 /:studentId # Get Single Student info - id , Name , Dept , Phone , Mail,CourseList
```
##### Post
```diff
 / # Add new Student -  userId , name ,dept ,password,Phone , Mail.
```
```diff
 /addcourse # Insert Course to Student - studentId(userId) ,courseList[]
```
##### Delete 
```diff
 /removecourse/:studentId # Remove Course from a Student - studentId(userId) ,course
```
```diff
 /:studentId # Remove a Student
```
> Faculty Auth (/faculty/auth)
##### Post
```diff
 /login # Log in a faculty - facultyId , facultyPassword - message , token
```
```diff
 /logout # Log out a faculty 
```

