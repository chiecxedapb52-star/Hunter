<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Công cụ Trắc nghiệm 2 Chế độ</title>
    <style>
        :root {
            --primary-color: #4a90e2;
            --success-color: #2ecc71;
            --error-color: #e74c3c;
        }
        body { font-family: 'Segoe UI', sans-serif; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; background-color: #f4f7f6; }
        .container { background: white; padding: 2rem; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 400px; text-align: center; }
        .hidden { display: none; }
        button { 
            width: 100%; padding: 12px; margin: 8px 0; border: none; border-radius: 6px; 
            cursor: pointer; font-size: 16px; transition: 0.3s; background: var(--primary-color); color: white;
        }
        button:hover { opacity: 0.9; transform: translateY(-2px); }
        .option-btn { background: #ecf0f1; color: #333; border: 1px solid #ddd; }
        .option-btn:hover { background: #dfe6e9; }
        #question-text { font-size: 1.2rem; margin-bottom: 1.5rem; font-weight: bold; }
    </style>
</head>
<body>

<div class="container">
    <div id="mode-selection">
        <h2>Chọn chế độ chơi</h2>
        <button onclick="startQuiz('mode1')">Chế độ 1: Toán học</button>
        <button onclick="startQuiz('mode2')">Chế độ 2: Khoa học</button>
    </div>

    <div id="quiz-container" class="hidden">
        <div id="progress">Câu hỏi 1/5</div>
        <p id="question-text"></p>
        <div id="answer-buttons"></div>
    </div>

    <div id="result-screen" class="hidden">
        <h2>Chúc mừng!</h2>
        <p>Bạn đã hoàn thành tất cả 5 câu hỏi.</p>
        <button onclick="location.reload()">Chơi lại</button>
    </div>
</div>

<script>
    const data = {
        mode1: [
            { q: "2 + 2 bằng mấy?", a: ["3", "4", "5", "6"], correct: 1 },
            { q: "Căn bậc hai của 9 là?", a: ["2", "3", "4", "5"], correct: 1 },
            { q: "10 / 2 = ?", a: ["2", "4", "5", "8"], correct: 2 },
            { q: "3 x 3 = ?", a: ["6", "9", "12", "15"], correct: 1 },
            { q: "Số nào là số nguyên tố?", a: ["4", "6", "7", "9"], correct: 2 }
        ],
        mode2: [
            { q: "Nước sôi ở bao nhiêu độ C?", a: ["90", "100", "110", "120"], correct: 1 },
            { q: "Hành tinh nào gần Mặt trời nhất?", a: ["Trái đất", "Sao Hỏa", "Sao Thủy", "Sao Kim"], correct: 2 },
            { q: "Công thức hóa học của nước?", a: ["CO2", "H2O", "O2", "NaCl"], correct: 1 },
            { q: "Con người có bao nhiêu lá phổi?", a: ["1", "2", "3", "4"], correct: 1 },
            { q: "Đơn vị đo cường độ dòng điện?", a: ["Volt", "Watt", "Ampe", "Ohm"], correct: 2 }
        ]
    };

    let currentMode = [];
    let currentQuestionIndex = 0;

    function startQuiz(mode) {
        currentMode = data[mode];
        currentQuestionIndex = 0;
        document.getElementById('mode-selection').classList.add('hidden');
        document.getElementById('quiz-container').classList.remove('hidden');
        showQuestion();
    }

    function showQuestion() {
        const question = currentMode[currentQuestionIndex];
        document.getElementById('progress').innerText = `Câu hỏi ${currentQuestionIndex + 1}/5`;
        document.getElementById('question-text').innerText = question.q;
        
        const btnContainer = document.getElementById('answer-buttons');
        btnContainer.innerHTML = '';
        
        question.a.forEach((text, index) => {
            const btn = document.createElement('button');
            btn.innerText = text;
            btn.classList.add('option-btn');
            btn.onclick = () => checkAnswer(index);
            btnContainer.appendChild(btn);
        });
    }

    function checkAnswer(selected) {
        if (selected === currentMode[currentQuestionIndex].correct) {
            currentQuestionIndex++;
            if (currentQuestionIndex < 5) {
                showQuestion();
            } else {
                document.getElementById('quiz-container').classList.add('hidden');
                document.getElementById('result-screen').classList.remove('hidden');
            }
        } else {
            alert("Sai rồi! Thử lại nhé.");
        }
    }
</script>

</body>
</html>
