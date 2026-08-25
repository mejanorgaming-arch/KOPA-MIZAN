# KOPA-MIZAN
Mejanor:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Kopa Mijan</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial,Helvetica,sans-serif;
}

body{
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  overflow-x:hidden;
  background:#000;
  color:white;
  position:relative;
}

/* Rainbow animated background */
body::before{
  content:"";
  position:fixed;
  width:700px;
  height:700px;
  border-radius:50%;
  background:conic-gradient(
    #ff0000,
    #ff7a00,
    #ffff00,
    #00ff66,
    #00c8ff,
    #4d00ff,
    #ff00cc,
    #ff0000
  );
  filter:blur(100px);
  opacity:.35;
  animation:spin 12s linear infinite;
}

@keyframes spin{
  from{transform:rotate(0deg) scale(1);}
  to{transform:rotate(360deg) scale(1.15);}
}

/* Floating lights */
.light{
  position:fixed;
  width:12px;
  height:12px;
  border-radius:50%;
  background:white;
  box-shadow:0 0 20px white;
  opacity:.7;
  animation:float 7s infinite ease-in-out;
}

.light:nth-child(1){left:10%;top:20%;animation-delay:0s;}
.light:nth-child(2){left:80%;top:30%;animation-delay:2s;}
.light:nth-child(3){left:25%;top:80%;animation-delay:4s;}
.light:nth-child(4){left:70%;top:75%;animation-delay:1s;}

@keyframes float{
  0%,100%{transform:translateY(0) scale(1);}
  50%{transform:translateY(-40px) scale(1.5);}
}

/* Main card */
.container{
  width:min(92%,430px);
  padding:35px 25px;
  text-align:center;
  position:relative;
  z-index:5;

  background:rgba(255,255,255,.09);
  border:1px solid rgba(255,255,255,.2);
  backdrop-filter:blur(20px);
  -webkit-backdrop-filter:blur(20px);

  border-radius:30px;
  box-shadow:
    0 25px 80px rgba(0,0,0,.55),
    inset 0 0 30px rgba(255,255,255,.04);

  animation:appear 1s ease;
}

@keyframes appear{
  from{
    opacity:0;
    transform:translateY(40px) scale(.95);
  }
  to{
    opacity:1;
    transform:translateY(0) scale(1);
  }
}

/* Logo */
.logo{
  width:110px;
  height:110px;
  margin:0 auto 18px;
  border-radius:50%;
  display:flex;
  justify-content:center;
  align-items:center;

  background:linear-gradient(
    135deg,
    #ff004c,
    #ff7a00,
    #ffe600,
    #00ff88,
    #00c8ff,
    #7b00ff,
    #ff00d4
  );

  padding:4px;
  animation:logoGlow 4s linear infinite;
}

.logo-inner{
  width:100%;
  height:100%;
  border-radius:50%;
  background:#111;
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:35px;
  font-weight:bold;
  color:white;
}

@keyframes logoGlow{
  0%{filter:hue-rotate(0deg);}
  100%{filter:hue-rotate(360deg);}
}

h1{
  font-size:34px;
  margin-bottom:8px;
  letter-spacing:1px;
}

.subtitle{
  color:#d5d5d5;
  font-size:15px;
  margin-bottom:25px;
}

/* Buttons */
.buttons{
  display:flex;
  flex-direction:column;
  gap:14px;
}

.btn{
  display:block;
  text-decoration:none;
  color:white;
  padding:16px 20px;
  border-radius:16px;

  background:rgba(255,255,255,.11);
  border:1px solid rgba(255,255,255,.2);

  font-size:16px;
  font-weight:bold;

  transition:.3s ease;
  position:relative;
  overflow:hidden;
}

.btn::before{
  content:"";
  position:absolute;
  top:0;
  left:-100%;
  width:100%;
  height:100%;
  background:linear-gradient(
    90deg,
    transparent,
    rgba(255,255,255,.35),
    transparent
  );
  transition:.5s;
}

.btn:hover::before{
  left:100%;
}

.btn:hover{
  transform:translateY(-4px) scale(1.02);
  background:linear-gradient(
    90deg,
    #ff0066,
    #7b00ff,
    #00c8ff
  );
  box-shadow:0 10px 30px rgba(120,0,255,.35);
}

/* Special Telegram button */
.telegram{
  background:linear-gradient(135deg,#008cff,#00c6ff);
  box-shadow:0 8px 25px rgba(0,160,255,.3);
}

.telegram:hover{
  background:linear-gradient(135deg,#00c6ff,#008cff);
}

/* Footer */
.footer{
  margin-top:25px;
  font-size:12px;
  color:#aaa;
}

.footer span{
  color:white;
}

/* Mobile */
@media(max-width:500px){
  .container{
    padding:30px 18px;
  }

  h1{
    font-size:29px;
  }

.logo{
    width:95px;
    height:95px;
  }
}
</style>
</head>

<body>

<div class="light"></div>
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>

<div class="container">

  <div class="logo">
    <div class="logo-inner">
      KM
    </div>
  </div>

  <h1>Kopa Mijan</h1>

  <p class="subtitle">
    Welcome to my official page ✨
  </p>

  <div class="buttons">

    <a
      class="btn telegram"
      href="https://t.me/kopamijan6M"
      target="_blank"
    >
      🚀 Join Telegram
    </a>

    <a
      class="btn"
      href="https://t.me/kopamijan6M"
      target="_blank"
    >
      📢 Latest Updates
    </a>

    <a
      class="btn"
      href="https://t.me/kopamijan6M"
      target="_blank"
    >
      ⭐ Official Channel
    </a>

    <a
      class="btn"
      href="https://t.me/kopamijan6M"
      target="_blank"
    >
      💬 Contact
    </a>

    <a
      class="btn"
      href="https://t.me/kopamijan6M"
      target="_blank"
    >
      ℹ️ About Kopa Mijan
    </a>

  </div>

  <div class="footer">
    © 2026 <span>Kopa Mijan</span> • All Rights Reserved
  </div>

</div>

</body>
</html>
