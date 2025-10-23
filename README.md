[islamicQuiz.html](https://github.com/user-attachments/files/23100499/islamicQuiz.html)<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Islam Quiz</title>
<style>
  body { font-family: system-ui, -apple-system, Arial; max-width:700px; margin:40px auto; padding:0 20px; }
  .card { border-radius:8px; box-shadow:0 6px 18px rgba(0,0,0,0.08); padding:20px; }
  button { padding:10px 16px; margin:6px; border-radius:8px; border: none; cursor:pointer; }
  .choices { margin-top:10px; }
  .choice { display:block; margin:8px 0; }
</style>
</head>
<body>
  <div class="card" id="menu">
    <h1>Islam Quiz</h1>
    <button id="startBtn">Start Quiz</button>
    <button id="instrBtn">Instructions</button>
    <button id="licenseBtn">About / License</button>
  </div>

  <div class="card" id="quiz" style="display:none;">
    <div id="qnum"></div>
    <h2 id="question"></h2>
    <div class="choices" id="choices"></div>
    <button id="submitBtn">Submit</button>
    <button id="backBtn">Back to Menu</button>
  </div>

  <div class="card" id="result" style="display:none;">
    <h2>Quiz Finished</h2>
    <p id="score"></p>
    <button id="playAgain">Play Again</button>
    <button id="menuBtn">Back to Menu</button>
  </div>

<script>
const QUESTIONS = [
  {q:"How many Surahs (chapters) are there in the Qur'an?", choices:["100","110","114","120"], a:2},
  {q:"Which Surah is the opening chapter of the Qur'an?", choices:["Al-Fatiha","Al-Baqara","Yaseen","Al-Ikhlas"], a:0},
  {q:"Which Surah is the longest in the Qur'an?", choices:["Al-Nisa","Al-Baqara","Al-Imran","Al-Ma'idah"], a:1},
  {q:"Which prophet was swallowed by a big fish (mentioned in the Qur'an)?", choices:["Musa","Yunus","Ibrahim","Isa"], a:1},
  {q:"Who rebuilt the Ka'bah (mentioned in the Qur'an) with his son?", choices:["Ibrahim and Isma'il","Nuh and his son","Sulayman and Dawud","Musa and Harun"], a:0},
  {q:"Which Surah starts with 'Alif Lam Mim' and is the longest Surah?", choices:["Al-Baqara","Al-Fatiha","Al-Kahf","Yaseen"], a:0}
];

let order, index, score;

function shuffle(a){ for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]] } }

const menu = document.getElementById('menu');
const quiz = document.getElementById('quiz');
const result = document.getElementById('result');

document.getElementById('startBtn').onclick = () => startQuiz();
document.getElementById('instrBtn').onclick = () => alert("Select the correct answer and press Submit. Score shown at the end.");
document.getElementById('licenseBtn').onclick = () => alert("Free to use (MIT). Questions are factual items referenced in the Qur'an.");

document.getElementById('submitBtn').onclick = submitAnswer;
document.getElementById('backBtn').onclick = () => { quiz.style.display='none'; menu.style.display='block'; };
document.getElementById('playAgain').onclick = startQuiz;
document.getElementById('menuBtn').onclick = () => { result.style.display='none'; menu.style.display='block'; };

function startQuiz(){
  order = QUESTIONS.slice();
  shuffle(order);
  index = 0; score = 0;
  menu.style.display='none';
  result.style.display='none';
  quiz.style.display='block';
  showQuestion();
}

function showQuestion(){
  if(index >= order.length){ showResult(); return;}
  const q = order[index];
  document.getElementById('qnum').textContent = `Question ${index+1} of ${order.length}`;
  document.getElementById('question').textContent = q.q;
  const choicesDiv = document.getElementById('choices');
  choicesDiv.innerHTML = '';
  q.choices.forEach((c,i) => {
    const label = document.createElement('label');
    label.className='choice';
    label.innerHTML = `<input type="radio" name="opt" value="${i}"> ${c}`;
    choicesDiv.appendChild(label);
  });
}

function submitAnswer(){
  const selected = document.querySelector('input[name="opt"]:checked');
  if(!selected){ alert("Please pick an answer."); return; }
  const picked = Number(selected.value);
  const correct = order[index].a;
  if(picked === correct){ score++; alert("Correct!"); } else { alert("Incorrect. Correct: " + order[index].choices[correct]); }
  index++;
  showQuestion();
}

function showResult(){
  quiz.style.display='none';
  result.style.display='block';
  document.getElementById('score').textContent = `Your score: ${score} / ${order.length}`;
}
</script>
</body>
</html>

