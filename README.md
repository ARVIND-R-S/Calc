# Ex.06 Design of a Standard Calculator
## Date:07-12-2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
calci.html
<html>
    <head>
        <title>
            CALCULATOR 
        </title>
        <link href="calcs.css" rel="stylesheet">
        <script src="cal.js"></script>
    </head>
    <body class="body">
            <h2>
                CALCULATOR
            </h2>
            <h2>
                ARVIND R S - (26017022)
            </h2>
        <div class="cont">
            <input type="text" disabled id="tbox"><br><br>
            <div class="calci">
                <div class="calc">
                    <button onclick="append('9')">9</button>
                    <button onclick="append('8')">8</button>
                    <button onclick="append('7')">7</button>
                    <button onclick="AC()">AC</button><br><br>
                </div>
                <div class="calc">
                    <button onclick="append('6')">6</button>
                    <button onclick="append('5')">5</button>
                    <button onclick="append('4')">4</button>
                    <button onclick="appendop('+')">+</button><br><br>
                </div>
                <div class="calc">
                    <button onclick="append('3')">3</button>
                    <button onclick="append('2')">2</button>
                    <button onclick="append('1')">1</button>
                    <button onclick="appendop('*')">*</button><br><br>
                </div>
                <div class="calc">
                    <button onclick="append('.')">.</button>
                    <button onclick="append('0')">0</button>
                    <button onclick="appendop('/')">/</button>
                    <button onclick="res()">=</button><br><br>
                </div>
            </div>
        </div>
    </body>
</html>

calcs.css
.cont{
    border:2px solid black;
    width:205px;
    padding:10px;
    margin-left:42%;
    background: linear-gradient(45deg,red,yellow,red);
}
.calci{
    diaplay:flex;
    justify-content: space-between;
}
.calc{
    display:flex;
    justify-content: space-between;
    padding:10px;
}
button{
    background-color:orange;
    width:50px;
    border-radius: 90%;
}
#tbox{
    padding:10px;
    padding-left: 25px;
}
h2{
    text-align: center;
}

cal.js
function append(a)
{
    document.getElementById('tbox').value += a;
}
function appendop(b)
{
    document.getElementById('tbox').value += b;
}
function res()
{
    var c = document.getElementById('tbox').value;
    document.getElementById('tbox').value = eval(c);
}
function AC()
{
    document.getElementById('tbox').value = "";
}
window.AC = AC;
```
## OUTPUT:
![alt text](<Screenshot (64).png>)
![alt text](<Screenshot (65).png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
