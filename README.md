<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 스마트 물품 관리기</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        body { background-color: #f1f5f9; color: #334155; font-family: 'Pretendard', sans-serif; }
        .glass { background: rgba(255, 255, 255, 0.95); backdrop-filter: blur(10px); }
        .loader { border-top-color: #2563eb; animation: spinner 1s linear infinite; }
        @keyframes spinner { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body class="min-h-screen p-4 md:p-8 flex flex-col items-center">

    <div class="max-w-2xl w-full space-y-6">
        <!-- Header -->
        <div class="text-center space-y-2">
            <h1 class="text-3xl font-black text-blue-600 tracking-tight flex items-center justify-center gap-3">
                <i class="fas fa-boxes-stacked"></i> AI 물품 대장 관리기
            </h1>
            <p class="text-gray-500">사진을 찍으면 자동으로 물품 목록을 작성하고 시트에 기록합니다.</p>
        </div>

        <!-- Settings (Sheet URL) -->
        <div class="glass p-4 rounded-2xl shadow-sm border border-gray-200">
            <label class="block text-xs font-bold text-gray-400 uppercase tracking-wider mb-2">구글 앱스 스크립트 URL</label>
            <input type="text" id="script-url" 
                   value="https://script.google.com/macros/s/AKfycbxeT8oW6f6RyZRTHnI4Iq45X1FD09P6HvTJdBJj7s6F9JirSWgwgoY9AgxeWXRCLXN7/exec"
                   placeholder="https://script.google.com/macros/s/.../exec" 
                   class="w-full bg-gray-50 border border-gray-200 rounded-lg px-4 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none transition-all">
            <p class="text-[10px] text-gray-400 mt-1">* 설정하신 앱스 스크립트 URL이 기본으로 입력되어 있습니다.</p>
        </div>

        <!-- Main Card -->
        <div class="glass rounded-3xl shadow-xl overflow-hidden border border-white">
            <div class="p-6 space-y-6">
                <!-- Upload/Preview Section -->
                <div id="drop-zone" class="relative group cursor-pointer">
                    <div id="placeholder" class="w-full h-72 border-2 border-dashed border-blue-200 rounded-2xl flex flex-col items-center justify-center bg-blue-50/50 group-hover:bg-blue-50 transition-all">
                        <div class="bg-white p-4 rounded-full shadow-md mb-4 group-hover:scale-110 transition-transform">
                            <i class="fas fa-camera text-3xl text-blue-500"></i>
                        </div>
                        <p class="font-bold text-blue-600">물품 사진 촬영 또는 업로드</p>
                        <p class="text-sm text-blue-400 mt-1">클릭하여 파일을 선택하세요</p>
                    </div>
                    <img id="preview-img" class="hidden w-full h-72 object-contain rounded-2xl bg-black/5">
                    <button id="reset-btn" class="hidden absolute top-4 right-4 bg-white/90 text-red-500 w-10 h-10 rounded-full shadow-lg hover:bg-red-50 transition-colors">
                        <i class="fas fa-trash"></i>
                    </button>
                </div>

                <input type="file" id="file-input" accept="image/*" class="hidden">

                <!-- Action Button -->
                <button id="analyze-btn" disabled class="w-full bg-blue-600 text-white font-bold py-4 rounded-2xl shadow-lg shadow-blue-200 hover:bg-blue-700 disabled:bg-gray-200 disabled:shadow-none transition-all flex items-center justify-center gap-3 text-lg">
                    <i class="fas fa-microchip"></i> AI 물품 분석 및 기록
                </button>

                <!-- Status & Results -->
                <div id="status-area" class="hidden space-y-4">
                    <div id="loading" class="flex flex-col items-center py-6">
                        <div class="loader rounded-full border-4 border-gray-100 h-10 w-10 mb-3"></div>
                        <p class="text-sm font-medium text-blue-600 animate-pulse">사물을 식별하고 대장을 작성 중입니다...</p>
                    </div>

                    <div id="result-box" class="hidden animate-in fade-in slide-in-from-bottom-4 duration-500">
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="font-bold text-gray-800 flex items-center gap-2">
                                <i class="fas fa-list-check text-green-500"></i> 발견된 물품 목록
                            </h3>
                            <span id="sync-badge" class="hidden px-2 py-1 bg-green-100 text-green-600 text-[10px] font-bold rounded-full">
                                <i class="fas fa-check-double mr-1"></i> 시트 기록됨
                            </span>
                        </div>
                        <div id="items-list" class="space-y-2">
                            <!-- Items will be injected here -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Info Footer -->
        <div class="text-center text-xs text-gray-400 px-4">
            <p>분석 데이터는 Google Gemini 2.5 Flash를 통해 실시간으로 처리됩니다.</p>
        </div>
    </div>

    <script>
        const apiKey = "AIzaSyC61yO3g7qVSjpaEL_vrVVdziks_kANDRc";
        const model = "gemini-2.5-flash-preview-09-2025";

        const fileInput = document.getElementById('file-input');
        const dropZone = document.getElementById('drop-zone');
        const analyzeBtn = document.getElementById('analyze-btn');
        const previewImg = document.getElementById('preview-img');
        const placeholder = document.getElementById('placeholder');
        const resetBtn = document.getElementById('reset-btn');
        const statusArea = document.getElementById('status-area');
        const loading = document.getElementById('loading');
        const resultBox = document.getElementById('result-box');
        const itemsList = document.getElementById('items-list');
        const syncBadge = document.getElementById('sync-badge');
        const scriptUrlInput = document.getElementById('script-url');

        let base64Image = null;
        let mimeType = null;

        // 파일 핸들링
        dropZone.onclick = () => fileInput.click();
        fileInput.onchange = (e) => handleFile(e.target.files[0]);

        function handleFile(file) {
            if (!file) return;
            const reader = new FileReader();
            mimeType = file.type;
            reader.onload = (e) => {
                base64Image = e.target.result.split(',')[1];
                previewImg.src = e.target.result;
                previewImg.classList.remove('hidden');
                placeholder.classList.add('hidden');
                resetBtn.classList.remove('hidden');
                analyzeBtn.disabled = false;
                resetResults();
            };
            reader.readAsDataURL(file);
        }

        resetBtn.onclick = (e) => {
            e.stopPropagation();
            base64Image = null;
            fileInput.value = '';
            previewImg.classList.add('hidden');
            placeholder.classList.remove('hidden');
            resetBtn.classList.add('hidden');
            analyzeBtn.disabled = true;
            resetResults();
        };

        function resetResults() {
            statusArea.classList.add('hidden');
            resultBox.classList.add('hidden');
            itemsList.innerHTML = '';
            syncBadge.classList.add('hidden');
        }

        // 분석 및 전송 로직
        analyzeBtn.onclick = async () => {
            if (!base64Image) return;

            statusArea.classList.remove('hidden');
            loading.classList.remove('hidden');
            resultBox.classList.add('hidden');
            analyzeBtn.disabled = true;

            const prompt = `이 사진에서 보이는 모든 개별 물건들을 분석해서 다음 JSON 형식으로 응답해줘. 다른 말은 하지 말고 오직 JSON만 응답해.
            {
                "items": [
                    {"name": "물건이름", "usage": "간략한 용도 설명"}
                ]
            }`;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{
                            parts: [
                                { text: prompt },
                                { inlineData: { mimeType, data: base64Image } }
                            ]
                        }]
                    })
                });

                const data = await response.json();
                let content = data.candidates[0].content.parts[0].text;
                
                content = content.replace(/```json|```/g, '').trim();
                const parsedData = JSON.parse(content);

                displayResults(parsedData.items);
                
                if (scriptUrlInput.value.trim() !== "") {
                    await sendToSpreadsheet(parsedData.items);
                }

            } catch (err) {
                console.error(err);
                alert("분석 중 오류가 발생했습니다. 이미지 용량이 너무 크거나 API 설정에 문제가 있을 수 있습니다.");
            } finally {
                loading.classList.add('hidden');
                analyzeBtn.disabled = false;
            }
        };

        function displayResults(items) {
            itemsList.innerHTML = '';
            items.forEach(item => {
                const div = document.createElement('div');
                div.className = "p-3 bg-white border border-gray-100 rounded-xl shadow-sm flex items-start gap-3 transition-all hover:border-blue-200";
                div.innerHTML = `
                    <div class="mt-1 w-2 h-2 rounded-full bg-blue-500 shrink-0"></div>
                    <div>
                        <h4 class="font-bold text-gray-800 text-sm">${item.name}</h4>
                        <p class="text-xs text-gray-500">${item.usage}</p>
                    </div>
                `;
                itemsList.appendChild(div);
            });
            resultBox.classList.remove('hidden');
        }

        async function sendToSpreadsheet(items) {
            const url = scriptUrlInput.value.trim();
            try {
                const response = await fetch(url, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ items: items })
                });
                syncBadge.classList.remove('hidden');
            } catch (err) {
                console.warn("시트 전송 실패:", err);
            }
        }
    </script>
</body>
</html>
