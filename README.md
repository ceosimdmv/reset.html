# reset.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Reset Protocol</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body {
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
    background: #0f1115;
    color: #fff;
    margin: 0;
    padding: 20px;
  }

  h1 {
    text-align: center;
    font-weight: 500;
  }

  .buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
    margin: 20px 0;
  }

  button {
    padding: 12px 16px;
    border: none;
    border-radius: 10px;
    background: #1f2430;
    color: white;
    font-size: 14px;
  }

  button.active {
    background: #4a90e2;
  }

  .section {
    margin-top: 20px;
  }

  .card {
    background: #1a1f2b;
    padding: 12px;
    border-radius: 10px;
    margin-bottom: 10px;
  }

  input {
    width: 70%;
    padding: 10px;
    border-radius: 8px;
    border: none;
    margin-right: 5px;
  }

  .add-btn {
    padding: 10px;
    border-radius: 8px;
    background: #4a90e2;
  }

</style>
</head>
<body>

<h1>Reset Protocol</h1>

<div class="buttons">
  <button onclick="selectState('hot')">Hot</button>
  <button onclick="selectState('nauseous')">Nauseous</button>
  <button onclick="selectState('tired')">Tired</button>
  <button onclick="selectState('restless')">Restless</button>
  <button onclick="selectState('unclear')">Unclear</button>
</div>

<div id="content"></div>

<script>
let currentState = "";

let data = JSON.parse(localStorage.getItem("resetData")) || {
  hot: ["Cold shower", "Drink electrolytes", "Reduce direct AC"],
  nauseous: ["Sip water slowly", "Light food (banana/egg)", "Lie down"],
  tired: ["Eat eggs", "Hydrate", "Rest in cool space"],
  restless: ["Walk slowly", "Sit and breathe", "Reduce stimulation"],
  unclear: ["Sit quietly", "Drink water", "Do one simple task"]
};

function selectState(state) {
  currentState = state;
  render();
}

function render() {
  if (!currentState) return;

  let html = `<div class="section"><h3>${currentState.toUpperCase()}</h3>`;

  data[currentState].forEach((item, index) => {
    html += `<div class="card">${item}</div>`;
  });

  html += `
    <div class="section">
      <input id="newItem" placeholder="Add solution..." />
      <button class="add-btn" onclick="addItem()">+</button>
    </div>
  `;

  html += `</div>`;
  document.getElementById("content").innerHTML = html;
}

function addItem() {
  let input = document.getElementById("newItem");
  if (!input.value) return;

  data[currentState].push(input.value);
  localStorage.setItem("resetData", JSON.stringify(data));
  input.value = "";
  render();
}
</script>

</body>
</html>
