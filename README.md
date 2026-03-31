  <!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 图像描述生成系统</title>
    <!-- 引入 Tailwind CSS 快速美化界面 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 HuggingFace 轻量多模态模型（无需后端，浏览器直接运行） -->
    <script src="https://cdn.jsdelivr.net/npm/@xenova/transformers@2.17.2"></script>
</head>
<body class="bg-gray-100 min-h-screen">
    <!-- 顶部栏：显示 姓名 + 学号（核心要求） -->
    <div class="bg-blue-600 text-white p-4 text-center text-lg font-bold shadow-md">
        AI 图像描述生成系统 | 姓名：邱填 | 学号：423240648
    </div>
    
    <div class="max-w-4xl mx-auto p-5 mt-6 bg-white rounded-xl shadow">
        <h1 class="text-2xl font-bold text-center mb-6 text-gray-800">📷 AI 智能看图说话</h1>
        
        <!-- 参数调整区（可优化、可调参） -->  
        <div class="mb-5 p-4 border rounded-lg bg-gray-50">
            <h3 class="font-semibold mb-2">⚙️ 模型参数调整</h3>
            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label>温度值 (创意度)</label>
                    <input type="range" id="temperature" min="0.1" max="1.0" step="0.1" value="0.7" class="w-full">
                    <span id="temp-value">0.7</span>
                </div>
                <div>
                    <label>最大生成长度</label>
                    <input type="number" id="maxLen" value="30" min="10" max="100" class="w-full p-2 border rounded">
                </div>
            </div>
        </div>

        <!-- 图片上传 -->
        <div class="text-center mb-6">
            <input type="file" id="imageUpload" accept="image/*" class="mb-3">
            <button onclick="generateCaption()" class="bg-green-600 text-white px-5 py-2 rounded hover:bg-green-700">
                🔍 开始 AI 描述
            </button>
        </div>

        <!-- 预览 + 结果 -->
        <div class="grid md:grid-cols-2 gap-6">
            <div>
                <h3 class="font-semibold mb-2">图片预览</h3>
                <img id="preview" class="w-full rounded border shadow-sm hidden">
            </div>
            <div>
                <h3 class="font-semibold mb-2">AI 描述结果</h3>
                <div id="result" class="p-4 border rounded min-h-[150px] bg-gray-50">等待上传图片...</div>
            </div>
        </div>
    </div>

    <script>
        let model = null;
        // 加载轻量多模态模型（浏览器本地运行）
        async function loadModel() {
            model = await Xenova.Transformers pipeline('image-to-text', 'Xenova/vit-gpt2-image-captioning');
        }
        loadModel();

        // 温度值同步显示
        const tempSlider = document.getElementById('temperature');
        const tempValue = document.getElementById('temp-value');
        tempSlider.oninput = () => tempValue.innerText = tempSlider.value;

        // 图片预览
        document.getElementById('imageUpload').onchange = function(e) {
            const img = document.getElementById('preview');
            img.src = URL.createObjectURL(e.target.files[0]);
            img.classList.remove('hidden');
        }

        // 核心：AI 生成描述
        async function generateCaption() {
            const img = document.getElementById('preview');
            const temp = parseFloat(tempSlider.value);
            const maxLen = parseInt(document.getElementById('maxLen').value);
            const result = document.getElementById('result');
            
            if(!img.src) { alert("请先上传图片"); return; }
            result.innerText = "AI 思考中...";

            // 调用模型生成（可优化参数）
            const output = await model(img.src, {
                max_new_tokens: maxLen,
                temperature: temp,
                do_sample: true
            });

            result.innerText = output[0].generated_text;
        }
    </script>
</body>
</html>
