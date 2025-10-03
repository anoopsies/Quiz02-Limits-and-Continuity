# Quiz02-Limits-and-Continuity
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Quiz: Limits and Continuity</title>
  <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
  <script id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    .question { margin-bottom: 20px; }
    button { padding: 10px; background: #007BFF; color: white; border: none; cursor: pointer; border-radius: 5px; }
    button:hover { background: #0056b3; }
    #result { margin-top: 20px; font-weight: bold; }
    .correct { color: green; }
    .incorrect { color: red; }
    .explanation { font-style: italic; color: #444; }
  </style>
</head>
<body>
  <h2>Quiz: Limits and Continuity (by AnoopSV)</h2>
  <form id="quizForm">

    <div class="question">
      <p>1. \(\lim_{x \to 0} \frac{\sin(5x)}{x} = ?\)</p>
      <label><input type="radio" name="q1" value="a"> 1</label><br>
      <label><input type="radio" name="q1" value="b"> 5</label><br>
      <label><input type="radio" name="q1" value="c"> 0</label><br>
      <label><input type="radio" name="q1" value="d"> Does not exist</label>
    </div>

    <div class="question">
      <p>2. A function \(f(x)\) is said to have \(\lim_{x \to a} f(x) = L\) if:</p>
      <label><input type="radio" name="q2" value="a"> For every \(\epsilon > 0\), there exists \(\delta > 0\) such that \(|x-a| < \delta \implies |f(x)-L| < \epsilon\)</label><br>
      <label><input type="radio" name="q2" value="b"> For every \(\epsilon > 0\), there exists \(\delta > 0\) such that \(|x-a| < \epsilon \implies |f(x)-L| < \delta\)</label><br>
      <label><input type="radio" name="q2" value="c"> \(f(x)\) is bounded near \(a\)</label><br>
      <label><input type="radio" name="q2" value="d"> \(f(x) = L\) for all \(x\)</label>
    </div>

    <div class="question">
      <p>3. \(\lim_{x \to 1} \frac{x^2 - 1}{x-1} = ?\)</p>
      <label><input type="radio" name="q3" value="a"> 1</label><br>
      <label><input type="radio" name="q3" value="b"> 2</label><br>
      <label><input type="radio" name="q3" value="c"> 0</label><br>
      <label><input type="radio" name="q3" value="d"> Does not exist</label>
    </div>

    <div class="question">
      <p>4. The product of two discontinuous functions is:</p>
      <label><input type="radio" name="q4" value="a"> always discontinuous</label><br>
      <label><input type="radio" name="q4" value="b"> may be continuous</label><br>
      <label><input type="radio" name="q4" value="c"> always continuous</label><br>
      <label><input type="radio" name="q4" value="d"> never continuous</label>
    </div>

    <div class="question">
      <p>5. The function \(f(x) = \frac{1}{x}\) is continuous on:</p>
      <label><input type="radio" name="q5" value="a"> \(\mathbb{R}\)</label><br>
      <label><input type="radio" name="q5" value="b"> \(\mathbb{R}\setminus\{0\}\)</label><br>
      <label><input type="radio" name="q5" value="c"> only at \(x=0\)</label><br>
      <label><input type="radio" name="q5" value="d"> nowhere</label>
    </div>

    <div class="question">
      <p>6. To make \(f(x) = \frac{x^2-1}{x-1}\) continuous at \(x=1\), we must define \(f(1)\) as:</p>
      <label><input type="radio" name="q6" value="a"> 0</label><br>
      <label><input type="radio" name="q6" value="b"> 1</label><br>
      <label><input type="radio" name="q6" value="c"> 2</label><br>
      <label><input type="radio" name="q6" value="d"> Does not exist</label>
    </div>

    <div class="question">
      <p>7. An essential discontinuity occurs when:</p>
      <label><input type="radio" name="q7" value="a"> LHL and RHL exist and are equal</label><br>
      <label><input type="radio" name="q7" value="b"> LHL and RHL exist but are not equal</label><br>
      <label><input type="radio" name="q7" value="c"> At least one of LHL or RHL does not exist</label><br>
      <label><input type="radio" name="q7" value="d"> Function is unbounded</label>
    </div>

    <div class="question">
      <p>8. \(\lim_{x \to 0^-} \frac{|x|}{x} = ?\)</p>
      <label><input type="radio" name="q8" value="a"> -1</label><br>
      <label><input type="radio" name="q8" value="b"> 1</label><br>
      <label><input type="radio" name="q8" value="c"> 0</label><br>
      <label><input type="radio" name="q8" value="d"> Does not exist</label>
    </div>

    <div class="question">
      <p>9. \(\lim_{x \to 0^+} \frac{|x|}{x} = ?\)</p>
      <label><input type="radio" name="q9" value="a"> -1</label><br>
      <label><input type="radio" name="q9" value="b"> 1</label><br>
      <label><input type="radio" name="q9" value="c"> 0</label><br>
      <label><input type="radio" name="q9" value="d"> Does not exist</label>
    </div>

    <div class="question">
      <p>10. For which function does \(\lim_{x \to 0} f(x)\) exist?</p>
      <label><input type="radio" name="q10" value="a"> \(f(x) = \frac{1}{x}\)</label><br>
      <label><input type="radio" name="q10" value="b"> \(f(x) = \sin\left(\frac{1}{x}\right)\)</label><br>
      <label><input type="radio" name="q10" value="c"> \(f(x) = x^2\)</label><br>
      <label><input type="radio" name="q10" value="d"> \(f(x) = \frac{|x|}{x}\)</label>
    </div>

    <button type="button" onclick="checkAnswers()">Submit</button>
  </form>

  <div id="result"></div>

  <script>
    const correctAnswers = {
      q1: {ans: "b", exp: "Using limit formula, \\(\\lim_{x\\to 0} \\sin(5x)/x = 5\\)."},
      q2: {ans: "a", exp: "This is the epsilon-delta definition of limit."},
      q3: {ans: "b", exp: "(x²-1)/(x-1) = (x-1)(x+1)/(x-1) = x+1, so at x→1 the value is 2."},
      q4: {ans: "b", exp: "Example: f(x)=sgn(x), g(x)=sgn(x). Their product is 1, continuous."},
      q5: {ans: "b", exp: "1/x is continuous everywhere except x=0."},
      q6: {ans: "c", exp: "Limit at x=1 is 2, so define f(1)=2 for continuity."},
      q7: {ans: "b", exp: "Jump discontinuity means left and right limits exist but differ."},
      q8: {ans: "a", exp: "From left of 0, |x|/x = -1."},
      q9: {ans: "b", exp: "From right of 0, |x|/x = 1."},
      q10: {ans: "c", exp: "Only x² tends to 0 as x→0. The others fail or do not exist."}
    };

    function checkAnswers() {
      let score = 0;
      let resultHTML = "<h3>Results:</h3>";

      for (let q in correctAnswers) {
        let userAnswer = document.querySelector(`input[name="${q}"]:checked`);
        if (userAnswer) {
          if (userAnswer.value === correctAnswers[q].ans) {
            score++;
            resultHTML += `<p>Question ${q.substring(1)}: <span class="correct">Correct</span> — ${correctAnswers[q].exp}</p>`;
          } else {
            resultHTML += `<p>Question ${q.substring(1)}: <span class="incorrect">Incorrect</span>. Correct answer: <b>${correctAnswers[q].ans.toUpperCase()}</b>. ${correctAnswers[q].exp}</p>`;
          }
        } else {
          resultHTML += `<p>Question ${q.substring(1)}: <span class="incorrect">Not answered</span>. Correct answer: <b>${correctAnswers[q].ans.toUpperCase()}</b>. ${correctAnswers[q].exp}</p>`;
        }
      }

      resultHTML += `<p><strong>Total Score: ${score} / ${Object.keys(correctAnswers).length}</strong></p>`;
      document.getElementById("result").innerHTML = resultHTML;
    }
  </script>
</body>
</html>
