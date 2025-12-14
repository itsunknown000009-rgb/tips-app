<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Daily Tips App</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f1f5f9;
      margin: 0;
      padding: 0;
    }

    .app {
      max-width: 420px;
      margin: 40px auto;
      background: white;
      padding: 20px;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      text-align: center;
    }

    h1 {
      margin-bottom: 20px;
    }

    .buttons button {
      width: 100%;
      padding: 12px;
      margin: 8px 0;
      border: none;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
      background: #4f46e5;
      color: white;
    }

    .buttons button:hover {
      background: #4338ca;
    }

    .tip-box {
      margin-top: 20px;
      padding: 15px;
      background: #f8fafc;
      border-radius: 10px;
      font-size: 16px;
      min-height: 80px;
    }

    .footer {
      margin-top: 15px;
      font-size: 13px;
      color: #666;
    }
  </style>
</head>

<body>

  <div class="app">
    <h1>Daily Tips</h1>

    <div class="buttons">
      <button onclick="showTip('health')">🩺 Health Tips</button>
      <button onclick="showTip('workout')">💪 Workout Tips</button>
      <button onclick="showTip('deen')">🕌 Deen Tips</button>
      <button onclick="showTip('outfit')">👕 Outfit Tips</button>
    </div>

    <div class="tip-box" id="tip">
      Click a category to get a tip 👆
    </div>

    <div class="footer">
      Made by you 😎
    </div>
  </div>

  <script>
    const tips = {
      health: [
        "Drink enough water every day.",
        "Get at least 7–8 hours of sleep.",
        "Eat fruits and vegetables daily.",
        "Take breaks from screens."
      ],
      workout: [
        "Warm up before every workout.",
        "Consistency is more important than intensity.",
        "Rest days help muscles grow.",
        "Focus on good form, not heavy weight."
      ],
      deen: [
        "Pray on time, even if it's short.",
        "Read a little Qur'an daily.",
        "Make small du'as throughout the day.",
        "Good character is part of iman."
      ],
      outfit: [
        "Wear clean and simple clothes.",
        "Confidence matters more than brands.",
        "Dress modestly and comfortably.",
        "Match colors, not prices."
      ]
    };

    function showTip(category) {
      const categoryTips = tips[category];
      const randomIndex = Math.floor(Math.random() * categoryTips.length);
      const tipBox = document.getElementById("tip");

      tipBox.textContent = categoryTips[randomIndex];
    }
  </script>

</body>
</html>
