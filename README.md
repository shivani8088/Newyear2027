
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Secret New Year Gift 🎁</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Trebuchet MS', sans-serif;
  color: white;
  text-align: center;
  background: linear-gradient(135deg,#18002e,#78005e,#160044);
  overflow-x: hidden;
}

.page {
  display: none;
  min-height: 100vh;
  padding: 45px 18px 30px;
  animation: fade 0.6s ease;
}

.page.active { display: block; }

@keyframes fade {
  from {opacity:0; transform:translateY(15px);}
  to {opacity:1; transform:translateY(0);}
}

h1 {
  color: #ffe58a;
  font-size: 34px;
  text-shadow: 0 0 15px #ff70d0;
}

h2 { color: #ffd0f0; }

p {
  font-size: 18px;
  line-height: 1.7;
}

.card {
  max-width: 550px;
  margin: 25px auto;
  padding: 25px 18px;
  background: rgba(255,255,255,.12);
  border: 1px solid #ffb4e9;
  border-radius: 25px;
  box-shadow: 0 0 22px #ff50c555;
}

button {
  padding: 14px 26px;
  margin: 12px 5px;
  border: none;
  border-radius: 30px;
  background: linear-gradient(45deg,#ff4eae,#ffb347);
  color: white;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
}

button:active { transform: scale(.96); }

.emoji {
  font-size: 75px;
  margin: 20px;
}

.cat {
  font-size: 85px;
  display: inline-block;
  animation: dance .5s infinite alternate;
}

@keyframes dance {
  from {transform:rotate(-20deg) translateY(0);}
  to {transform:rotate(20deg) translateY(-18px);}
}

.cake {
  font-size: 95px;
  animation: bounce 1s infinite;
}

@keyframes bounce {
  50% {transform:translateY(-12px);}
}

.hidden {display:none;}

.show {display:block;}

.progress {
  color: #ffd3f1;
  font-size: 14px;
  margin-top: 15px;
}

.small {
  font-size: 14px;
  color: #ffdbf4;
}
</style>
</head>

<body>

<!-- PAGE 1 -->
<section class="page active">
  <div class="emoji">🎁</div>
  <h1>HEY YOUUU! 😎</h1>
  <div class="card">
    <h2>Something Special Is Waiting For You!</h2>
    <p>
      Hello Mr. Busy Person 😂<br>
      Your best friend has prepared a little surprise.
    </p>
    <p>Warning: Too much happiness ahead! 🤭</p>
  </div>
  <button onclick="nextPage()">Open My Gift 🎁</button>
  <div class="progress">Page 1 / 8</div>
</section>

<!-- PAGE 2 -->
<section class="page">
  <div class="emoji">🚨😂</div>
  <h1>IMPORTANT WARNING!</h1>
  <div class="card">
    <h2>Listen Carefully! 🤣</h2>
    <p>
      You are officially trapped in my New Year surprise!
    </p>
    <p>
      No skipping, no running away,
      and absolutely no complaining! 😂
    </p>
    <p>
      Your punishment is to smile throughout this gift! 😁
    </p>
  </div>
  <button onclick="nextPage()">Okay Boss! 😂 Next</button>
  <div class="progress">Page 2 / 8</div>
</section>

<!-- PAGE 3 -->
<section class="page">
  <div class="emoji">💌</div>
  <h1>A MESSAGE FOR YOU</h1>
  <div class="card">
    <h2>You Are Special ❤️</h2>
    <p>
      I just want to tell you something.
    </p>
    <p>
      You are a very special person for me.
      I'm really grateful to have you in my life.
    </p>
    <p>
      Even though we live far away,
      our friendship will always be important to me.
    </p>
    <p>
      Distance is just a number,
      but our memories are priceless! 🥹
    </p>
  </div>
  <button onclick="nextPage()">Aww! Next 💗</button>
  <div class="progress">Page 3 / 8</div>
</section>

<!-- PAGE 4 -->
<section class="page">
  <h1>YOUR SPECIAL DANCE! 🐱</h1>
  <div class="card">
    <div class="cat">🐱</div>
    <h2>Breaking News! 😂</h2>
    <p>
      A very talented cat has arrived
      especially for you!
    </p>
    <p>
      Cat: "Meow meow! Happy New Year!" 🐾
    </p>
    <p>
      Cat: "Where is my New Year salary?" 💸
    </p>
    <p>
      Cat: "No salary? Okay, one more dance!" 🤣
    </p>
  </div>
  <button onclick="nextPage()">Clap For The Cat 👏</button>
  <div class="progress">Page 4 / 8</div>
</section>

<!-- PAGE 5 -->
<section class="page">
  <h1>LET'S CELEBRATE! 🎉</h1>
  <div class="card">
    <h2>Time For Cake Cutting! 🎂</h2>
    <div class="cake">🎂</div>
    <p>
      Make a wish before cutting the cake!
    </p>
    <button onclick="cutCake()">Cut The Cake 🔪</button>
    <div id="cakeMessage" class="hidden">
      <h2>YAYYYYY! 🎊</h2>
      <p>
        Cake successfully cut! 🍰
      </p>
      <p>
        One slice for you, one for me...
        and the biggest slice for me! 😂
      </p>
      <h2>Happy New Year! ❤️</h2>
    </div>
  </div>
  <button onclick="nextPage()">Next Surprise ➡️</button>
  <div class="progress">Page 5 / 8</div>
</section>

<!-- PAGE 6 -->
<section class="page">
  <div class="emoji">🤣</div>
  <h1>FRIENDSHIP CONTRACT</h1>
  <div class="card">
    <h2>Rules For 2027 📜</h2>
    <p>1. You must smile every day! 😁</p>
    <p>2. Never forget your best friend! 😤</p>
    <p>3. Don't become too famous to reply! 😂</p>
    <p>4. Keep sharing your silly jokes! 🤡</p>
    <p>5. Friendship subscription: Lifetime FREE! 💗</p>
    <p>6. No refunds and no cancellation! 🤣</p>
  </div>
  <button onclick="nextPage()">Contract Accepted! 😂</button>
  <div class="progress">Page 6 / 8</div>
</section>

<!-- PAGE 7 -->
<section class="page">
  <div class="emoji">🌟</div>
  <h1>MY WISHES FOR YOU</h1>
  <div class="card">
    <h2>May 2027 Be Amazing! ✨</h2>
    <p>🌸 May happiness follow you everywhere.</p>
    <p>💫 May your biggest dreams come true.</p>
    <p>📚 May you succeed in everything you do.</p>
    <p>❤️ May you always stay healthy and peaceful.</p>
    <p>🌈 May you get countless reasons to smile.</p>
    <p>🎯 May this year bring you new opportunities.</p>
    <p>
      And please... don't forget to share
      your success party with me! 😂
    </p>
  </div>
  <button onclick="nextPage()">One Last Surprise ❤️</button>
  <div class="progress">Page 7 / 8</div>
</section>

<!-- PAGE 8 -->
<section class="page">
  <div class="emoji">❤️🥹</div>
  <h1>ONE LAST THING...</h1>
  <div class="card">
    <h2>To My Special Person 💌</h2>
    <p>
      I don't know what this new year has planned
      for us, but I truly hope it brings you
      happiness and success.
    </p>
    <p>
      Always remember:
      I'm always with you, even from miles away.
    </p>
    <p>
      Whenever life gets difficult,
      remember that someone is always wishing
      the best for you.
    </p>
    <h1>You Are Very Special To Me! ❤️</h1>
    <h2>Happy New Year 2027! 🎆</h2>
    <div class="emoji">🫂💗✨</div>
    <p>
      Distance can't stop a beautiful friendship!
    </p>
  </div>

  <button onclick="restart()">Watch Again 🔄</button>
  <div class="progress">Page 8 / 8</div>
</section>

<script>
let currentPage = 0;
const pages = document.querySelectorAll(".page");

function nextPage() {
  pages[currentPage].classList.remove("active");
  currentPage++;

  if(currentPage >= pages.length) {
    currentPage = pages.length - 1;
  }

  pages[currentPage].classList.add("active");
  window.scrollTo(0,0);
}

function restart() {
  pages[currentPage].classList.remove("active");
  currentPage = 0;
  pages[currentPage].classList.add("active");
  window.scrollTo(0,0);
}

function cutCake() {
  document.getElementById("cakeMessage")
  .classList.add("show");
}
</script>

</body>
</html>
