# Jethro-Trading-Broker

<!DOCTYPE html>
<html>
<head>
<title>Ocheli Jethro</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<script src="https://s3.tradingview.com/tv.js"></script>
<style>
body{
  margin:0;
  font-family:Arial;
  background:#0b1426;
  color:#fff;
}

/* LOGIN */
.login{
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  height:100vh;
}

input{
  padding:12px;
  margin:10px;
  width:80%;
  border:none;
  border-radius:10px;
  box-sizing:border-box;
}

button{
  border:none;
  border-radius:10px;
  cursor:pointer;
}

/* APP */
.app{display:none;}

/* TOP BAR */
.topbar{
  display:flex;
  justify-content:space-between;
  padding:15px;
  background:#0f1c33;
  align-items:center;
}

.pair{
  font-size:18px;
  font-weight:bold;
}

/* CHART */
#chart{
  height:300px;
}

/* TIME BUTTONS */
.time{
  display:flex;
  justify-content:space-around;
  padding:10px;
}

.time button{
  background:#1c2a44;
  color:#fff;
  padding:8px 12px;
}

/* TRADE PANEL */
.trade-panel{
  padding:15px;
}

.amount{
  width:100%;
  padding:12px;
  background:#1c2a44;
  color:#fff;
  border:none;
  box-sizing:border-box;
}

/* BUY SELL */
.actions{
  display:flex;
  gap:10px;
  margin-top:10px;
}

.buy{
  flex:1;
  background:#1dd1a1;
  padding:15px;
  font-size:18px;
}

.sell{
  flex:1;
  background:#ff3b3b;
  padding:15px;
  font-size:18px;
}

/* BOTTOM NAV */
.nav{
  position:fixed;
  bottom:0;
  width:100%;
  background:#0f1c33;
  display:flex;
  justify-content:space-around;
  padding:10px;
}

.nav div{
  text-align:center;
  font-size:14px;
}

/* login buttons */
.login button{
  padding:12px;
  margin:5px;
  width:82%;
  font-size:16px;
  background:#1c2a44;
  color:#fff;
}
</style>
</head>

<body>

<!-- LOGIN -->
<div class="login" id="login">
  <h2>Login</h2>
  <input id="username" placeholder="Email" type="email">
  <input id="password" type="password" placeholder="Password">
  <button id="loginBtn">Login</button>
  <button id="signupBtn">Sign Up</button>
</div>

<!-- APP -->
<div class="app" id="app">

<!-- TOP BAR -->
<div class="topbar">
  <div class="pair" id="pair">BTC/USD</div>
  <div>
    $<span id="balance">0</span>
    <button id="logoutBtn" style="margin-left:10px; padding:5px 10px;">⎋</button>
  </div>
</div>

<!-- PRICE -->
<div style="padding:10px;">
  <h2 id="price">$0</h2>
</div>

<!-- CHART -->
<div id="chart"></div>

<!-- TIME -->
<div class="time">
  <button id="btcBtn">BTC</button>
  <button id="ethBtn">ETH</button>
</div>

<!-- TRADE -->
<div class="trade-panel">
  <input class="amount" id="amount" type="number" value="500" min="1">

  <div class="actions">
    <button class="buy" id="buyBtn">BUY</button>
    <button class="sell" id="sellBtn">SELL</button>
  </div>
  
  <button id="botBtn" style="
  width:100%;
  margin-top:10px;
  padding:12px;
  background:#ffaa00;
  color:#000;
  font-weight:bold;
">
🤖 Start Bot
</button>

  <p id="result"></p>
  <p id="timer"></p>
</div>

<div class="trade-panel">
  <h3>History</h3>
  <div id="history"></div>
</div>


<div class="trade-panel">
  <h3>Wallet</h3>

  <input id="depositAmount" type="number" placeholder="Enter amount" class="amount">

  <button id="depositBtn" style="
    width:100%;
    padding:12px;
    margin-top:10px;
    background:#1dd1a1;
  ">Deposit</button>

  <button id="withdrawBtn" style="
    width:100%;
    padding:12px;
    margin-top:10px;
    background:#ff3b3b;
  ">Withdraw</button>

  <p id="walletMsg"></p>
</div>

<!-- NAV -->
<div class="nav">
  <div>Trade</div>
  <div>Wallet</div>
  <div>Profile</div>
</div>

</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import {
  getAuth,
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword
} from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
import {
  getFirestore,
  doc,
  setDoc,
  getDoc,
  updateDoc
} from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

