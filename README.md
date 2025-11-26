<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Iris Flower Price Prediction</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f6ff;
            padding: 40px;
        }
        .container {
            max-width: 500px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h2 {
            text-align: center;
            color: #333;
        }
        label {
            font-weight: bold;
        }
        input {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
            margin-bottom: 15px;
            border-radius: 6px;
            border: 1px solid #ccc;
        }
        button {
            padding: 10px;
            width: 100%;
            background: #007bff;
            border: none;
            color: white;
            font-size: 16px;
            border-radius: 6px;
            cursor: pointer;
        }
        button:hover {
            background: #0056b3;
        }
        .result {
            margin-top: 20px;
            padding: 15px;
            background: #e9f5ff;
            border-left: 5px solid #007bff;
            font-size: 20px;
            font-weight: bold;
        }
    </style>
</head>

<body>

<div class="container">
    <h2>Iris Flower Price Predictor</h2>

    <label>Sepal Length (cm)</label>
    <input type="number" id="sl" step="0.1" placeholder="e.g., 5.1">

    <label>Sepal Width (cm)</label>
    <input type="number" id="sw" step="0.1" placeholder="e.g., 3.5">

    <label>Petal Length (cm)</label>
    <input type="number" id="pl" step="0.1" placeholder="e.g., 1.4">

    <label>Petal Width (cm)</label>
    <input type="number" id="pw" step="0.1" placeholder="e.g., 0.2">

    <button onclick="predict()">Predict Price</button>

    <div id="result" class="result" style="display:none;"></div>
</div>

<script>
    // Simple linear model (you can replace coefficients with a trained model)
    function predict() {
        let sl = parseFloat(document.getElementById("sl").value);
        let sw = parseFloat(document.getElementById("sw").value);
        let pl = parseFloat(document.getElementById("pl").value);
        let pw = parseFloat(document.getElementById("pw").value);

        // Sample regression coefficients
        let price = 2 +
            (0.3 * sl) +
            (-0.2 * sw) +
            (0.5 * pl) +
            (-0.4 * pw);

        price = Math.max(0, price); // No negative prices

        document.getElementById("result").style.display = "block";
        document.getElementById("result").innerHTML =
            "Predicted Price: ₹ " + price.toFixed(2);
    }
</script>

</body>
</html>
