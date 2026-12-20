# Mr-Tech-robot-
Mr Tech Robot - Simple tech advice for phone, internet, apps and online safety. Advice only.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mr Tech Robot - Tech Advice</title>
<style>
body{font-family:Arial,sans-serif;margin:0;background:#f4f6f8;color:#222}
header{background:#111;color:#fff;text-align:center;padding:30px 15px}
header h1{margin:0;font-size:32px}
header p{margin:8px 0 0;color:#ddd}
.robot{font-size:60px}
main{max-width:700px;margin:auto;padding:20px}
.card{background:#fff;padding:18px;border-radius:12px;margin:15px 0;box-shadow:0 2px 8px rgba(0,0,0,.08)}
.card h2{margin-top:0;color:#111}
button{background:#111;color:#fff;border:0;padding:14px 18px;border-radius:10px;width:100%;font-size:16px;cursor:pointer}
#tip{background:#eef6ff;padding:15px;border-radius:10px;margin-top:15px;font-weight:bold}
footer{text-align:center;padding:20px;color:#666;font-size:14px}
a.btn{display:block;background:#25D366;color:#fff;text-align:center;padding:14px;border-radius:10px;text-decoration:none;font-weight:bold;margin-top:10px}
</style>
</head>
<body>

<header>
<div class="robot">🤖</div>
<h1>Mr Tech Robot</h1>
<p>Your friendly tech advice robot. Advice only.</p>
</header>

<main>
<div class="card">
<h2>👋 Welcome</h2>
<p>Hi, I am Mr Tech Robot. I dey here to give you simple tech advice for phone, internet, apps and online safety. I no dey sell anything, na advice only.</p>
</div>

<div class="card">
<h2>📱 Phone Advice</h2>
<p>Clear your storage, update your apps, and restart your phone once once if e dey slow.</p>
</div>

<div class="card">
<h2>🌐 Internet Advice</h2>
<p>No click any link wey you no trust. If link dey rush you to pay money quick, run.</p>
</div>

<div class="card">
<h2>🔐 Safety Advice</h2>
<p>Never share your password, OTP code, or bank PIN with anybody. Even if dem say na support.</p>
</div>

<div class="card">
<h2>💡 Get Random Tip</h2>
<p>Tap the button, make I give you one tech tip:</p>
<button onclick="showTip()">Give Me Tech Tip</button>
<div id="tip">Your tip go show here...</div>
</div>

<div class="card">
<h2>💬 Talk to Mr Tech</h2>
<p>Want advice on phone or internet wahala?</p>
<a class="btn" href="https://wa.me/2348000000000" target="_blank">Chat on WhatsApp</a>
</div>
</main>

<footer>
<p>© 2026 Mr Tech Robot. Advice only. Test website.</p>
</footer>

<script>
var tips=[
"Turn on Aeroplane Mode if ads dey disturb you for game.",
"Use strong password wey only you know.",
"Update your phone when update come, e dey fix bugs.",
"Backup your photos for Google Drive or memory card.",
"No download APK from random site, use Play Store.",
"If phone dey hot, close apps wey you no dey use."
];
function showTip(){
var t=tips[Math.floor(Math.random()*tips.length)];
document.getElementById("tip").innerText=t;
}
</script>

</body>
</html>
