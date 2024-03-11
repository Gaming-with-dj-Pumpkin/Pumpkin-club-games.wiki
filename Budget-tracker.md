# Budget tracker 

Here is the HTML code

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Budget Tracker</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>Budget Tracker</h1>
        <div class="balance">
            <h2>Your Balance: $<span id="balance">0.00</span></h2>
        </div>
        <form id="transaction-form">
            <label for="text">Text</label>
            <input type="text" id="text" placeholder="Enter text...">
            <label for="amount">Amount</label>
            <input type="number" id="amount" placeholder="Enter amount...">
            <button type="submit">Add Transaction</button>
        </form>
        <h3>History</h3>
        <ul id="history" class="list">
            <!-- Transactions will be dynamically added here -->
        </ul>
    </div>
    <script src="script.js"></script>
</body>
</html>

CSS code

body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

.container {
    max-width: 600px;
    margin: 20px auto;
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 5px;
    background-color: #f9f9f9;
}

h1, h2, h3 {
    text-align: center;
}

.balance {
    margin-bottom: 20px;
}

.balance h2 {
    margin: 0;
}

form label {
    display: block;
    margin-bottom: 5px;
}

form input[type="text"],
form input[type="number"] {
    width: 100%;
    padding: 8px;
    margin-bottom: 10px;
    border-radius: 5px;
    border: 1px solid #ccc;
}

form button {
    width: 100%;
    padding: 10px;
    background-color: #007bff;
    color: #fff;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

form button:hover {
    background-color: #0056b3;
}

.list {
    list-style-type: none;
    padding: 0;
}

.list li {
    padding: 10px;
    margin-bottom: 5px;
    border-radius: 5px;
}

.list .plus {
    background-color: #d4edda;
}

.list .minus {
    background-color: #f8d7da;
}


JavaScript 

const balance = document.getElementById('balance');
const textInput = document.getElementById('text');
const amountInput = document.getElementById('amount');
const historyList = document.getElementById('history');
const form = document.getElementById('transaction-form');

let transactions = [];

function addTransaction(text, amount) {
    const transaction = {
        id: generateID(),
        text: text,
        amount: +amount
    };

    transactions.push(transaction);
    updateBalance();
    addTransactionToHistory(transaction);
}

function generateID() {
    return Math.floor(Math.random() * 1000000);
}

function updateBalance() {
    const total = transactions.reduce((acc, curr) => acc + curr.amount, 0).toFixed(2);
    balance.innerText = total;
}

function addTransactionToHistory(transaction) {
    const sign = transaction.amount < 0 ? '-' : '+';
    const item = document.createElement('li');

    item.classList.add(transaction.amount < 0 ? 'minus' : 'plus');
    item.innerHTML = `
        ${transaction.text} <span>${sign}$${Math.abs(transaction.amount)}</span>
        <button class="delete-btn" onclick="removeTransaction(${transaction.id})">x</button>
    `;

    historyList.appendChild(item);
}

function removeTransaction(id) {
    transactions = transactions.filter(transaction => transaction.id !== id);
    init();
}

function init() {
    historyList.innerHTML = '';
    transactions.forEach(addTransactionToHistory);
    updateBalance();
}

form.addEventListener('submit', e => {
    e.preventDefault();

    const text = textInput.value.trim();
    const amount = amountInput.value.trim();

    if (text === '' || amount === '') return;

    addTransaction(text, amount);
    textInput.value = '';
    amountInput.value = '';
});

init();

