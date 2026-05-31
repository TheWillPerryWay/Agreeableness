# Agreeableness
FREE Agreeableness Test
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agreeableness Assessment</title>

<style>
body {
    font-family: Arial, sans-serif;
    max-width: 900px;
    margin: 40px auto;
    padding: 20px;
    line-height: 1.5;
}

h1 {
    text-align: center;
}

.question {
    margin-bottom: 28px;
    padding-bottom: 18px;
    border-bottom: 1px solid #ddd;
}

.scale {
    display: flex;
    justify-content: space-between;
    margin-top: 10px;
    flex-wrap: wrap;
    gap: 8px;
}

.option {
    text-align: center;
    min-width: 70px;
}

.result {
    display: none;
    margin-top: 30px;
    padding: 20px;
    background: #f4f7fa;
    border-radius: 8px;
}

button {
    padding: 12px 24px;
    font-size: 16px;
    cursor: pointer;
}

.score {
    font-size: 28px;
    font-weight: bold;
}
</style>
</head>
<body>

<h1>Agreeableness Assessment</h1>

<p>
Please rate how much you agree with each statement.
</p>

<p>
<strong>Scale:</strong><br>
1 = Strongly Disagree<br>
2 = Disagree<br>
3 = Slightly Disagree<br>
4 = Neutral<br>
5 = Slightly Agree<br>
6 = Agree<br>
7 = Strongly Agree
</p>

<form id="testForm">

<div id="questions"></div>

<button type="submit">Calculate Score</button>

</form>

<div id="result" class="result">
    <h2>Your Results</h2>
    <p class="score" id="scoreText"></p>
    <p id="levelText"></p>
    <p id="descriptionText"></p>
</div>

<script>

const questions = [

{
id:1,
text:"I make an effort to be considerate of other people's feelings.",
reverse:false
},
{
id:2,
text:"I am willing to compromise to maintain good relationships.",
reverse:false
},
{
id:3,
text:"I tend to trust people until they give me a reason not to.",
reverse:false
},
{
id:4,
text:"I am patient when dealing with difficult people.",
reverse:false
},
{
id:5,
text:"I enjoy helping others even when there is no personal benefit.",
reverse:false
},
{
id:6,
text:"I am critical of others' mistakes.",
reverse:true
},
{
id:7,
text:"I can be harsh or blunt when expressing my opinions.",
reverse:true
},
{
id:8,
text:"I often put my own interests ahead of others' needs.",
reverse:true
},
{
id:9,
text:"I find it difficult to forgive people after they disappoint me.",
reverse:true
},
{
id:10,
text:"I frequently argue just to prove my point.",
reverse:true
},
{
id:11,
text:"I try to understand another person's perspective before judging them.",
reverse:false
},
{
id:12,
text:"When someone disagrees with me, I immediately become defensive.",
reverse:true
}

];

const container = document.getElementById("questions");

questions.forEach(q => {

const div = document.createElement("div");
div.className = "question";

let html = `<p><strong>${q.id}. ${q.text}</strong></p>`;
html += '<div class="scale">';

for(let i=1;i<=7;i++){
html += `
<label class="option">
<input type="radio" name="q${q.id}" value="${i}">
<br>${i}
</label>
`;
}

html += '</div>';

div.innerHTML = html;
container.appendChild(div);

});

document.getElementById("testForm").addEventListener("submit", function(e){

e.preventDefault();

let total = 0;

for(const q of questions){

const selected = document.querySelector(`input[name="q${q.id}"]:checked`);

if(!selected){
alert("Please answer all questions.");
return;
}

let value = parseInt(selected.value);

if(q.reverse){
value = 8 - value;
}

total += value;
}

const average = total / questions.length;

let level = "";
let description = "";

if(average < 2.5){
level = "Very Low Agreeableness";
description =
"You tend to prioritize directness, independence, and personal objectives over harmony and accommodation.";
}
else if(average < 3.5){
level = "Low Agreeableness";
description =
"You may be somewhat skeptical, competitive, or willing to challenge others when necessary.";
}
else if(average < 4.5){
level = "Average Agreeableness";
description =
"You generally balance cooperation with assertiveness depending on the situation.";
}
else if(average < 5.5){
level = "Moderately High Agreeableness";
description =
"You are typically cooperative, considerate, and motivated to maintain positive relationships.";
}
else if(average < 6.3){
level = "High Agreeableness";
description =
"You are strongly oriented toward empathy, cooperation, trust, and helping others.";
}
else{
level = "Very High Agreeableness";
description =
"You are exceptionally compassionate, forgiving, cooperative, and relationship-focused.";
}

document.getElementById("scoreText").innerText =
`Average Score: ${average.toFixed(2)} / 7`;

document.getElementById("levelText").innerHTML =
`<strong>${level}</strong>`;

document.getElementById("descriptionText").innerText =
description;

document.getElementById("result").style.display = "block";

window.scrollTo({
top: document.body.scrollHeight,
behavior: "smooth"
});

});

</script>

</body>
</html>
