<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Currency Converter</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .converter {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0px 0px 10px rgba(0,0,0,0.1);
      width: 300px;
    }
    select, input, button {
      width: 100%;
      padding: 8px;
      margin: 5px 0;
      font-size: 16px;
    }
    button {
      background: #007BFF;
      color: white;
      border: none;
      cursor: pointer;
    }
    button:hover {
      background: #0056b3;
    }
    h2 {
      text-align: center;
    }
  </style>
</head>
<body>

<div class="converter">
  <h2>Currency Converter</h2>
  <input type="number" id="amount" placeholder="Enter amount" />
  <select id="from"></select>
  <select id="to"></select>
  <button onclick="convertCurrency()">Convert</button>
  <h3 id="result"></h3>
</div>

<script>
  const from = document.getElementById("from");
  const to = document.getElementById("to");
  const result = document.getElementById("result");

  // Fetch currency list
  fetch("https://api.exchangerate-api.com/v4/latest/USD")
    .then(res => res.json())
    .then(data => {
      let currencies = Object.keys(data.rates);
      currencies.forEach(currency => {
        let option1 = document.createElement("option");
        option1.value = currency;
        option1.text = currency;
        from.add(option1);

        let option2 = document.createElement("option");
        option2.value = currency;
        option2.text = currency;
        to.add(option2);
      });
      from.value = "USD";
      to.value = "PKR";
    });

  function convertCurrency() {
    let amount = document.getElementById("amount").value;
    let fromCurrency = from.value;
    let toCurrency = to.value;

    if (amount === "" || amount <= 0) {
      alert("Please enter a valid amount");
      return;
    }

    fetch(`https://api.exchangerate-api.com/v4/latest/${fromCurrency}`)
      .then(res => res.json())
      .then(data => {
        let rate = data.rates[toCurrency];
        let converted = (amount * rate).toFixed(2);
        result.innerText = `${amount} ${fromCurrency} = ${converted} ${toCurrency}`;
      });
  }
</script>

</body>
</html>
