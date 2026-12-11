
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<meta name="theme-color" content="#090b12">
<title>CART3R</title>

<style>
* {
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
}

body {
  margin: 0;
  background: #090b12;
  color: #f5f5f5;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
}

header {
  padding: 22px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #252a36;
}

.logo {
  font-size: 26px;
  font-weight: 900;
  letter-spacing: 3px;
}

.logo span { color: #e04b59; }

.status {
  color: #60db9b;
  font-size: 10px;
  letter-spacing: 1px;
}

main {
  padding: 25px 19px;
  max-width: 650px;
  margin: auto;
}

.eyebrow {
  color: #e04b59;
  letter-spacing: 2px;
  font-size: 11px;
}

h1 {
  font-size: 36px;
  margin: 10px 0 5px;
}

.muted { color: #8992a5; }

.clock {
  background: linear-gradient(135deg,#24121a,#111827);
  border: 1px solid #48232e;
  padding: 24px;
  border-radius: 19px;
  margin: 28px 0;
}

.clock-label {
  font-size: 11px;
  color: #a7aabb;
  letter-spacing: 2px;
}

#time {
  font-size: 39px;
  font-weight: 800;
  margin: 10px 0;
}

#date {
  color: #a7aabb;
  font-size: 13px;
}

h2 {
  font-size: 14px;
  letter-spacing: 1.5px;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.tile {
  background: #141925;
  border: 1px solid #293143;
  border-radius: 16px;
  padding: 19px;
  color: white;
  text-align: left;
  min-height: 120px;
  font-size: 25px;
  cursor: pointer;
}

.tile strong {
  display: block;
  font-size: 15px;
  margin-top: 13px;
}

.tile small {
  display: block;
  color: #8992a5;
  margin-top: 5px;
  font-size: 11px;
}

.panel {
  background: #141925;
  border: 1px solid #293143;
  border-radius: 17px;
  padding: 20px;
  margin-top: 25px;
  min-height: 160px;
}

.panel h2 { font-size: 17px; }

textarea, input {
  width: 100%;
  background: #090b12;
  color: white;
  border: 1px solid #343c4d;
  border-radius: 10px;
  padding: 13px;
  font-size: 15px;
  margin-top: 10px;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.action {
  background: #a72e42;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 12px 17px;
  margin-top: 12px;
  font-weight: bold;
  cursor: pointer;
}

footer {
  text-align: center;
  color: #687187;
  font-size: 10px;
  padding: 30px;
  letter-spacing: 2px;
}
</style>
</head>

<body>

<header>
  <div class="logo">CART<span>3</span>R</div>
  <div class="status">● SYSTEM ONLINE</div>
</header>

<main>

<p class="eyebrow">PERSONAL COMMAND CENTER</p>
<h1>Welcome back.</h1>
<p class="muted">Your system is ready.</p>

<section class="clock">
  <div class="clock-label">LOCAL TIME</div>
  <div id="time">--:--:--</div>
  <div id="date"></div>
</section>

<h2>COMMAND CENTER</h2>

<section class="grid">
  <button class="tile" onclick="openPanel('home')">
    🏠
    <strong>Dashboard</strong>
    <small>System overview</small>
  </button>

  <button class="tile" onclick="openPanel('profile')">
    👤
    <strong>Profile</strong>
    <small>Your account</small>
  </button>

  <button class="tile" onclick="openPanel('notes')">
    📝
    <strong>Notes</strong>
    <small>Save your thoughts</small>
  </button>

  <button class="tile" onclick="openPanel('tools')">
    🛠️
    <strong>Tools</strong>
    <small>Useful utilities</small>
  </button>

  <button class="tile" onclick="openPanel('settings')">
    ⚙️
    <strong>Settings</strong>
    <small>System preferences</small>
  </button>

  <button class="tile" onclick="openPanel('about')">
    ℹ️
    <strong>About</strong>
    <small>System information</small>
  </button>
</section>

<section class="panel" id="panel">
  <h2>System Activity</h2>
  <p class="muted">CART3R is online and ready.</p>
</section>

</main>

<footer>CART3R OS · VERSION 1.0</footer>

<script>
function updateClock() {
  const now = new Date();

  document.getElementById("time").textContent =
    now.toLocaleTimeString();

  document.getElementById("date").textContent =
    now.toLocaleDateString(undefined, {
      weekday: "long",
      month: "long",
      day: "numeric",
      year: "numeric"
    });
}

updateClock();
setInterval(updateClock, 1000);

function openPanel(page) {
  const panel = document.getElementById("panel");

  if (page === "home") {
    panel.innerHTML = `
      <h2>System Activity</h2>
      <p class="muted">CART3R is online and ready.</p>
    `;
  }

  if (page === "profile") {
    panel.innerHTML = `
      <h2>Your Profile</h2>
      <p class="muted">Welcome to CART3R.</p>
      <p>Account: Local User</p>
      <p>System: CART3R 1.0</p>
    `;
  }

  if (page === "notes") {
    panel.innerHTML = `
      <h2>Your Notes</h2>
      <textarea id="notes" placeholder="Write something..."></textarea>
      <p class="muted">Notes automatically save on this device.</p>
    `;

    const notes = document.getElementById("notes");

    notes.value = localStorage.getItem("cart3r-notes") || "";

    notes.addEventListener("input", () => {
      localStorage.setItem("cart3r-notes", notes.value);
    });
  }

  if (page === "tools") {
    panel.innerHTML = `
      <h2>Tools</h2>
      <p class="muted">Simple built-in utilities.</p>
      <button class="action" onclick="showDate()">Show today's date</button>
      <p id="tool-result"></p>
    `;
  }

  if (page === "settings") {
    panel.innerHTML = `
      <h2>Settings</h2>
      <p class="muted">CART3R preferences</p>
      <p>Theme: Dark</p>
      <p>Version: 1.0</p>
      <p>Status: Online</p>
    `;
  }

  if (page === "about") {
    panel.innerHTML = `
      <h2>About CART3R</h2>
      <p class="muted">
        Your personal command center.
        Designed for mobile devices.
      </p>
      <p>Version 1.0</p>
      <p>Platform: iPhone Safari</p>
    `;
  }
}

function showDate() {
  document.getElementById("tool-result").textContent =
    new Date().toDateString();
}
</script>

</body>
</html>
