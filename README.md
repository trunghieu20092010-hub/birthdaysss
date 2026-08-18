<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Hưngg!</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&display=swap" rel="stylesheet">
  
  <style>
    /* Reset triệt để đè mọi style mặc định của GitHub */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #090314;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      font-family: 'Dancing Script', cursive;
      overflow: hidden;
      position: relative;
    }

    /* Canvas tạo hiệu ứng pháo hoa + sao bay lồng lộn */
    #canvas {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* Thẻ chứa nội dung chính */
    .card {
      text-align: center;
      position: relative;
      z-index: 10;
      background: rgba(255, 255, 255, 0.03);
      padding: 40px 30px;
      border-radius: 20px;
      backdrop-filter: blur(8px);
      box-shadow: 0 0 30px rgba(255, 105, 180, 0.2);
    }

    /* Bánh sinh nhật */
    .cake-container {
      position: relative;
      width: 160px;
      height: 130px;
      margin: 0 auto;
    }

    .plate {
      width: 170px;
      height: 12px;
      background: #e0e0e0;
      border-radius: 10px;
      position: absolute;
      bottom: 0;
      left: -5px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.5);
    }

    .layer {
      position: absolute;
      width: 140px;
      height: 32px;
      background: #4a2c11;
      border-radius: 6px;
      left: 10px;
    }

    .layer-bottom { bottom: 12px; }
    .layer-middle { bottom: 40px; background: #ff9ebb; }
    .layer-top { bottom: 68px; }

    .icing {
      position: absolute;
      top: 30px;
      left: 10px;
      width: 140px;
      height: 18px;
      background: #ffffff;
      border-radius: 10px 10px 0 0;
      box-shadow: 0 2px 5px rgba(0,0,0,0.2);
    }

    .candle {
      position: absolute;
      top: 3px;
      left: 75px;
      width: 10px;
      height: 28px;
      background: linear-gradient(to bottom, #ff758c, #ff7eb3);
      border-radius: 3px;
    }

    .flame {
      position: absolute;
      top: -14px;
      left: 1px;
      width: 8px;
      height: 14px;
      background: #ffb703;
      border-radius: 50% 50% 20% 20%;
      box-shadow: 0 0 12px #ffb703, 0 0 25px #ffb703;
      animation: burn 0.4s infinite alternate ease-in-out;
    }

    /* Chữ Happy Birthday Hưngg neon phát sáng */
    .Para_Ti {
      font-size: 3rem;
      color: #ffffff;
      text-shadow: 0 0 10px #ff69b4, 0 0 20px #ff69b4, 0 0 40px #ff1493, 0 0 80px #ff1493;
      margin-top: 25px;
      animation: pulse 1.5s infinite alternate ease-in-out;
      white-space: nowrap;
    }

    @keyframes burn {
      from { transform: scale(1) rotate(-2deg); }
      to { transform: scale(1.2) rotate(2deg); }
    }

    @keyframes pulse {
      from { transform: scale(0.98); opacity: 0.9; }
      to { transform: scale(1.03); opacity: 1; }
    }
  </style>
</head>
<body>

  <!-- Canvas hiệu ứng pháo hoa bùng nổ -->
  <canvas id="canvas"></canvas>

  <div class="card">
    <div class="cake-container">
      <div class="plate"></div>
      <div class="layer layer-bottom"></div>
      <div class="layer layer-middle"></div>
      <div class="layer layer-top"></div>
      <div class="icing"></div>
      <div class="candle">
        <div class="flame"></div>
      </div>
    </div>

    <h1 class="Para_Ti">Happy Birthday Hưngg!</h1>
  </div>

  <script>
    // JS tạo hiệu ứng pháo hoa & hạt sáng kim tuyến
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');

    let width = canvas.width = window.innerWidth;
    let height = canvas.height = window.innerHeight;

    window.addEventListener('resize', () => {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    });

    class Particle {
      constructor(x, y, color) {
        this.x = x;
        this.y = y;
        this.color = color;
        this.radius = Math.random() * 2 + 1;
        this.vx = (Math.random() - 0.5) * 6;
        this.vy = (Math.random() - 0.5) * 6;
        this.alpha = 1;
        this.decay = Math.random() * 0.015 + 0.005;
      }

      draw() {
        ctx.save();
        ctx.globalAlpha = this.alpha;
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
        ctx.fillStyle = this.color;
        ctx.shadowBlur = 10;
        ctx.shadowColor = this.color;
        ctx.fill();
        ctx.restore();
      }

      update() {
        this.x += this.vx;
        this.y += this.vy;
        this.alpha -= this.decay;
      }
    }

    let particles = [];
    const colors = ['#ff69b4', '#ff1493', '#ffd700', '#00ffff', '#ff8c00', '#ffffff'];

    function createExplosion() {
      const x = Math.random() * width;
      const y = Math.random() * (height * 0.7);
      const color = colors[Math.floor(Math.random() * colors.length)];
      for (let i = 0; i < 40; i++) {
        particles.push(new Particle(x, y, color));
      }
    }

    setInterval(createExplosion, 400);

    function animate() {
      ctx.fillStyle = 'rgba(9, 3, 20, 0.2)';
      ctx.fillRect(0, 0, width, height);

      particles.forEach((p, index) => {
        if (p.alpha <= 0) {
          particles.splice(index, 1);
        } else {
          p.update();
          p.draw();
        }
      });

      requestAnimationFrame(animate);
    }

    animate();
  </script>
</body>
</html>
