<<<<<<< HEAD
# Ex03 Time Table
## Date:30-11-2026
## Ref no:26019228
=======
# Ex04Time Table
## Date:

>>>>>>> 8a02bfd5ad2e79498a5c22e819f5ed6ad756670a
## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Slot  Timetable</title>
    <style>
        table {
            width: 100%;
            border-collapse: collapse;
            font-family: Georgia, serif;
            text-align: center;
        }

        th {
            background-color: #202b3e;
            color: white;
            padding: 12px;
        }

        td {
            border: 2px solid #e1e4e8;
            padding: 13px;
            color: #263b65;
        }

        .day {
            background-color: #edf1f8;
            color: #263348;
        }

        .python {
            background-color: #dce9fc;
        }

        .calculus {
            background-color: #f9e3f0;
        }

        .edm {
            background-color: #fff1bf;
        }

        .web {
            background-color: #d9f8e5;
        }

        .beee {
            background-color: #dfe4ff;
        }

        .ca {
            background-color: #f0e1fa;
        }

        .cyber {
            background-color: #fbe1e2;
        }

        .empty {
            color: #87909c;
        }
    </style>
</head>

<body>

<img src="/static/logo.png" height="100" width="540">
<h2 style="text-align:center;">Slot Timetable   Naveenkumar M (26019228)</h2>

<table>
    <tr>
        <th>Days</th>
        <th>8:00- 9:30 AM</th>
        <th>9:45 - 11:15 AM</th>
        <th>1:15 - 2:45  PM</th>
        <th>3:00 - 4:30 PM</th>
    </tr>

    <tr>
        <td class="day">Monday</td>
        <td class="python">Python</td>
        <td class="calculus">Calculus</td>
        <td class="empty">-</td>
        <td class="web">Web</td>
    </tr>

    <tr>
        <td class="day">Tuesday</td>
        <td class="python">Python</td>
        <td class="edm">EDM</td>
        <td class="calculus">Calculus</td>
        <td class="empty">-</td>
    </tr>

    <tr>
        <td class="day">Wednesday</td>
        <td class="empty">-</td>
        <td class="empty">-</td>
        <td class="python">Python</td>
        <td class="beee">BEEE</td>
    </tr>

    <tr>
        <td class="day">Thursday</td>
        <td class="empty">-</td>
        <td class="ca">CA</td>
        <td class="web">Web</td>
        <td class="edm">EDM</td>
    </tr>

    <tr>
        <td class="day">Friday</td>
        <td class="cyber">Cyber</td>
        <td class="empty">-</td>
        <td class="empty">-</td>
        <td class="empty">-</td>
    </tr>

    <tr>
        <td class="day">Saturday</td>
        <td class="ca">CA</td>
        <td class="cyber">Cyber</td>
        <td class="web">Web</td>
        <td class="empty">-</td>
    </tr>

</table>

</body>
</html>
<html>
<head>
    <title>Subject Details</title>
</head>
<body>

<table border="1" width="100%" cellspacing="2" cellpadding="5">

    <tr>
        <th>S. No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>

    <tr>
        <td align="center">1.</td>
        <td align="center">119EE305</td>
        <td>Basic Electrical,Electroins and Measurement Engineering (BEEE)</td>
    </tr>

    <tr>
        <td align="center">2.</td>
        <td align="center">19AI301</td>
        <td>Python Programming </td>
    </tr>     
    <tr>
        <td align="center">3.</td>
        <td align="center">19CS305</td>
        <td>Computer Architecture </td>
    </tr>     

    <tr>
        <td align="center">4.</td>
        <td align="center">19AI414</td>
        <td>Fundamental of Web Application and Development (FWAD)</td>
    </tr>

    <tr>
        <td align="center">5.</td>
        <td align="center">19CS418</td>
        <td>Cyber Law and Compliance(cyber)</td>
    </tr>

    <tr>
        <td align="center">6.</td>
        <td align="center">19MA201</td>
        <td>Calculus and Matrix Algebra (MAT)</td>
    </tr>
    <tr>
        <td align="center">7.</td>
        <td align="center">19AI302</td>
        <td>Engineering Design and Modeling(EDM)</td>
    </tr>

</table>

</body>
</html>
~~~

## OUTPUT

![alt text](image.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
