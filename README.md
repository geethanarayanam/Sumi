<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>పుట్టినరోజు శుభాకాంక్షలు!</title>
    <style>
        /* --- GLOBAL FULL-PAGE STYLES --- */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body, html {
            background-color: #ffe6f2;
            overflow: hidden;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* --- FULL-PAGE VIDEO BACKGROUND --- */
        .video-background {
            position: absolute;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            z-index: 1; /* Sits securely behind the content overlays */
            background-color: #000; /* Fallback color */
        }

        .video-background video {
            width: 100%;
            height: 100%;
            object-fit: cover; /* Forces video to fill screen like a background wallpaper */
        }

        /* --- SLIDE CONTAINERS --- */
        .page {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            z-index: 5; /* Places buttons, text, and popups on top of the video */
            transition: opacity 0.5s ease-in-out;
        }

        .hidden {
            display: none !important;
        }

        /* --- PAGE 1: CURTAINS --- */
        #page1 {
            background-color: transparent;
            perspective: 1000px;
            z-index: 10; /* Keeps curtains above video background initially */
        }

        .curtain-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 12;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: linear-gradient(to right, #990000, #ff3333, #990000);
            transition: transform 1.5s ease-in-out;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
        }

        .curtain.left { transform-origin: left; }
        .curtain.right { transform-origin: right; }

        .open .curtain.left { transform: scaleX(0); }
        .open .curtain.right { transform: scaleX(0); }

        .start-btn {
            position: absolute;
            z-index: 20;
            width: 100px;
            height: 100px;
            border-radius: 50%;
            border: 4px solid #fff;
            background: radial-gradient(circle, #ff66cc, #ff0066);
            color: white;
            font-weight: bold;
            font-size: 16px;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(255,255,255,0.8);
            transition: transform 0.3s, opacity 0.5s;
        }

        .start-btn:hover { transform: scale(1.1); }

        /* --- INTERACTIVE ELEMENT ELEMENTS & BUTTONS --- */
        .action-btn {
            margin-top: 30px;
            padding: 15px 30px;
            font-size: 18px;
            font-weight: bold;
            color: white;
            background: linear-gradient(45deg, #ff0066, #ff66cc);
            border: none;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(255, 0, 102, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .action-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 0, 102, 0.6);
        }

        .wishes-title {
            font-size: 2.8rem;
            color: #ffffff; /* Swapped to white to pop out cleanly over videos */
            margin-bottom: 20px;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.8);
        }

        .wishes-text {
            font-size: 1.6rem;
            color: #ffffff;
            max-width: 600px;
            line-height: 1.6;
            text-shadow: 1px 1px 6px rgba(0, 0, 0, 0.8);
            background: rgba(0, 0, 0, 0.3); /* Adds readability backing panel over video */
            padding: 15px 25px;
            border-radius: 15px;
        }

        /* --- PAGE 3: REVOLVING GIFT BOX --- */
        .gift-container {
            position: relative;
            width: 200px;
            height: 200px;
            cursor: pointer;
            animation: spin 4s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .gift-box {
            width: 150px;
            height: 150px;
            background-color: #ff3366;
            position: absolute;
            bottom: 0;
            left: 25px;
            border-radius: 10px;
        }

        .gift-box::before {
            content: '';
            position: absolute;
            left: 65px;
            width: 20px;
            height: 100%;
            background-color: #ffcc00;
        }

        .gift-lid {
            width: 170px;
            height: 40px;
            background-color: #e6003d;
            position: absolute;
            top: 20px;
            left: 15px;
            z-index: 2;
            border-radius: 5px;
            box-shadow: 0 5px 5px rgba(0,0,0,0.2);
        }

        .gift-lid::before {
            content: '';
            position: absolute;
            left: 75px;
            width: 20px;
            height: 100%;
            background-color: #ffcc00;
        }

        /* --- EMOJI EXPLOSION PARTICLES --- */
        .particle {
            position: absolute;
            font-size: 40px;
            pointer-events: none;
            animation: explode 1s ease-out forwards;
            z-index: 100;
        }

        @keyframes explode {
            0% {
                transform: translate(0, 0) scale(1);
                opacity: 1;
            }
            100% {
                transform: translate(var(--x), var(--y)) scale(1.6);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <!-- FULL-PAGE BACKDROP VIDEO -->
    <div class="video-background">
        <!-- NOTE: Replace the link inside src="..." with your own direct mp4 link if preferred -->
        <video id="bg-video" autoplay loop muted playsinline>
            <source src="https://assets.mixkit.co/videos/preview/mixkit-celebration-with-gold-confetti-34295-large.mp4" type="video/mp4">
        </video>
    </div>

    <!-- AUDIO BACKGROUND MUSIC (Happy Birthday track template link) -->
    <audio id="birthday-audio" loop>
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mp3">
    </audio>

    <!-- PAGE 1: Curtain Slider Slider -->
    <div id="page1" class="page">
        <div class="curtain-container" id="curtain-wrapper">
            <div class="curtain left"></div>
            <div class="curtain right"></div>
        </div>
        <button class="start-btn" id="start-btn">OPEN</button>
    </div>

    <!-- PAGE 2: Initial English Wishes -->
    <div id="page2" class="page hidden">
        <h1 class="wishes-title">Happy Birthday! 🎂</h1>
        <p class="wishes-text">Wishing my wonderful sister-in-law a day filled with love, laughter, and endless happiness!</p>
        <button class="action-btn" id="surprise-btn">Click here for the surprise!</button>
    </div>

    <!-- PAGE 3: Spinning Gift Box and Emoji Explode -->
    <div id="page3" class="page hidden">
        <h2 class="wishes-title" style="margin-bottom: 50px;">Tap the Gift Box! 🎁</h2>
        <div class="gift-container" id="gift-box">
            <div class="gift-lid"></div>
            <div class="gift-box"></div>
        </div>
        <button class="action-btn hidden" id="blessings-btn" style="margin-top: 50px;">For Blessings, Click Here</button>
    </div>

    <!-- PAGE 4: Main Target Birthday Wishes in Native Telugu Script -->
    <div id="page4" class="page hidden">
        <h1 class="wishes-title">పుట్టినరోజు శుభాకాంక్షలు! 🎉</h1>
        <p class="wishes-text" style="font-size: 1.9rem; color: #fff; font-weight: bold;">
            నా ప్రియమైన వదినగారికి హృదయపూర్వక పుట్టినరోజు శుభాకాంక్షలు! 💐
        </p>
        <p class="wishes-text" style="margin-top: 20px; font-size: 1.5rem;">
            మీరు ఎల్లప్పుడూ ఆయురారోగ్యాలతో, సుఖసంతోషాలతో ఉండాలని ఆ దేవుడిని కోరుకుంటున్నాను. ఈ సంవత్సరం మీకు మరిన్ని విజయాలను అందించాలని ఆశిస్తున్నాను! 🌟✨
        </p>
    </div>

    <script>
        const page1 = document.getElementById('page1');
        const page2 = document.getElementById('page2');
        const page3 = document.getElementById('page3');
        const page4 = document.getElementById('page4');
        const audio = document.getElementById('birthday-audio');

        // Step 1: Open Curtains
        document.getElementById('start-btn').addEventListener('click', function() {
            this.style.opacity = '0';
            document.getElementById('curtain-wrapper').classList.add('open');
            
            setTimeout(() => {
                page1.classList.add('hidden');
                page2.classList.remove('hidden');
            }, 1500);
        });

        // Step 2: Transition to Surprise Page
        document.getElementById('surprise-btn').addEventListener('click', function() {
            page2.classList.add('hidden');
            page3.classList.remove('hidden');
        });

        // Step 3: Click Gift Box -> Start Audio, Halt Rotation, Pop Emojis
        const giftBox = document.getElementById('gift-box');
        const blessingsBtn = document.getElementById('blessings-btn');
        
        giftBox.addEventListener('click', function() {
            // Play Birthday Audio (modern browser unlock)
            audio.play().catch(err => console.log("Audio block bypass handler active."));

            // Stop the spinning animation loop
            giftBox.style.animation = 'none';

            // Explode targeted emojis: 🎉, 🎊, 💎
            const emojis = ['🎉', '🎊', '💎'];
            for (let i = 0; i < 35; i++) {
                createParticle(emojis[Math.floor(Math.random() * emojis.length)]);
            }

            // Expose the Blessings Button transition path
            blessingsBtn.classList.remove('hidden');
        });

        function createParticle(emoji) {
            const particle = document.createElement('div');
            particle.classList.add('particle');
            particle.textContent = emoji;

            // Random geometry trajectories for pop distribution 
            const angle = Math.random() * Math.PI * 2;
            const distance = 120 + Math.random() * 160;
            const x = Math.cos(angle) * distance;
            const y = Math.sin(angle) * distance;

            particle.style.setProperty('--x', `${x}px`);
            particle.style.setProperty('--y', `${y}px`);
            particle.style.left = '50%';
            particle.style.top = '45%';

            page3.appendChild(particle);

            setTimeout(() => { particle.remove(); }, 1000);
        }

        // Step 4: Go to final page with Telugu script
        blessingsBtn.addEventListener('click', function() {
            page3.classList.add('hidden');
            page4.classList.remove('hidden');
        });
    </script>
</body>
</html>
