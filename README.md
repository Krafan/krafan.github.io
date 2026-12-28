<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Unit-84 Terminal</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; min-height: 100vh; padding: 16px 16px 90px; color: #17191a;
    font: 14px "Courier New", ui-monospace, monospace;
    background: #24282a repeating-linear-gradient(45deg, #0000 0 22px, #ffffff08 22px 24px);
  }
  .steel {
    background: repeating-linear-gradient(90deg, #ffffff0d 0 1px, #0000 1px 3px), linear-gradient(160deg, #969c9e, #646a6d 55%, #7f8587);
    border: 3px solid #17191a; box-shadow: inset 0 2px #c5cbcd, inset 0 -3px #3b3f41, 4px 6px 0 #0007;
  }
  button { font: bold 12px "Courier New", monospace; cursor: pointer; color: #17191a; border: 2px solid #111; border-radius: 2px; background: #b9bfc1; box-shadow: inset 0 -5px #6d7375; padding: 6px 10px 9px; }
  button:active, button.on { background: #f2b705; box-shadow: inset 0 -2px #9a7400; }
  button:focus-visible { outline: 3px solid #fff; }

  .icons { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 18px; }
  .icons button { width: 86px; }
  .icons span { display: block; font-size: 28px; }

  .window { width: min(470px, 100%); margin: 0 auto 18px; padding: 5px; position: relative; }
  .title {
    display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 4px;
    font: 18px Impact, "Arial Narrow", sans-serif; text-transform: uppercase; letter-spacing: 1px;
    cursor: move; user-select: none; touch-action: none;
  }
  .title i { flex: 1; height: 16px; background: repeating-linear-gradient(-45deg, #f2b705 0 8px, #17191a 8px 16px); }
  .title button { background: #c62f1f; color: #fff; box-shadow: inset 0 -4px #7d1a10; padding: 2px 8px 6px; }
  .screen {
    padding: 14px; border: 4px ridge #999fa1; line-height: 1.6;
    background: radial-gradient(#2a1a02, #100a00); color: #ffb000; text-shadow: 0 0 6px #ffb000aa;
  }
  .screen a { color: inherit; }
  h1 { margin: 0 0 8px; font-size: 18px; text-transform: uppercase; }
  .gauge { height: 16px; border: 1px solid #ffb000; padding: 2px; margin-bottom: 8px; }
  .gauge b { display: block; height: 100%; background: repeating-linear-gradient(90deg, #ffb000 0 9px, #0000 9px 12px); }


  .taskbar { position: fixed; left: 0; right: 0; bottom: 0; display: flex; align-items: center; gap: 6px; padding: 8px; z-index: 9999; }
  #start { background: #c62f1f; color: #fff; box-shadow: inset 0 -5px #7d1a10; }
  .tasks { flex: 1; display: flex; gap: 6px; overflow: auto; }
  .tasks button { white-space: nowrap; }
  .clock { padding: 6px 10px; background: #100a00; color: #ffb000; border: 3px ridge #999fa1; white-space: nowrap; }

  /* harsh skin: flat, square, cold */
  body, button { font-family: Consolas, "Lucida Console", "DejaVu Sans Mono", Menlo, monospace; text-transform: uppercase; letter-spacing: 1px; }
  body { background: #0b0c0c repeating-linear-gradient(0deg, #0000 0 39px, #ffffff0d 39px 40px); }
  .steel { background: #4a4e4f; border: 3px solid #000; border-radius: 0; box-shadow: inset 0 0 0 1px #777c7d, 8px 8px 0 #000; }
  button, button:active, button.on { border-radius: 0; box-shadow: none; padding: 8px 10px; }
  button { background: #8b9091; border: 2px solid #000; }
  button:active, button.on { background: #000; color: #d8dcd6; }
  .icons button { width: auto; min-width: 110px; text-align: left; border-left: 8px solid #a8861a; }
  .title { font: bold 14px "Arial Narrow", "Roboto Condensed", "Helvetica Neue", Arial, sans-serif; letter-spacing: 4px; color: #fff; background: #000; }
  .title i { height: 8px; background: repeating-linear-gradient(-45deg, #a8861a 0 6px, #000 6px 12px); }
  .title button, #start { background: #8f1d14; color: #fff; box-shadow: none; }
  .screen { background: #050605; color: #c4cbc0; text-shadow: none; border: 2px solid #000; border-radius: 0; }
  h1 { font-size: 15px; border-bottom: 1px solid #c4cbc0; padding-bottom: 4px; }
  .gauge { border-color: #c4cbc0; }
  .gauge b { background: repeating-linear-gradient(90deg, #c4cbc0 0 6px, #0000 6px 8px); }
  .clock { background: #000; color: #c4cbc0; border: 2px solid #000; }

  /* boxed window names */
  .title .name { background: #c4cbc0; color: #000; padding: 5px 12px; border: 2px solid #000; outline: 2px solid #c4cbc0; margin: 2px; white-space: nowrap; }
  /* dotted title line */
  .title i { height: 0; background: none; border-top: 4px dotted #ba9f18; }
</style>
</head>
<body>

<nav class="icons">
  <button data-open="bio">PERSONNEL</button>
  <button data-open="skills">SYSTEMS</button>
  <button data-open="contact">COMMS</button>
  <button data-open="tape">TAPE</button>
</nav>

<section class="window steel" id="bio" data-name="PERSONNEL">
  <div class="title"><span class="name">Personnel file</span><i></i><button aria-label="Close">×</button></div>
  <div class="screen">
    <h1>Operator: [Your Name]</h1>
    ROLE: [your job / studies]<br>
    LOCATION: [your city]<br>
    HOBBIES: [hobby 1], [hobby 2], [hobby 3]<br><br>
    Fun fact: [something surprising about you].
  </div>
</section>

<section class="window steel" id="skills" data-name="SYSTEMS">
  <div class="title"><span class="name">Diagnostics</span><i></i><button aria-label="Close">×</button></div>
  <div class="screen">
    [Skill 1] - 90%<div class="gauge"><b style="width:90%"></b></div>
    [Skill 2] - 70%<div class="gauge"><b style="width:70%"></b></div>
    [Skill 3] - 50%<div class="gauge"><b style="width:50%"></b></div>
  </div>
</section>

<section class="window steel" id="contact" data-name="COMMS">
  <div class="title"><span class="name">Open channel</span><i></i><button aria-label="Close">×</button></div>
  <div class="screen">
    MAIL: <a href="mailto:you@example.com">you@example.com</a><br>
    WEB: <a href="https://example.com">example.com</a>
  </div>
</section>

<section class="window steel" id="tape" data-name="TAPE">
  <div class="title"><span class="name">Tape deck</span><i></i><button aria-label="Close">×</button></div>
  <div class="screen">SIDE A: [your favourite album or project]</div>
</section>

<footer class="taskbar steel">
  <button id="start">POWER</button>
  <div class="tasks"></div>
  <div class="clock"></div>
</footer>

<script>
  let z = 1;
  const tasks = document.querySelector('.tasks');
  const windows = [...document.querySelectorAll('.window')];

  function show(win) {
    win.hidden = false;
    win.style.zIndex = ++z;
    win.task.classList.add('on');
  }
  function hide(win) {
    win.hidden = true;
    win.task.classList.remove('on');
  }

  windows.forEach(win => {
    win.task = document.createElement('button');
    win.task.textContent = win.dataset.name;
    win.task.classList.add('on');
    win.task.onclick = () => win.hidden ? show(win) : hide(win);
    tasks.append(win.task);

    win.addEventListener('pointerdown', () => win.style.zIndex = ++z);
    win.querySelector('.title button').onclick = () => hide(win);

    const bar = win.querySelector('.title');
    let x = 0, y = 0, sx, sy;
    bar.onpointerdown = e => {
      if (e.target.tagName === 'BUTTON') return;
      sx = e.clientX - x; sy = e.clientY - y;
      bar.setPointerCapture(e.pointerId);
    };
    bar.onpointermove = e => {
      if (!bar.hasPointerCapture(e.pointerId)) return;
      x = e.clientX - sx; y = e.clientY - sy;
      win.style.left = x + 'px';
      win.style.top = y + 'px';
    };
  });

  document.querySelectorAll('[data-open]').forEach(b =>
    b.onclick = () => show(document.getElementById(b.dataset.open)));

  // POWER shuts all windows, or restores them if everything is closed
  document.getElementById('start').onclick = () => {
    const anyOpen = windows.some(w => !w.hidden);
    windows.forEach(anyOpen ? hide : show);
  };

  const clock = document.querySelector('.clock');
  const tick = () => clock.textContent =
    new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
  tick();
  setInterval(tick, 1000);
</script>
</body>
</html>