/* ── Firebase init ── */
const firebaseConfig = {
  apiKey: "AIzaSyB0I_cxnhYa_eL0-yucE_NVK0seRDgRP8Y",
  authDomain: "jethro-fx-trade.firebaseapp.com",
  projectId: "jethro-fx-trade",
  storageBucket: "jethro-fx-trade.appspot.com",
  messagingSenderId: "987724070859",
  appId: "1:987724070859:web:4760bae5359c5eda26804e"
};

const firebaseApp = initializeApp(firebaseConfig);
const auth        = getAuth(firebaseApp);
const db          = getFirestore(firebaseApp);

/* ── State ── */
let currentSymbol   = "BINANCE:BTCUSDT";
let lastPrice       = 0;
let priceInterval   = null;
let tradeInProgress = false;

/* ── DOM helpers ── */
const $  = id => document.getElementById(id);
const loginEl   = $("login");
const appEl     = $("app");
const balanceEl = $("balance");
const priceEl   = $("price");
const pairEl    = $("pair");
const resultEl  = $("result");
const timerEl   = $("timer");
const historyEl = $("history");
const amountEl  = $("amount");

/* ── Auto login ── */
window.addEventListener("load", () => {
  if (localStorage.getItem("user")) showApp();
});

/* ── Button wiring ── */
$("loginBtn").addEventListener("click", login);
$("signupBtn").addEventListener("click", signup);
$("logoutBtn").addEventListener("click", logout);
$("buyBtn").addEventListener("click",  () => trade("buy"));
$("sellBtn").addEventListener("click", () => trade("sell"));
$("btcBtn").addEventListener("click",  () => setPair("BTCUSDT", "BTC/USD"));
$("ethBtn").addEventListener("click",  () => setPair("ETHUSDT", "ETH/USD"));
$("depositBtn").addEventListener("click", deposit);
$("withdrawBtn").addEventListener("click", withdraw);


async function deposit() {
  const amount = Number(document.getElementById("depositAmount").value);
  const uid = localStorage.getItem("user");

  if (amount <= 0) {
    alert("Enter valid amount");
    return;
  }

  const ref = doc(db, "users", uid);
  const snap = await getDoc(ref);

  let bal = snap.data().balance || 0;
  bal += amount;

  await updateDoc(ref, { balance: bal });

  document.getElementById("walletMsg").innerText = "Deposit successful ✅";
  loadBalance();
}


async function withdraw() {
  const amount = Number(document.getElementById("depositAmount").value);
  const uid = localStorage.getItem("user");

  if (amount <= 0) {
    alert("Enter valid amount");
    return;
  }

  const ref = doc(db, "users", uid);
  const snap = await getDoc(ref);

  let bal = snap.data().balance || 0;

  if (amount > bal) {
    alert("Insufficient balance");
    return;
  }

  bal -= amount;

  await updateDoc(ref, { balance: bal });

  document.getElementById("walletMsg").innerText = "Withdrawal successful 💸";
  loadBalance();
}

/* ── Auth ── */
async function login() {
  const email    = $("username").value.trim();
  const password = $("password").value;
  if (!email || !password) { alert("Enter email and password"); return; }
  try {
    const cred = await signInWithEmailAndPassword(auth, email, password);
    localStorage.setItem("user", cred.user.uid);
    showApp();
  } catch (err) {
    alert("Login failed: " + err.message);
  }
}

async function signup() {
  const email    = $("username").value.trim();
  const password = $("password").value;
  if (!email || !password) { alert("Enter email and password"); return; }
  try {
    const cred = await createUserWithEmailAndPassword(auth, email, password);
    const uid  = cred.user.uid;
    await setDoc(doc(db, "users", uid), { balance: 1000, history: [] });
    alert("Account created! You can now log in.");
  } catch (err) {
    alert("Signup failed: " + err.message);
  }
}


let botRunning = false;
let botInterval = null;

document.getElementById("botBtn").addEventListener("click", toggleBot);

function toggleBot(){
  botRunning = !botRunning;

  let btn = document.getElementById("botBtn");

  if(botRunning){
    btn.innerText = "⛔ Stop Bot";
    startBot();
  } else {
    btn.innerText = "🤖 Start Bot";
    clearInterval(botInterval);
  }
}


function startBot(){
  botInterval = setInterval(() => {

    if(lastPrice === 0 || tradeInProgress) return;

    let random = Math.random();

    // Simple strategy
    if(random > 0.5){
      trade("buy");
    } else {
      trade("sell");
    }

  }, 8000); // every 8 seconds
}

function logout() {
  localStorage.removeItem("user");
  clearInterval(priceInterval);
  location.reload();
}

/* ── App init ── */
function showApp() {
  loginEl.style.display = "none";
  appEl.style.display   = "block";
  loadBalance();
  loadChart();
  getPrice();
  loadHistory();
  priceInterval = setInterval(getPrice, 3000);
}

