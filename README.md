# Ex02 Time Table
## Date:08-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~

index.html  

<!DOCTYPE html>
<html>
<head>
    <title>My Slot Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            text-align: center;
        }

        h1 {
            color: darkblue;
        }

        table {
            width: 95%;
            margin: 30px auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 2px solid black;
            padding: 15px;
            text-align: center;
        }

        th {
            background-color: #34495e;
            color: white;
        }

        td {
            background-color: #e8f4f8;
        }
    </style>
</head>

<body>

    <h1>MY COLLEGE SLOT TIMETABLE</h1>

    <table>
        <tr>
            <th>Day</th>
            <th>8:00 - 9:29</th>
            <th>9:45 - 11:14</th>
            <th>1:15 - 2:44</th>
            <th>3:00 - 4:29</th>
        </tr>

        <tr>
            <th>Monday</th>
            <td>Computer Architecture</td>
            <td>Python Programming</td>
            <td>Japanese</td>
            <td>FOWA</td>
        </tr>

        <tr>
            <th>Tuesday</th>
            <td>Communicative English</td>
            <td>Communicative English</td>
            <td>-</td>
            <td>-</td>
        </tr>

        <tr>
            <th>Wednesday</th>
            <td>Calculus and Matrix</td>
            <td>-</td>
            <td>-</td>
            <td>EMPD</td>
        </tr>

        <tr>
            <th>Thursday</th>
            <td>Python Programming</td>
            <td>Japanese Language</td>
            <td>FOWA</td>
            <td>EMPD</td>
        </tr>

        <tr>
            <th>Friday</th>
            <td>Python Programming</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>

        <tr>
            <th>Saturday</th>
            <td>Calculus and Matrix</td>
            <td>Computer Architecture</td>
            <td>FOWA</td>
            <td>-</td>
        </tr>

    </table>

</body>
</html>

view.py

from django.shortcuts import render

def home(request):
    return render(request, 'index.html')


url.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-08 192528.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
