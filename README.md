# Ex07 Smiley Drawing using HTML5 Canvas
## Date:06/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
<head>
    <title>Sathiya face</title>

</head>
<body>
<canvas id="graph" width="800" height="500"></canvas>

<script>
var c=document.getElementById('graph');
var ctx=c.getContext('2d');

ctx.beginPath();
ctx.arc(350,200,150,0,2*Math.PI);
ctx.fillStyle='lime';
ctx.strokeStyle='black';
ctx.lineWidth=2;
ctx.stroke();
ctx.fill();

ctx.beginPath();
ctx.ellipse(295,160,32,22,0,0,2*Math.PI);
ctx.fillStyle='white';
ctx.stroke();
ctx.fill();

ctx.beginPath();
ctx.ellipse(405,160,32,22,0,0,2*Math.PI);
ctx.stroke();
ctx.fill();

ctx.beginPath();
ctx.arc(295,160,13,0,2*Math.PI);
ctx.fillStyle='black';
ctx.fill();

ctx.beginPath();
ctx.arc(405,160,13,0,2*Math.PI);
ctx.fill();

ctx.beginPath();
ctx.moveTo(270,255);
ctx.lineTo(430,255);
ctx.lineTo(410,290);
ctx.lineTo(350,305);
ctx.lineTo(290,290);
ctx.closePath();
ctx.fillStyle='red';
ctx.stroke();
ctx.fill();

ctx.font='bold 35px Arial';
ctx.fillStyle='blue';
ctx.fillText('Tharun.R(26016280)',25,40);

</script>







</body>



</html>
```


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
