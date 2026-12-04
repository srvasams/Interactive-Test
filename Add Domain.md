---
layout: null
title: Domain verification walkthrough
permalink: /add-domain.html
---
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="An animated walkthrough of adding a domain and preparing its DNS verification record.">
  <title>Verify a domain | Security Cloud Control</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: #182230;
      background: #f4f7fb;
      font-synthesis: none;
    }
    * { box-sizing: border-box; }
    body { margin: 0; padding: 32px 18px; }
    main { width: min(920px, 100%); margin: 0 auto; }
    h1 { margin: 0 0 8px; font-size: clamp(1.5rem, 3vw, 2rem); letter-spacing: -.02em; }
    .intro { max-width: 680px; margin: 0 0 22px; color: #485568; line-height: 1.55; }
    .demo { overflow: hidden; border: 1px solid #d4dce8; border-radius: 14px; background: white; box-shadow: 0 12px 36px #152c4b12; }
    .demo-header { display: flex; align-items: center; gap: 10px; min-height: 54px; padding: 12px 18px; border-bottom: 1px solid #e2e8f0; font-weight: 650; }
    .brand-mark { display: grid; width: 26px; height: 26px; place-items: center; border-radius: 7px; color: white; background: #0875c9; font-size: .78rem; }
    .workspace { position: relative; min-height: 340px; padding: 30px clamp(18px, 5vw, 54px); background: linear-gradient(135deg, #f9fbfe, #edf4fb); }
    .crumb { margin-bottom: 8px; color: #627187; font-size: .82rem; }
    .workspace h2 { margin: 0 0 18px; font-size: 1.25rem; }
    .domain-card { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 16px; border: 1px solid #dae2ec; border-radius: 10px; background: #fff; }
    .domain-card strong { display: block; }
    .domain-card small { color: #637187; }
    .pill { padding: 4px 9px; border-radius: 999px; color: #135b39; background: #e4f6ec; font-size: .78rem; font-weight: 700; }
    .scrim { position: absolute; inset: 0; display: grid; place-items: center; padding: 16px; background: #17263c50; }
    .modal { width: min(400px, 100%); padding: 22px; border: 1px solid #d7deea; border-radius: 12px; background: #fff; box-shadow: 0 18px 48px #101e3340; }
    .modal h3 { margin: 0 0 6px; font-size: 1.05rem; }
    .modal-sub { margin: 0 0 20px; color: #66748a; font-size: .84rem; }
    .progress { display: flex; gap: 8px; margin-bottom: 20px; }
    .progress span { height: 4px; flex: 1; border-radius: 5px; background: #dce3ed; }
    .progress span.on { background: #0875c9; }
    label { display: block; margin-bottom: 6px; font-size: .82rem; font-weight: 650; }
    .field { display: flex; align-items: center; min-height: 42px; padding: 9px 11px; border: 1px solid #94a6bb; border-radius: 6px; background: white; font-size: .92rem; }
    .field.muted { color: #536177; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: .8rem; overflow-wrap: anywhere; }
    .typing { display: inline-block; width: 2px; height: 1.15em; margin-left: 2px; vertical-align: text-bottom; background: #0875c9; animation: caret 850ms steps(1, end) infinite; }
    @keyframes caret { 50% { opacity: 0; } }
    .modal-actions { display: flex; justify-content: space-between; align-items: center; margin-top: 20px; }
    button { font: inherit; cursor: pointer; }
    .text-button { padding: 8px 0; border: 0; color: #45566d; background: transparent; }
    .primary { padding: 9px 14px; border: 0; border-radius: 6px; color: white; background: #0875c9; font-weight: 650; }
    .primary:disabled { opacity: .5; cursor: default; }
    button:focus-visible { outline: 3px solid #0b78d0; outline-offset: 3px; }
    .stage { position: absolute; inset: 0; display: none; }
    .stage.active { display: block; animation: reveal 420ms ease-out both; }
    @keyframes reveal { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
    .token-callout { display: grid; grid-template-columns: 1fr auto; gap: 14px; align-items: center; margin-top: 14px; padding: 13px; border: 1px solid #cae2f5; border-radius: 8px; background: #f1f8fe; }
    .token-callout strong { display: block; margin-bottom: 3px; font-size: .82rem; }
    .token-callout code { color: #42536a; font-size: .76rem; overflow-wrap: anywhere; }
    .token-badge { color: #0866ad; font-size: 1.2rem; }
    .next-step { margin: 14px 0 0; color: #526176; font-size: .85rem; }
    .stage-label { min-height: 24px; margin: 18px 0 0; color: #42536a; font-size: .88rem; font-weight: 650; }
    .controls { display: flex; flex-wrap: wrap; align-items: center; gap: 10px; padding: 14px 18px; border-top: 1px solid #e2e8f0; }
    .control-group { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    .audio-controls { margin-left: 8px; padding-left: 16px; border-left: 1px solid #e2e8f0; }
    .control-button { padding: 8px 12px; border: 1px solid #b8c5d5; border-radius: 7px; color: #18324f; background: white; font-size: .88rem; font-weight: 650; }
    .control-button:hover { background: #f4f8fc; }
    .control-hint { margin-left: auto; color: #66748a; font-size: .78rem; }
    .visually-hidden { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; }
    .source-note { margin: 10px 2px 0; color: #69778a; font-size: .76rem; }
    .documentation { margin-top: 24px; padding: clamp(18px, 4vw, 30px); border: 1px solid #d4dce8; border-radius: 14px; background: #fff; }
    .documentation h2 { margin: 0 0 10px; font-size: 1.25rem; }
    .documentation h3 { margin: 22px 0 8px; font-size: 1rem; }
    .documentation p { color: #485568; line-height: 1.55; }
    .documentation ol, .documentation ul { padding-left: 1.3rem; color: #35445a; line-height: 1.55; }
    .documentation li { margin-bottom: 10px; padding-left: 3px; }
    .note { margin: 14px 0; padding: 12px 14px; border-left: 4px solid #0875c9; border-radius: 0 8px 8px 0; background: #f1f8fe; color: #35445a; }
    @media (max-width: 560px) {
      body { padding: 22px 12px; }
      .workspace { min-height: 365px; padding: 22px 14px; }
      .token-callout { grid-template-columns: 1fr; }
      .control-hint { display: none; }
      .audio-controls { margin-left: 0; padding-left: 0; border-left: 0; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; }
    }
  </style>
</head>
<body>
  <main>
    <h1>Add a domain for identity-provider routing</h1>
    <p class="intro">Follow the short sequence: enter a domain, add it, and use the generated verification token to prepare a DNS TXT record.</p>

    <section class="demo" aria-label="Animated domain verification walkthrough">
      <div class="demo-header"><span class="brand-mark" aria-hidden="true">S</span> Security Cloud Control <span aria-hidden="true">›</span> Domains</div>
      <div class="workspace">
        <div class="crumb">Platform Administration / Domains</div>
        <h2>Domains</h2>
        <article class="domain-card">
          <div><strong>Existing organization domain</strong><small>Verified for sign-in routing</small></div>
          <span class="pill">Verified</span>
        </article>

        <div class="stage active" data-stage="0" aria-hidden="false">
          <div class="scrim">
            <div class="modal">
              <h3>Add a domain <span class="modal-step">(1/2)</span></h3>
              <p class="modal-sub">Enter the domain to use for identity-provider routing.</p>
              <div class="progress" aria-hidden="true"><span class="on"></span><span></span></div>
              <label>Domain name</label>
              <div class="field" aria-live="polite"><span class="typed-domain">demo.example.com</span><span class="typing" aria-hidden="true"></span></div>
              <div class="modal-actions"><button class="text-button" type="button" tabindex="-1">Cancel</button><button class="primary" type="button">Add domain</button></div>
            </div>
          </div>
        </div>

        <div class="stage" data-stage="1" aria-hidden="true">
          <div class="scrim">
            <div class="modal">
              <h3>Add a domain <span class="modal-step">(1/2)</span></h3>
              <p class="modal-sub">Confirm the domain name before adding it.</p>
              <div class="progress" aria-hidden="true"><span class="on"></span><span></span></div>
              <label>Domain name</label>
              <div class="field">demo.example.com</div>
              <div class="modal-actions"><button class="text-button" type="button" tabindex="-1">Cancel</button><button class="primary" type="button">Add domain</button></div>
            </div>
          </div>
        </div>

        <div class="stage" data-stage="2" aria-hidden="true">
          <div class="scrim">
            <div class="modal">
              <h3>Verify your domain <span class="modal-step">(2/2)</span></h3>
              <p class="modal-sub">Add this verification token to a TXT record at your DNS host.</p>
              <div class="progress" aria-hidden="true"><span class="on"></span><span class="on"></span></div>
              <label>Domain name</label>
              <div class="field">demo.example.com</div>
              <div class="token-callout">
                <div><strong>DNS verification token</strong><code>cisco-verification=example-token-7f3a</code></div>
                <span class="token-badge" aria-hidden="true">✓</span>
              </div>
              <p class="next-step">Next: create a TXT record and enter the token as its value.</p>
            </div>
          </div>
        </div>
      </div>
      <div class="controls">
        <div class="control-group" aria-label="Animation controls">
          <button class="control-button" id="play-pause" type="button" aria-pressed="false">Play animation</button>
          <button class="control-button" id="replay" type="button">Replay</button>
        </div>
        <div class="control-group audio-controls" aria-label="Narration controls">
          <button class="control-button" id="read-aloud" type="button" aria-pressed="false">Read instructions aloud</button>
          <button class="control-button" id="stop-audio" type="button" disabled>Stop narration</button>
        </div>
        <span class="control-hint" id="status" aria-live="polite">Animation paused</span>
        <span class="visually-hidden" id="audio-status" aria-live="polite"></span>
      </div>
    </section>
    <p class="source-note">Animated recreation of the domain setup shown in the Vidcast segment from 13:40 to 14:00. The domain and verification token are examples.</p>

    <section class="documentation" aria-labelledby="verification-steps">
      <h2 id="verification-steps">Claim and verify a domain</h2>
      <p>Before you begin, make sure you can add DNS records at your domain registrar.</p>
      <ol>
        <li>From the Security Cloud Control Home page, select <strong>Platform Management</strong>.</li>
        <li>Select <strong>Platform Management &gt; Auth Config &gt; Domains</strong>.</li>
        <li>On the Domains page, select <strong>+ Add domain</strong>.</li>
        <li>Enter the domain to claim, then select <strong>Next</strong>.</li>
        <li>After selecting <strong>Add domain</strong>, navigate to your DNS host and create a TXT record. Enter the root domain or subdomain in <strong>Record name</strong>, and the DNS verification token in <strong>Value</strong>.</li>
        <li>Save the DNS record and allow time for it to propagate.</li>
        <li>Return to the Add New Domain page and select <strong>Verify</strong>. After verification succeeds, you can remove the TXT record.</li>
      </ol>

      <h3>If verification fails</h3>
      <ul>
        <li>Wait longer for the DNS record to propagate.</li>
        <li>Check that the record type, name, and value match the details shown in Security Cloud Control.</li>
      </ul>

      <p class="note"><strong>Domain limit:</strong> Security Cloud Control currently supports verifying one domain. New organizations can create more than one domain. For help verifying multiple domains, contact Cisco Technical Assistance Center (TAC).</p>

      <h3>What to do next</h3>
      <p>Integrate an identity provider with Security Cloud Sign On, and reset passwords and MFA settings for users in the claimed domain.</p>
    </section>
  </main>

  <script>
    (() => {
      const stages = [...document.querySelectorAll('.stage')];
      const playButton = document.getElementById('play-pause');
      const replayButton = document.getElementById('replay');
      const status = document.getElementById('status');
      const readAloudButton = document.getElementById('read-aloud');
      const stopAudioButton = document.getElementById('stop-audio');
      const audioStatus = document.getElementById('audio-status');
      const speech = 'speechSynthesis' in window ? window.speechSynthesis : null;
      const domain = 'demo.example.com';
      const intervalMs = 4200;
      let stageIndex = 0;
      let timer = null;
      let typingTimer = null;
      let typed = 0;
      let narration = null;

      function setStage(index) {
        stageIndex = index;
        stages.forEach((stage, i) => {
          stage.classList.toggle('active', i === index);
          stage.setAttribute('aria-hidden', String(i !== index));
        });
        status.textContent = `Step ${index + 1} of ${stages.length}`;
      }

      function stop() {
        window.clearInterval(timer);
        window.clearInterval(typingTimer);
        timer = null;
        typingTimer = null;
        playButton.textContent = 'Play animation';
        playButton.setAttribute('aria-pressed', 'false');
        status.textContent = 'Animation paused';
      }

      function play() {
        if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
          status.textContent = 'Motion is reduced by your system setting';
          return;
        }
        if (stageIndex === stages.length - 1) setStage(0);
        playButton.textContent = 'Pause animation';
        playButton.setAttribute('aria-pressed', 'true');
        status.textContent = 'Step 1 of 3';
        timer = window.setInterval(() => setStage((stageIndex + 1) % stages.length), intervalMs);
        typed = 0;
        document.querySelector('.typed-domain').textContent = '';
        document.querySelector('.stage[data-stage="0"] .primary').disabled = true;
        typingTimer = window.setInterval(() => {
          typed += 1;
          document.querySelector('.typed-domain').textContent = domain.slice(0, typed);
          if (typed >= domain.length) {
            window.clearInterval(typingTimer);
            document.querySelector('.stage[data-stage="0"] .primary').disabled = false;
          }
        }, 100);
      }

      playButton.addEventListener('click', () => timer ? stop() : play());
      replayButton.addEventListener('click', () => {
        stop();
        typed = 0;
        document.querySelector('.typed-domain').textContent = '';
        setStage(0);
        play();
      });

      function resetNarration(message) {
        readAloudButton.textContent = 'Read instructions aloud';
        readAloudButton.setAttribute('aria-pressed', 'false');
        stopAudioButton.disabled = true;
        audioStatus.textContent = message;
      }

      function chooseNarrationVoice() {
        const voices = speech?.getVoices() ?? [];
        const englishVoices = voices.filter(voice => /^en([_-]|$)/i.test(voice.lang));
        const availableVoices = englishVoices.length ? englishVoices : voices;
        const namedFemaleVoice = /\b(ava|aria|allison|amy|emma|hazel|ivy|jenny|joanna|karen|kendra|kimberly|libby|moira|natasha|salli|serena|susan|tessa|victoria|zira)\b|female|woman/i;

        return availableVoices.find(voice => /\bsamantha\b/i.test(voice.name))
          || availableVoices.find(voice => namedFemaleVoice.test(voice.name))
          || availableVoices.find(voice => /^en-US$/i.test(voice.lang))
          || availableVoices[0]
          || null;
      }

      readAloudButton.addEventListener('click', () => {
        if (!speech || !('SpeechSynthesisUtterance' in window)) {
          audioStatus.textContent = 'Text-to-speech is not available in this browser.';
          return;
        }
        if (speech.speaking && speech.paused) {
          speech.resume();
          readAloudButton.textContent = 'Pause narration';
          readAloudButton.setAttribute('aria-pressed', 'true');
          audioStatus.textContent = 'Narration resumed.';
          return;
        }
        if (speech.speaking) {
          speech.pause();
          readAloudButton.textContent = 'Resume narration';
          readAloudButton.setAttribute('aria-pressed', 'false');
          audioStatus.textContent = 'Narration paused.';
          return;
        }

        narration = new SpeechSynthesisUtterance(document.querySelector('.documentation').innerText.replace(/\s+/g, ' ').trim());
        narration.lang = 'en-US';
        narration.voice = chooseNarrationVoice();
        narration.onend = () => {
          narration = null;
          resetNarration('Narration finished.');
        };
        narration.onerror = (event) => {
          narration = null;
          resetNarration(event.error === 'canceled' ? 'Narration stopped.' : 'Narration could not be played.');
        };
        readAloudButton.textContent = 'Pause narration';
        readAloudButton.setAttribute('aria-pressed', 'true');
        stopAudioButton.disabled = false;
        audioStatus.textContent = 'Reading the instructions aloud.';
        speech.speak(narration);
      });

      stopAudioButton.addEventListener('click', () => {
        narration = null;
        speech?.cancel();
        resetNarration('Narration stopped.');
      });
    })();
  </script>
</body>
</html>
