
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080b14">
  <title>CART3R</title>
  <link rel="manifest" href="manifest.json">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <div class="logo">CART<span>3</span>R</div>
    <div class="status"><i></i> SYSTEM ONLINE</div>
  </header>

  <main>
    <p class="eyebrow">PERSONAL COMMAND CENTER</p>
    <h1>Welcome back.</h1>
    <p class="muted">Your dashboard is ready.</p>

    <section class="clock-card">
      <p>LOCAL TIME</p>
      <div id="clock">--:--:--</div>
      <span id="date"></span>
    </section>

    <h2>COMMANDS</h2>
    <section class="grid">
      <button onclick="showPanel('Profile')">👤<b>Profile</b><small>Your account</small></button>
      <button onclick="showPanel('Tools')">🛠️<b>Tools</b><small>Useful utilities</small></button>
      <button onclick="showPanel('Notes')">📝<b>Notes</b><small>Quick notes</small></button>
      <button onclick="showPanel('Settings')">⚙️<b>Settings</b><small>Preferences</small></button>
    </section>

    <section class="panel" id="panel">
      <h2>System Activity</h2>
      <p class="muted">CART3R is running normally.</p>
    </section>
  </main>

  <footer>CART3R OS · VERSION 1.0</footer>
  <script src="app.js"></script>
</body>
</html>

* { box-sizing: border-box; }

body {
  margin: 0;
  background: #080b14;
  color: #f4f6ff;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px;
  border-bottom: 1px solid #20283b;
}

.logo { font-size: 25px; font-weight: 900; letter-spacing: 3px; }
.logo span { color: #55aaff; }

.status { color: #71e6a3; font-size: 10px; }
.status i {
  display: inline-block;
  width: 7px; height: 7px;
  background: #71e6a3;
  border-radius: 50%;
  margin-right: 5px;
}

main { padding: 25px 20px; max-width: 650px; margin: auto; }
.eyebrow { color: #55aaff; font-size: 11px; letter-spacing: 2px; }
h1 { font-size: 35px; margin-bottom: 5px; }
.muted { color: #8791a8; }

.clock-card, .panel {
  background: #111827;
  border: 1px solid #253149;
  border-radius: 18px;
  padding: 22px;
  margin: 28px 0;
}

.clock-card p { color: #8791a8; font-size: 11px; letter-spacing: 2px; }
#clock { font-size: 42px; font-weight: 700; }
#date { color: #8791a8; font-size: 13px; }

h2 { font-size: 15px; letter-spacing: 1px; }

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

button {
  background: #111827;
  color: white;
  border: 1px solid #253149;
  border-radius: 16px;
  padding: 20px;
  text-align: left;
  font-size: 23px;
  cursor: pointer;
}

button b, button small { display: block; }
button b { font-size: 15px; margin-top: 13px; }
button small { color: #8791a8; margin-top: 5px; font-size: 11px; }

.panel { min-height: 120px; }
.panel textarea {
  width: 100%;
  min-height: 120px;
  background: #080b14;
  color: white;
  border: 1px solid #253149;
  border-radius: 10px;
  padding: 12px;
  font: inherit;
}

footer {
  text-align: center;
  color: #59647a;
  font-size: 10px;
  padding: 25px;
}

function updateClock() {
  const now = new Date();
  document.getElementById("clock").textContent =
    now.toLocaleTimeString();
  document.getElementById("date").textContent =
    now.toLocaleDateString(undefined, {
      weekday: "long",
      month: "long",
      day: "numeric"
    });
}

setInterval(updateClock, 1000);
updateClock();

function showPanel(name) {
  const panel = document.getElementById("panel");

  if (name === "Notes") {
    panel.innerHTML = `
      <h2>Quick Notes</h2>
      <textarea id="notes" placeholder="Write something..."></textarea>
      <p class="muted">Notes save on this device.</p>
    `;

    const notes = document.getElementById("notes");
    notes.value = localStorage.getItem("cart3r-notes") || "";
    notes.addEventListener("input", () => {
      localStorage.setItem("cart3r-notes", notes.value);
    });
    return;
  }

  const descriptions = {
    Profile: "Your personal CART3R profile.",
    Tools: "Your utility tools will appear here.",
    Settings: "CART3R version 1.0 · Dark mode enabled."
  };

  panel.innerHTML = `<h2>${name}</h2><p class="muted">${descriptions[name]}</p>`;
}
