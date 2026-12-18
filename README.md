# Ex07 Smiley Drawing using HTML5 Canvas
## Date:18/12/26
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
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 30px;
        }
        canvas {
            border: 2px solid black;
        }
    </style>
</head>
<body>
    <h3>SMILEY DRAWING - logesh s (26019011)</h3>
    <canvas id="myCanvas" width="300" height="300"></canvas>

    <script>
        let canvas = document.getElementById("myCanvas");
        let ctx = canvas.getContext("2d");

        // Face
        ctx.beginPath();
        ctx.arc(150, 150, 110, 0, Math.PI * 2);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Left eye
        ctx.beginPath();
        ctx.arc(115, 120, 12, 0, Math.PI * 2);
        ctx.fillStyle = "black";
        ctx.fill();

        // Right eye
        ctx.beginPath();
        ctx.arc(185, 120, 12, 0, Math.PI * 2);
        ctx.fillStyle = "black";
        ctx.fill();

        // Nose
        ctx.beginPath();
        ctx.arc(150, 155, 8, -Math.PI / 2, Math.PI / 2);
        ctx.stroke();

        // Smile
        ctx.beginPath();
        ctx.arc(150, 160, 60, 0.2 * Math.PI, 0.8 * Math.PI);
        ctx.stroke();
    </script>
</body>
</html>
```

## OUTPUT
<img width="1344" height="756" alt="exp 7" src="https://github.com/user-attachments/assets/fe6fb324-462d-4bca-b7be-05c9c7865bdf" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
