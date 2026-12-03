# Ex08 CAMU Schedule using Bootstrap
## Date:2/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
    <title>Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    <br><br>
</head>

<body>

<table class="table" table-bordered>

    <tr class="bg-warning">
        <td>Day/Time</td>
        <td>Monday</td>
        <td>Tuesday</td>
        <td>Wednesday</td>
        <td>Thursday</td>
        <td>Friday</td>
        <td>Saturday</td>
    </tr>

    <tr>
        <td class="bg-warning" >08:00-09:30</td>
        <td>Python</td>
        <td>Free Slot</td>
        <td>FWAD</td>
        <td>Python</td>
        <td>Python</td>
        <td>Calculus</td>
    </tr>

    <tr>
        <td class="bg-warning">09:30-11:15</td>
        <td>FWAD</td>
        <td>Free Slot</td>
        <td>Free Slot</td>
        <td>German</td>
        <td>Free Slot</td>
        <td>German</td>
    </tr>

    <tr>
        <td class="bg-warning">11:30-12:15</td>
        <td>Mentor Meet</td>
        <td>Mentor Meet</td>
        <td>Mentor Meet</td>
        <td>Mentor Meet</td>
        <td>Mentor Meet</td>
        <td>Event</td>
    </tr>

    <tr>
        <td class="bg-warning">12:15-01:15</td>
        <td>Lunch Break</td>
        <td>Lunch Break</td>
        <td>Lunch Break</td>
        <td>Lunch Break</td>
        <td>Lunch Break</td>
        <td>Lunch Break</td>
    </tr>

    <tr>
        <td class="bg-warning">01:15-02:45</td>
        <td>Free Slot</td>
        <td>FWAD</td>
        <td>Free Slot</td>
        <td>CDS</td>
        <td>Free Slot</td>
        <td>Digital</td>
    </tr>

    <tr>
        <td class="bg-warning">03:00-04:30</td>
        <td>Free Slot</td>
        <td>EDM</td>
        <td>Calculus</td>
        <td>Digital</td>
        <td>BEEE</td>
        <td>EDM</td>
    </tr>

</table>

<br><br>

<table class="table" table-bordered>

    <caption>
        <b>SLOT TIME TABLE - Jhanani K [26013893]</b>
    </caption>

    <tr class="bg-info">
        <td>S.No</td>
        <td>Subject Code</td>
        <td>Subject Name</td>
    </tr>

    <tr>
        <td class="bg-info">1.</td>
        <td>19AI414</td>
        <td>Fundamentals of Web Application Development (FWAD)</td>
    </tr>

    <tr>
        <td class="bg-info">2.</td>
        <td>19AI301</td>
        <td>Python Programming (Python)</td>
    </tr>

    <tr>
        <td class="bg-info">3.</td>
        <td>19AI302</td>
        <td>Engineering Design And Modelling (EDM)</td>
    </tr>

    <tr>
        <td class="bg-info">4.</td>
        <td>19MA201</td>
        <td>Calculus and Matrix Algebra (Calculus)</td>
    </tr>

    <tr>
        <td class="bg-info">6.</td>
        <td>19EE404</td>
        <td>Digital Electronics (Digital)</td>
    </tr>

    <tr>
        <td class="bg-info">7.</td>
        <td>19GE626</td>
        <td>German Language A1 Basic (German)</td>
    </tr>

    <tr>
        <td class="bg-info">8.</td>
        <td>19EY708</td>
        <td>Career Development And Skills (CDS)</td>
    </tr>

    <tr>
        <td class="bg-info">9.</td>
        <td>19EE305</td>
        <td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td>
    </tr>

</table>

</body>
</html>


```

## OUTPUT:
![alt text](image.png)

![alt text](image-1.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
