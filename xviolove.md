<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>I LUV U XVIOLENCE</title>  
  
<!-- Красивый курсивный шрифт -->  
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&display=swap" rel="stylesheet">  
  
<style>  
    body {  
        margin: 0;  
        overflow: hidden;  
        background: black;  
        display: flex;  
        justify-content: center;  
        align-items: center;  
        height: 100vh;  
    }  
  
    h1 {  
        color: red;  
        font-size: 80px;  
        font-family: 'Great Vibes', cursive;  
        text-shadow:  
            0 0 10px red,  
            0 0 20px red,  
            0 0 40px darkred;  
        z-index: 10;  
        position: absolute;  
        letter-spacing: 3px;  
    }  
  
    .heart {  
        position: absolute;  
        color: white;  
        font-size: 24px;  
        animation: fall linear infinite;  
        user-select: none;  
    }  
  
    @keyframes fall {  
        0% {  
            transform: translateY(-10vh);  
            opacity: 1;  
        }  
  
        100% {  
            transform: translateY(110vh);  
            opacity: 0;  
        }  
    }  
</style>  
</head>  
  
<body>  
  
<h1>I LUV U XVIOLENCE</h1>  
  
<script>  
function createHeart() {  
    const heart = document.createElement('div');  
    heart.classList.add('heart');  
    heart.innerHTML = '♡';  
  
    heart.style.left = Math.random() * window.innerWidth + 'px';  
    heart.style.animationDuration = (Math.random() * 3 + 2) + 's';  
    heart.style.fontSize = (Math.random() * 20 + 15) + 'px';  
  
    document.body.appendChild(heart);  
  
    setTimeout(() => {  
        heart.remove();  
    }, 5000);  
}  
  
setInterval(createHeart, 120);  
</script>  
  
</body>  
</html>  
