# -Louis-Pen-.github.io
A birthday wish for my friend
[index.html.html](https://github.com/user-attachments/files/22113215/index.html.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>生日快乐祝福生成器</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial Rounded MT Bold', 'Helvetica Rounded', Arial, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            overflow-x: hidden;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
            padding: 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        h1 {
            color: #ff6b6b;
            margin-bottom: 20px;
            font-size: 2.5rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        .input-section {
            margin: 25px 0;
        }
        
        input {
            padding: 12px 20px;
            margin: 10px;
            border: 2px solid #ffccd5;
            border-radius: 50px;
            font-size: 16px;
            width: 250px;
            outline: none;
            transition: all 0.3s;
        }
        
        input:focus {
            border-color: #ff6b6b;
            box-shadow: 0 0 10px rgba(255, 107, 107, 0.5);
        }
        
        button {
            background: linear-gradient(to right, #ff6b6b, #ff9a9e);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 50px;
            font-size: 18px;
            cursor: pointer;
            margin: 20px 0;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
        }
        
        button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 107, 107, 0.6);
        }
        
        button:active {
            transform: translateY(1px);
        }
        
        .cake {
            margin: 30px auto;
            font-family: monospace;
            font-size: 16px;
            line-height: 1.4;
            color: #6c5ce7;
            display: none;
        }
        
        .wish {
            background: #fff;
            border-radius: 15px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            display: none;
            animation: fadeIn 1s;
        }
        
        .wish p {
            font-size: 18px;
            line-height: 1.6;
            color: #333;
            margin: 10px 0;
        }
        
        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: #f00;
            opacity: 0.7;
            animation: fall linear forwards;
        }
        
        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .balloon {
            position: absolute;
            width: 30px;
            height: 40px;
            background: #ff6b6b;
            border-radius: 50%;
            animation: float 15s infinite;
            opacity: 0.7;
            z-index: -1;
        }
        
        .balloon:before {
            content: "";
            position: absolute;
            width: 10px;
            height: 15px;
            background: #ff6b6b;
            bottom: -8px;
            left: 10px;
            clip-path: polygon(0 0, 100% 0, 50% 100%);
        }
        
        @keyframes float {
            0% {
                transform: translateY(100vh) translateX(0);
            }
            100% {
                transform: translateY(-100px) translateX(calc(100vw * var(--dx)));
            }
        }
        
        footer {
            margin-top: 30px;
            color: #666;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎂 生日快乐祝福生成器 🎉</h1>
        
        <div class="input-section">
            <input type="text" id="friendName" placeholder="输入朋友的姓名">
            <input type="number" id="friendAge" placeholder="输入朋友的年龄">
        </div>
        
        <button onclick="generateWish()">生成生日祝福</button>
        
        <div id="cake" class="cake">
            <pre>
       iiiiiiiiii
      |:H:a:p:p:y:|
    __|___________|__
   |^^^^^^^^^^^^^^^^^|
   |:B:i:r:t:h:d:a:y:|
   |                 |
   ~~~~~~~~~~~~~~~~~~~
            </pre>
        </div>
        
        <div id="wish" class="wish"></div>
    </div>
    
    <footer>为你的朋友送上最特别的祝福 ❤️</footer>

    <script>
        // 创建气球背景
        function createBalloons() {
            for (let i = 0; i < 15; i++) {
                const balloon = document.createElement('div');
                balloon.classList.add('balloon');
                balloon.style.left = `${Math.random() * 100}%`;
                balloon.style.backgroundColor = `hsl(${Math.random() * 360}, 100%, 65%)`;
                balloon.style.setProperty('--dx', Math.random() * 2 - 1);
                balloon.style.animationDuration = `${15 + Math.random() * 10}s`;
                balloon.style.animationDelay = `${Math.random() * 5}s`;
                document.body.appendChild(balloon);
            }
        }
        
        // 创建彩色纸屑效果
        function createConfetti() {
            const colors = ['#ff6b6b', '#6c5ce7', '#fdcb6e', '#00b894', '#fd79a8', '#0984e3'];
            
            for (let i = 0; i < 100; i++) {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.left = `${Math.random() * 100}%`;
                confetti.style.width = `${5 + Math.random() * 8}px`;
                confetti.style.height = `${5 + Math.random() * 8}px`;
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.animationDuration = `${2 + Math.random() * 3}s`;
                confetti.style.animationDelay = `${Math.random() * 2}s`;
                document.body.appendChild(confetti);
                
                // 动画结束后移除元素
                setTimeout(() => {
                    confetti.remove();
                }, 5000);
            }
        }
        
        // 生成祝福语
        function generateWish() {
            const name = document.getElementById('friendName').value || '亲爱的朋友';
            const age = document.getElementById('friendAge').value || '';
            
            const wishes = [
                `祝${name}${age ? age + '岁' : ''}生日快乐！愿你新的一岁充满欢笑和幸福！`,
                `愿你的生日充满无限的快乐，愿你的梦想都能成真！${name}，生日快乐！`,
                `祝福${name}${age ? age + '岁' : ''}生日快乐！愿你天天开心，万事如意！`,
                `在这特殊的日子里，愿所有的幸福都围绕着你！生日快乐，${name}！`,
                `祝${name}生日快乐！愿你的未来比过去更加光明！`,
                `愿你的生日充满温馨和喜悦，${name}！祝你心想事成，万事胜意！`,
                `生日快乐，${name}！愿你的生活像蛋糕一样甜蜜，像礼物一样充满惊喜！`
            ];
            
            const randomWish = wishes[Math.floor(Math.random() * wishes.length)];
            
            document.getElementById('cake').style.display = 'block';
            document.getElementById('wish').style.display = 'block';
            document.getElementById('wish').innerHTML = `<p>${randomWish}</p>`;
            
            createConfetti();
        }
        
        // 初始化气球
        createBalloons();
    </script>
</body>
</html>
