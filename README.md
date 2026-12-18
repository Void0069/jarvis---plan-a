# jarvis---plan-a
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#050b17">
<title>JARVIS</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<!-- YOUR EXISTING AUTH SCREEN GOES HERE, e.g. <section id="auth-screen">…</section>
     After login, call: window.Jarvis.show()  (hides #auth-screen, shows the assistant). -->

<main id="jarvis-screen" class="screen" aria-label="JARVIS assistant">

  <header class="top">
    <div class="face-wrap">
      <svg id="face" data-state="idle" viewBox="0 0 200 230" role="img" aria-label="JARVIS face">
        <defs>
          <radialGradient id="skin" cx="50%" cy="45%" r="60%">
            <stop offset="0" stop-color="#7ff5e6"/><stop offset="1" stop-color="#2fb6b0"/>
          </radialGradient>
          <filter id="glow"><feGaussianBlur stdDeviation="3" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
          <clipPath id="faceClip"><path d="M52 92 Q52 60 100 60 Q148 60 148 92 L146 140 Q140 188 100 192 Q60 188 54 140Z"/></clipPath>
        </defs>
        <circle class="halo" cx="100" cy="115" r="96"/>
        <path class="hair" d="M30 125 Q24 40 100 28 Q176 40 170 125 L166 200 L150 200 L148 120 L52 120 L50 200 L34 200Z"/>
        <path class="skin" d="M52 92 Q52 60 100 60 Q148 60 148 92 L146 140 Q140 188 100 192 Q60 188 54 140Z"/>
        <g clip-path="url(#faceClip)">
          <rect class="scan" x="40" y="55" width="120" height="3"/>
          <g class="noise"><rect x="40" y="100" width="120" height="1"/><rect x="40" y="130" width="120" height="1"/><rect x="40" y="160" width="120" height="1"/></g>
        </g>
        <path class="hair" d="M48 96 Q50 52 100 50 Q150 52 152 96 L140 84 L132 100 L120 78 L110 100 L100 74 L90 100 L80 78 L68 100 L60 84Z"/>
        <g id="eyes" filter="url(#glow)">
          <g class="eye" id="eyeL"><ellipse class="sclera" cx="78" cy="118" rx="16" ry="10"/><circle class="iris" cx="78" cy="118" r="7"/><circle class="pupil" cx="78" cy="118" r="3"/></g>
          <g class="eye" id="eyeR"><ellipse class="sclera" cx="122" cy="118" rx="16" ry="10"/><circle class="iris" cx="122" cy="118" r="7"/><circle class="pupil" cx="122" cy="118" r="3"/></g>
        </g>
        <path class="clip" d="M150 100 l12 10 M162 100 l-12 10"/>
        <path id="mouth" d="M92 166 Q100 168 108 166"/>
      </svg>
      <div class="scanlines" aria-hidden="true"></div>
    </div>
    <div class="bar">
      <span class="dot"></span>
      <span id="status" aria-live="polite">Idle</span>
      <span class="spacer"></span>
      <button id="btnStop" class="icon" hidden aria-label="Stop speaking">■</button>
      <button id="btnVoice" class="icon" aria-pressed="false" aria-label="Voice replies off">🔇</button>
      <button id="btnSettings" class="icon" aria-label="Voice settings">⚙</button>
      <button id="btnClear" class="icon" aria-label="Clear conversation">🗑</button>
    </div>
    <div id="settings" class="settings" hidden>
      <label for="voiceSelect">Voice</label>
      <select id="voiceSelect"><option>Default</option></select>
    </div>
  </header>

  <section id="log" class="log" aria-live="polite" aria-label="Conversation"></section>

  <p id="notice" class="notice" hidden></p>

  <form id="composer" class="composer" autocomplete="off">
    <button type="button" id="btnCam" class="icon round" aria-label="Open camera">📷</button>
    <button type="button" id="btnMic" class="icon round" aria-label="Speak a message">🎤</button>
    <input id="input" type="text" placeholder="Message JARVIS" enterkeyhint="send" aria-label="Message">
    <button type="submit" id="btnSend" class="send" aria-label="Send">Send</button>
  </form>

  <div id="camPanel" class="cam" hidden role="dialog" aria-label="Camera text reader">
    <video id="video" playsinline muted></video>
    <canvas id="canvas" hidden></canvas>
    <p id="camMsg" class="cam-msg"></p>
    <textarea id="ocrText" rows="4" hidden aria-label="Recognised text, editable" placeholder="Recognised text appears here"></textarea>
    <div class="cam-actions">
      <button type="button" id="btnShot" class="send">Capture</button>
      <button type="button" id="btnRetake" class="ghost" hidden>Retake</button>
      <button type="button" id="btnAnalyse" class="send" hidden>Analyse</button>
      <button type="button" id="btnCamClose" class="ghost">Close</button>
    </div>
  </div>
</main>

<script src="script.js"></script>
</body>
</html>
