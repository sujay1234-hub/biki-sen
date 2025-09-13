<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Meet the Waterfall Guardian!</title>
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      background: repeating-linear-gradient(135deg, #fffa7a, #7afcff 60px, #ff61f6 120px);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      font-family: 'Comic Sans MS', cursive, sans-serif;
    }
    .container {
      position: relative;
      margin-top: 40px;
      display: inline-block;
      box-shadow: 0 0 60px 20px #fff7, 0 0 30px 10px #fffa;
      border-radius: 30px;
      overflow: hidden;
      background: #fff7;
    }
    .main-img {
      width: 320px;
      max-width: 80vw;
      border-radius: 16px;
      display: block;
    }
    .sunglasses {
      position: absolute;
      left: 50%;
      top: 0;
      width: 125px;
      transform: translate(-50%, -220px) rotate(12deg);
      transition: transform 0.6s cubic-bezier(.47,2,0,.97);
      z-index: 5;
      pointer-events: none;
      filter: drop-shadow(0 4px 18px #000b);
      opacity: 0.95;
    }
    .show-sunglasses {
      transform: translate(-50%, 70px) rotate(3deg);
    }
    h1 {
      font-size: 2.6rem;
      letter-spacing: 3px;
      color: #ff4f6d;
      text-shadow: 2px 2px 16px #fff, 0 0 8px #000;
      margin: 36px 0 14px 0;
      user-select: none;
      animation: rainbow 1.5s linear infinite alternate;
    }
    @keyframes rainbow {
      0% { color: #ff4f6d;}
      25% { color: #7afcff;}
      50% { color: #fffa7a;}
      75% { color: #39ff14;}
      100% { color: #ff61f6;}
    }
    .btn-joke {
      margin: 30px;
      font-size: 2rem;
      padding: 16px 40px;
      border-radius: 50px;
      border: none;
      background: linear-gradient(90deg, #ff4f6d, #7afcff, #fffa7a, #39ff14, #ff61f6);
      color: #222;
      font-weight: bold;
      box-shadow: 0 0 20px #fff3, 0 0 8px #ff4f6d;
      cursor: pointer;
      outline: none;
      transition: background 0.2s, transform 0.15s;
      animation: wiggle 1.2s infinite alternate;
    }
    .btn-joke:active {
      transform: scale(1.1) rotate(-6deg);
      background: linear-gradient(90deg, #ff61f6, #39ff14, #ff4f6d, #7afcff, #fffa7a);
    }
    @keyframes wiggle {
      0% { transform: rotate(-3deg);}
      100% { transform: rotate(5deg);}
    }
    .crazy-text {
      position: absolute;
      left: 50%;
      top: 15%;
      font-size: 2.5rem;
      font-weight: bold;
      color: #fff;
      text-shadow: 2px 2px 16px #000, 0 0 20px #ff4f6d;
      transform: translate(-50%, 20px) scale(1);
      opacity: 0;
      pointer-events: none;
      z-index: 9;
      animation: bounce-crazy 1.1s forwards;
      user-select: none;
    }
    @keyframes bounce-crazy {
      0% { opacity: 0; transform: translate(-50%, 80px) scale(0.8);}
      40% { opacity: 1; transform: translate(-50%, -10px) scale(1.15) rotate(-8deg);}
      80% { opacity: 1; transform: translate(-50%, 0) scale(1);}
      100% { opacity: 0; transform: translate(-50%, 40px) scale(0.7);}
    }
    /* Confetti */
    .confetti {
      position: fixed;
      width: 16px;
      height: 28px;
      opacity: 0.85;
      pointer-events: none;
      z-index: 20;
      border-radius: 4px;
      animation: confetti-fall 1.2s linear forwards;
    }
    @keyframes confetti-fall {
      0% { opacity: 0.98;}
      90% { opacity: 1;}
      100% {
        transform: translateY(600px) rotateZ(500deg) scale(0.8);
        opacity: 0;
      }
    }
    footer {
      margin-top: 50px;
      color: #333;
      font-size: 1.1rem;
      text-shadow: 1px 1px 8px #fff9;
    }
  </style>
</head>
<body>
  <h1>Meet the Waterfall Guardian!</h1>
  <div class="container">
    <img class="main-img" src="biki copy.jpg" alt="Waterfall Guardian">
    <img class="sunglasses" src="https://pngimg.com/uploads/sunglasses/sunglasses_PNG35376.png" alt="">
    <!-- Funny text will appear here -->
  </div>
  <button class="btn-joke" onclick="goCrazy()">MAKE IT FUNNY!</button>
  <audio id="memeSound" preload="auto">
    <source src="https://www.myinstants.com/media/sounds/mlg-airhorn.mp3" type="audio/mpeg">
  </audio>
  <footer>
    © 2025 The Waterfall Guardian - All Splash, No Worries!
  </footer>
  <script>
    // Drop sunglasses
    setTimeout(()=>{
      document.querySelector('.sunglasses').classList.add('show-sunglasses');
    }, 1100);

    const jokes = [
      "Warning: Guardian can cause SPLASH damage!",
      "Likes: Long walks by the waterfall 🌊",
      "Secret Power: Summoning rain on sunny days ☔",
      "Favorite drink: Water. Lots of it.",
      "Can you handle the drip?",
      "Water you doing here?",
      "100% certified cool.",
      "Catch him if you can, he’s slippery!",
      "The legend of the splash continues!"
    ];
    function randomColor() {
      return `hsl(${Math.floor(Math.random()*360)},98%,62%)`;
    }
    function createConfetti() {
      for(let i=0; i<26; i++) {
        let confetti = document.createElement('div');
        confetti.className = 'confetti';
        confetti.style.background = randomColor();
        confetti.style.left = `${Math.random()*100}vw`;
        confetti.style.top = `${10+Math.random()*10}vh`;
        confetti.style.transform = `rotate(${Math.random()*360}deg)`;
        confetti.style.width = `${Math.random()*12+8}px`;
        confetti.style.height = `${Math.random()*18+10}px`;
        confetti.style.boxShadow = `0 0 16px ${randomColor()}`;
        document.body.appendChild(confetti);
        setTimeout(() => confetti.remove(), 1300);
      }
    }
    function showCrazyText(txt) {
      let text = document.createElement('div');
      text.className = 'crazy-text';
      text.textContent = txt;
      document.querySelector('.container').appendChild(text);
      setTimeout(() => text.remove(), 1200);
    }
    function playSound() {
      const audio = document.getElementById('memeSound');
      audio.currentTime = 0;
      audio.play();
    }
    function goCrazy() {
      createConfetti();
      showCrazyText(jokes[Math.floor(Math.random()*jokes.length)]);
      playSound();
      // Spin sunglasses for extra effect!
      let glasses = document.querySelector('.sunglasses');
      glasses.style.transition = 'transform 0.35s cubic-bezier(.5,2,0,1)';
      glasses.style.transform += ' rotate(50deg) scale(1.15)';
      setTimeout(() => {
        glasses.style.transform = glasses.classList.contains('show-sunglasses')
          ? 'translate(-50%, 70px) rotate(3deg)' 
          : 'translate(-50%, -220px) rotate(12deg)';
      }, 400);
    }
  </script>
</body>
</html>
