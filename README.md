<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ماشین حساب پیشرفته</title>
<style>
    body {
        font-family: 'Tahoma', sans-serif;
        background: linear-gradient(135deg, #1f1c2c, #928dab);
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        margin: 0;
        transition: background 0.5s;
    }
    .calculator {
        background: rgba(255,255,255,0.1);
        border-radius: 20px;
        box-shadow: 0 0 20px rgba(0,0,0,0.4);
        padding: 20px;
        backdrop-filter: blur(15px);
        width: 300px;
    }
    .display {
        width: 100%;
        height: 60px;
        background: rgba(0,0,0,0.2);
        border: none;
        border-radius: 10px;
        font-size: 1.5rem;
        color: white;
        text-align: right;
        padding: 10px;
        margin-bottom: 10px;
    }
    .history {
        height: 50px;
        overflow-x: auto;
        color: #ddd;
        font-size: 0.9rem;
        margin-bottom: 10px;
    }
    .buttons {
        display: grid;
        grid-template-columns: repeat(4, 60px);
        gap: 10px;
    }
    button {
        height: 60px;
        border: none;
        border-radius: 15px;
        font-size: 1.2rem;
        font-weight: bold;
        background: rgba(255,255,255,0.15);
        color: white;
        cursor: pointer;
        transition: all 0.2s ease;
    }
    button:hover {
        background: rgba(255,255,255,0.3);
        transform: scale(1.08);
    }
    .equal {
        background: #ff9800;
        color: white;
    }
    .equal:hover {
        background: #e68900;
    }
    .mode-toggle {
        grid-column: span 4;
        background: #4cafef;
    }
    .mode-toggle:hover {
        background: #2f91d4;
    }
</style>
</head>
<body>

<div class="calculator">
    <div class="history" id="history"></div>
    <input type="text" id="display" class="display" disabled>
    <div class="buttons">
        <button onclick="clearDisplay()">C</button>
        <button onclick="appendValue('%')">%</button>
        <button onclick="appendValue('**')">^</button>
        <button onclick="deleteLast()">⌫</button>

        <button onclick="appendValue('√')">√</button>
        <button onclick="appendValue('/')">÷</button>
        <button onclick="appendValue('*')">×</button>
        <button onclick="appendValue('-')">−</button>

        <button onclick="appendValue('7')">7</button>
        <button onclick="appendValue('8')">8</button>
        <button onclick="appendValue('9')">9</button>
        <button onclick="appendValue('+')">+</button>

        <button onclick="appendValue('4')">4</button>
        <button onclick="appendValue('5')">5</button>
        <button onclick="appendValue('6')">6</button>
        <button class="equal" onclick="calculate()">=</button>

        <button onclick="appendValue('1')">1</button>
        <button onclick="appendValue('2')">2</button>
        <button onclick="appendValue('3')">3</button>
        <button onclick="appendValue('.')">.</button>

        <button onclick="appendValue('0')" style="grid-column: span 2;">0</button>
        <button class="mode-toggle" onclick="toggleMode()">🌙 / ☀️ تغییر حالت</button>
    </div>
</div>

<script>
    let display = document.getElementById('display');
    let historyDiv = document.getElementById('history');
    let darkMode = true;

    function appendValue(value) {
        if (value === '√') {
            display.value += 'Math.sqrt(';
        } else {
            display.value += value;
        }
    }

    function clearDisplay() {
        display.value = '';
    }

    function deleteLast() {
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        try {
            let expression = display.value.replace('%', '/100');
            let result = eval(expression);
            historyDiv.innerHTML += `<div>${display.value} = ${result}</div>`;
            display.value = result;
        } catch {
            display.value = 'خطا';
        }
    }

    function toggleMode() {
        darkMode = !darkMode;
        if (darkMode) {
            document.body.style.background = "linear-gradient(135deg, #1f1c2c, #928dab)";
        } else {
            document.body.style.background = "linear-gradient(135deg, #fdfbfb, #ebedee)";
        }
    }
</script>

</body>
</html>
