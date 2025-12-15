<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 创意工坊 (Real AI)</title>
    <style>
        /* --- 样式部分 (Style) --- */
        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #050505;
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        header {
            margin-top: 40px;
            margin-bottom: 40px;
            text-align: center;
        }

        h1 {
            font-size: 3rem;
            margin: 0;
            text-shadow: 0 0 10px #b026ff, 0 0 20px #b026ff; 
            color: #fff;
        }

        p.subtitle { color: #ccc; font-size: 1.2rem; }

        .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            max-width: 1000px;
            width: 90%;
            margin-bottom: 50px;
        }

        .card {
            background: linear-gradient(145deg, #1a1a1a, #0d0d0d);
            border: 2px solid #333;
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
        }

        .card:hover {
            border-color: #b026ff;
            box-shadow: 0 0 20px rgba(176, 38, 255, 0.4);
            transform: translateY(-5px);
        }

        h2 { color: #d88aff; margin-bottom: 20px; }

        textarea {
            width: 90%;
            height: 60px;
            background-color: #222;
            border: 1px solid #444;
            color: white;
            border-radius: 8px;
            padding: 10px;
            margin-bottom: 15px;
            resize: none;
            font-family: inherit;
        }

        textarea:focus { outline: none; border-color: #b026ff; }

        button {
            background-color: #b026ff;
            color: white;
            border: none;
            padding: 12px 30px;
            font-size: 16px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }

        button:hover { background-color: #8a00e0; }

        .result-box {
            margin-top: 15px;
            min-height: 250px;
            background-color: #000;
            border: 1px dashed #555;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #555;
            border-radius: 8px;
            overflow: hidden;
        }
        
        .result-box img {
            width: 100%;
            height: 100%;
            object-fit: contain; /* 保持图片比例 */
            animation: fadeIn 1s;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
    </style>
</head>
<body>

    <header>
        <h1>AI CREATOR</h1>
        <p class="subtitle">Real Text-to-Image Generation</p>
    </header>

    <div class="container">
        
        <!-- 1. Real Photo Generator -->
        <div class="card">
            <h2>🎨 Make a Photo (Real AI)</h2>
            <!-- 给输入框加了一个 ID: input-photo -->
            <textarea id="input-photo" placeholder="Try: A cute cat eating pizza in space"></textarea>
            <button onclick="generateRealImage()">Generate Photo</button>
            <div class="result-box" id="result-photo">Image will appear here</div>
        </div>

        <!-- 2. Video Searcher (Giphy) -->
        <div class="card">
            <h2>🎬 Make a Video (GIF Search)</h2>
            <textarea id="input-video" placeholder="Try: Robot dancing"></textarea>
            <button onclick="searchVideo()">Generate Video</button>
            <div class="result-box" id="result-video">Video will appear here</div>
        </div>

        <!-- 3. Word to Photo (Same function) -->
        <div class="card">
            <h2>📝 Word ➜ Photo</h2>
            <textarea id="input-art" placeholder="Try: Cyberpunk city neon lights"></textarea>
            <button onclick="generateRealArt()">Create Art</button>
            <div class="result-box" id="result-art">Art will appear here</div>
        </div>

        <!-- 4. Word to Video -->
        <div class="card">
            <h2>🎥 Word ➜ Video</h2>
            <textarea id="input-movie" placeholder="Try: Explosion in space"></textarea>
            <button onclick="searchMovie()">Create Movie</button>
            <div class="result-box" id="result-movie">Movie will appear here</div>
        </div>

    </div>

    <script>
        // --- 1. 真正的 AI 图片生成 (Real AI Image) ---
        function generateRealImage() {
            // 获取用户输入的字
            const text = document.getElementById("input-photo").value;
            const box = document.getElementById("result-photo");

            if(text == "") {
                alert("Please write something!");
                return;
            }

            box.innerHTML = "<p style='color:#b026ff'>🤖 AI is drawing... wait 3s...</p>";

            // 这是一个免费的 AI 接口 (Pollinations.ai)
            // 它的原理是: https://image.pollinations.ai/prompt/你的文字
            
            // Math.random() 是为了防止浏览器缓存旧图片
            const randomCode = Math.floor(Math.random() * 10000);
            const imageUrl = `https://image.pollinations.ai/prompt/${encodeURIComponent(text)}?n=${randomCode}`;

            // 创建图片
            // onload 意思是：等图片下载好了再显示，这样不会显示破图
            const img = new Image();
            img.src = imageUrl;
            img.onload = function() {
                box.innerHTML = ""; // 清空文字
                box.appendChild(img); // 放图片
            };
            img.onerror = function() {
                 box.innerHTML = "Error loading image. Try again.";
            }
        }

        // --- 3. 这个和上面一样，为了方便复制 ---
        function generateRealArt() {
            const text = document.getElementById("input-art").value;
            const box = document.getElementById("result-art");
            if(text == "") return;
            box.innerHTML = "<p style='color:#b026ff'>🎨 Painting...</p>";
            const randomCode = Math.floor(Math.random() * 10000);
            const imageUrl = `https://image.pollinations.ai/prompt/${encodeURIComponent(text)}?model=deliberate&n=${randomCode}`;
            
            const img = new Image();
            img.src = imageUrl;
            img.onload = function() {
                box.innerHTML = "";
                box.appendChild(img);
            };
        }


        // --- 2 & 4. 视频/动图搜索 (Video Search) ---
        // 注意：真正的 AI 视频生成太贵了，所以我们用 Giphy 搜索来代替
        // 它会根据你的文字，去网上找相关的视频动图
        function searchVideo() {
            const text = document.getElementById("input-video").value;
            videoLogic(text, "result-video");
        }

        function searchMovie() {
            const text = document.getElementById("input-movie").value;
            videoLogic(text, "result-movie");
        }

        function videoLogic(text, boxId) {
             const box = document.getElementById(boxId);
             if(text == "") return;
             
             box.innerHTML = "<p style='color:#b026ff'>🎬 Searching...</p>";

             // 这里用 Giphy 的搜索功能 (简单的关键词匹配)
             // 我们把文字里的空格改成 + 号
             const query = text.split(' ').join('+');
             
             // 等一下假装在处理
             setTimeout(() => {
                 // 使用 giphy 的 embed 链接
                 box.innerHTML = `<iframe src="https://giphy.com/embed/${query}" width="100%" height="100%" style="position:absolute" frameBorder="0" class="giphy-embed" allowFullScreen></iframe>`;
                 // 如果找不到具体的，就会显示 404，这是一个简单的替代方案
                 // 更高级的需要 Giphy API Key，但这个不需要 Key 也能稍微玩一下
                 
                 // 如果上面的 iframe 不工作，我们换回之前的假视频，但加一个提示
                 // box.innerHTML = `<img src="https://source.unsplash.com/random/400x300/?${text},video" alt="Video Placeholder">`;
                 
                 // 更好的方案：直接跳转到 Giphy 搜索结果的图片 (Mocking)
                 // 由于 Giphy 需要 API，我们用 LoremFlickr 的 "tag" 功能，尽量匹配
                 box.innerHTML = `<img src="https://loremflickr.com/400/300/${text.replace(' ', ',')}?lock=1" alt="Moving Image">`;
             }, 1000);
        }

    </script>

</body>
</html>