/* ── Balance ── */
async function loadBalance() {
  const uid  = localStorage.getItem("user");
  const snap = await getDoc(doc(db, "users", uid));
  if (snap.exists()) {
    balanceEl.innerText = snap.data().balance.toLocaleString();
  }
}

/* ── Price ── */
async function getPrice() {
  try {
    const isBTC  = currentSymbol.includes("BTC");
    const coinId = isBTC ? "bitcoin" : "ethereum";
    const res    = await fetch(
      `https://api.coingecko.com/api/v3/simple/price?ids=${coinId}&vs_currencies=usd`
    );
    const data    = await res.json();
    const current = data[coinId].usd;

    priceEl.innerText = "$" + current.toLocaleString();
    if (lastPrice !== 0) {
      priceEl.style.color = current > lastPrice ? "#1dd1a1" : "#ff3b3b";
    }
    lastPrice = current;
  } catch {
    priceEl.innerText = "Error loading price";
  }
}

/* ── Trade ── */
async function trade(type) {
  if (tradeInProgress) { alert("Trade already in progress"); return; }
  if (lastPrice === 0)  { alert("Wait for price to load"); return; }

  const amount = Number(amountEl.value);
  if (amount <= 0) { alert("Enter a valid amount"); return; }

  const uid  = localStorage.getItem("user");
  const snap = await getDoc(doc(db, "users", uid));
  if (!snap.exists()) { alert("User data not found"); return; }

  let bal = snap.data().balance;
  if (amount > bal) { alert("Insufficient balance"); return; }

  tradeInProgress = true;
  const entryPrice = lastPrice;
  let timeLeft = 5;

  resultEl.innerText   = "Trading…";
  resultEl.style.color = "white";

  const countdown = setInterval(async () => {
    timerEl.innerText = "Time: " + timeLeft + "s";
    timeLeft--;

    if (timeLeft < 0) {
      clearInterval(countdown);

      const exitPrice = lastPrice;
      const win =
        (type === "buy"  && exitPrice > entryPrice) ||
        (type === "sell" && exitPrice < entryPrice);

      bal -= amount;
      if (win) {
        bal += amount * 1.9;
        resultEl.innerText   = "Profit! 🎉";
        resultEl.style.color = "#1dd1a1";
      } else {
        resultEl.innerText   = "Loss 😞";
        resultEl.style.color = "#ff3b3b";
      }

      timerEl.innerText = "";
      tradeInProgress   = false;

      await updateDoc(doc(db, "users", uid), { balance: bal });
      await saveHistory(uid, type, amount, win);
      loadBalance();
    }
  }, 1000);
}

/* ── History ── */
async function saveHistory(uid, type, amount, win) {
  try {
    const userRef = doc(db, "users", uid);
    const snap = await getDoc(userRef);

    if (!snap.exists()) return;

    let history = snap.data().history || [];

    history.unshift({
      type,
      amount,
      result: win ? "Win" : "Loss",
      time: new Date().toLocaleString()
    });

    await updateDoc(userRef, { history });

    renderHistory(history); // 🔥 instant UI update

  } catch (err) {
    console.error(err);
  }
}

async function loadHistory() {
  try {
    const uid = localStorage.getItem("user");
    if (!uid) return;

    const snap = await getDoc(doc(db, "users", uid));

    const container = document.getElementById("history");
    container.innerHTML = "";

    if (!snap.exists()) {
      container.innerText = "No user data found";
      return;
    }

    const history = snap.data().history || [];

    if (history.length === 0) {
      container.innerText = "No trades yet";
      return;
    }

    history.slice(0, 5).forEach(trade => {
      let div = document.createElement("div");

      div.style.padding = "6px 0";
      div.style.borderBottom = "1px solid #1c2a44";
      div.style.color = trade.result === "Win" ? "#1dd1a1" : "#ff3b3b";

      div.innerText = `${trade.type.toUpperCase()} $${trade.amount} — ${trade.result} (${trade.time || ""})`;

      container.appendChild(div); // ✅ THIS WAS MISSING
    });

  } catch (err) {
    console.error(err);
    document.getElementById("history").innerText = "Error loading history";
  }
}

/* ── Chart ── */
function loadChart() {
  $("chart").innerHTML = "";
  setTimeout(() => {
    new TradingView.widget({
      container_id: "chart",
      width:        "100%",
      height:       300,
      symbol:       currentSymbol,
      interval:     "1",
      theme:        "dark",
      style:        "1"
    });
  }, 300);
}

function setPair(symbol, name) {
  currentSymbol    = "BINANCE:" + symbol;
  pairEl.innerText = name;
  lastPrice        = 0;
  loadChart();
}
</script>
</body>
</html>