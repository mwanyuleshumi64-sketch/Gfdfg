<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>CORE – Skill Mastery</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, sans-serif; }
    body { background: #0a0a0f; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
    .app { width: 100%; max-width: 400px; background: #12121a; color: #eaeaea; border-radius: 32px; overflow: hidden; box-shadow: 0 20px 50px rgba(0,0,0,0.6); position: relative; height: 95vh; display: flex; flex-direction: column; }
    .header { padding: 24px 20px 10px; display: flex; justify-content: space-between; align-items: center; }
    .header h1 { font-size: 26px; font-weight: 700; background: linear-gradient(135deg, #6b8cff, #b06eff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .streak { background: #1e1e2a; padding: 8px 16px; border-radius: 20px; font-size: 14px; color: #ffd56b; display: flex; align-items: center; gap: 6px; }
    .tab-bar { display: flex; padding: 0 16px; gap: 8px; border-bottom: 1px solid #2a2a35; overflow-x: auto; }
    .tab { padding: 10px 16px; border-radius: 20px 20px 0 0; font-size: 14px; font-weight: 600; color: #7b7b8c; white-space: nowrap; }
    .tab.active { color: #b06eff; background: rgba(176,110,255,0.1); border-bottom: 2px solid #b06eff; }
    .content { flex: 1; overflow-y: auto; padding: 20px; }
    .quest-card { background: #1e1e2a; border-radius: 24px; padding: 24px; margin-bottom: 20px; border: 1px solid #2a2a35; }
    .quest-label { font-size: 12px; text-transform: uppercase; letter-spacing: 1px; color: #b06eff; margin-bottom: 8px; }
    .quest-title { font-size: 20px; font-weight: 700; margin-bottom: 6px; }
    .quest-desc { font-size: 14px; color: #a0a0b0; line-height: 1.5; margin-bottom: 20px; }
    .simulate-box { background: #0d0d16; border-radius: 16px; padding: 16px; margin: 16px 0; border: 1px dashed #3a3a4a; }
    .simulate-box p { font-size: 14px; font-style: italic; color: #c0c0d0; }
    .btn-group { display: flex; gap: 12px; flex-wrap: wrap; }
    .btn { padding: 12px 20px; border-radius: 30px; border: none; font-weight: 600; font-size: 14px; cursor: pointer; transition: 0.2s; }
    .btn-primary { background: linear-gradient(135deg, #6b8cff, #b06eff); color: white; flex: 1; }
    .btn-outline { background: transparent; border: 1px solid #3a3a4a; color: #eaeaea; }
    .reflection-area { margin-top: 20px; }
    .reflection-area textarea { width: 100%; height: 100px; background: #0d0d16; border: 1px solid #3a3a4a; border-radius: 16px; padding: 14px; color: white; font-size: 14px; resize: none; }
    .progress-bar { height: 6px; background: #2a2a35; border-radius: 3px; margin-top: 16px; }
    .progress-fill { width: 40%; height: 100%; background: linear-gradient(90deg, #6b8cff, #b06eff); border-radius: 3px; }
    .daily-cycle { display: flex; justify-content: space-between; font-size: 12px; color: #7b7b8c; margin-top: 6px; }
    .nav-bottom { display: flex; justify-content: space-around; padding: 14px 20px; border-top: 1px solid #2a2a35; background: #0e0e14; }
    .nav-icon { font-size: 20px; color: #7b7b8c; }
    .nav-icon.active { color: #b06eff; }
  </style>
</head>
<body>
<div class="app">
  <div class="header">
    <h1>CORE</h1>
    <div class="streak">🔥 5 days</div>
  </div>
  <div class="tab-bar">
    <div class="tab active">🗣️ Comm</div>
    <div class="tab">🧠 Meta</div>
    <div class="tab">📈 Mktg</div>
    <div class="tab">⏳ Prod</div>
    <div class="tab">✍️ Write</div>
  </div>
  <div class="content">
    <div class="quest-card">
      <div class="quest-label">TODAY'S QUEST</div>
      <div class="quest-title">Active Listening Micro-Practice</div>
      <div class="quest-desc">In your next conversation, use the phrase “It sounds like you’re feeling…” once. Notice the response.</div>
      
      <div class="simulate-box">
        <p><strong>Simulator prompt:</strong><br>Your colleague says: “I’m just exhausted, nobody listens to my ideas in meetings.”</p>
      </div>
      
      <div class="btn-group">
        <button class="btn btn-outline" id="recordBtn">🎙️ Record Response</button>
        <button class="btn btn-primary" id="completeBtn">✓ Mark Complete</button>
      </div>
      
      <div class="reflection-area">
        <textarea placeholder="Quick reflection: How did it feel? What would you do differently?"></textarea>
      </div>
      
      <div class="progress-bar">
        <div class="progress-fill"></div>
      </div>
      <div class="daily-cycle">
        <span>DESIGN</span><span>EXECUTE</span><span>CAPTURE</span><span>CORRECT</span>
      </div>
    </div>
  </div>
  <div class="nav-bottom">
    <span class="nav-icon active">🏠</span>
    <span class="nav-icon">🔍</span>
    <span class="nav-icon">📊</span>
    <span class="nav-icon">👤</span>
  </div>
</div>

<script>
  // Bare bones interaction: demo for the prototype
  document.getElementById('recordBtn').addEventListener('click', function() {
    alert('🔴 Recording started... (demo) \nSay: “It sounds like you’re feeling unheard and frustrated.”');
  });
  document.getElementById('completeBtn').addEventListener('click', function() {
    const today = new Date().toDateString();
    if(localStorage.getItem('core-quest-done') === today) {
      alert('Quest already completed for today. Great consistency!');
      return;
    }
    localStorage.setItem('core-quest-done', today);
    let streak = parseInt(localStorage.getItem('core-streak') || '0');
    streak++;
    localStorage.setItem('core-streak', streak);
    document.querySelector('.streak').innerHTML = `🔥 ${streak} days`;
    alert('Quest completed! Streak updated. Keep the loop going.');
  });

  // On load, show streak
  window.onload = function() {
    let streak = localStorage.getItem('core-streak') || '0';
    document.querySelector('.streak').innerHTML = `🔥 ${streak} days`;
  };
</script>
</body>
</html>
