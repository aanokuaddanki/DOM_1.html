# DOM_1.html<!DOCTYPE html>
<html>
<head>
    <title>DOM Example</title>
    <style>
        #box {
            width: 200px;
            padding: 20px;
            background-color: lightblue;
            text-align: center;
            margin-top: 10px;
        }
    </style>
</head>
<body>

    <h2 id="heading">Welcome to DOM</h2>

    <botton onclick="changeContent()">Click Me</botton>

    <div id="box">This is a box</div>

    <script>
        function changeContent() {
            // Accessing elements using DOM
            document.getElementById("heading").innerHTML = "DOM Updated!;"

            // Change styles
            document.getElementById("box").style.backgroundColor = "lightgreen";
            document.getElementById("box").style.color = "blue";
            document.getElementById("box").style.innerHTML = "Content changed using DOM";

        }
    </script>
</body>
</html>
