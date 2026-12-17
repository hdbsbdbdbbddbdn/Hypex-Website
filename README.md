
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080817">
<meta name="description" content="Hypex – Dein Minecraft Launcher für PvP, Mods und Skins.">
<title>Hypex – Dein Spiel. Dein Hypex.</title>

<style>
:root {
  --bg: #080817;
  --panel: #111126;
  --purple: #8b2cff;
  --violet: #b35cff;
  --text: #f6f3ff;
  --muted: #c5bfd9;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background:
    radial-gradient(ellipse at 75% 22%, #35106b 0, transparent 35%),
    radial-gradient(ellipse at 15% 50%, #1d0c40 0, transparent 32%),
    var(--bg);
  color: var(--text);
  font-family: Inter, Arial, sans-serif;
}

a {
  color: inherit;
  text-decoration: none;
}

.wrap {
  width: min(1440px, 94%);
  margin: auto;
}

/* NAVIGATION */

header {
  min-height: 82px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 22px;
  border-bottom: 1px solid #ffffff12;
}

.brand {
  display: flex;
  align-items: center;
  gap: 13px;
  font-size: 28px;
  font-weight: 900;
  letter-spacing: 1px;
}

.brandmark {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  color: white;
  font-size: 28px;
  font-weight: 1000;
  font-style: italic;
  text-shadow: 0 0 18px #a34cff;
}

nav {
  display: flex;
  gap: 30px;
  color: #e5def5;
  font-weight: 650;
}

nav a:hover {
  color: #c18aff;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 14px 23px;
  border-radius: 15px;
  background: linear-gradient(110deg, #9b25ff, #6500ed);
  box-shadow: 0 0 24px #801bff75;
  border: 1px solid #b66cff;
  color: white;
  font-weight: 800;
  cursor: pointer;
}

.btn.secondary {
  background: #0d0d20;
  box-shadow: none;
  border: 1px solid #d6c9ef;
}

/* HERO */

.hero {
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  align-items: center;
  gap: 34px;
  padding: 46px 0 35px;
  min-height: 450px;
}

.hero h1 {
  font-size: clamp(46px, 5.2vw, 76px);
  line-height: .98;
  letter-spacing: -3px;
  margin: 0 0 22px;
}

.accent {
  color: #a64bff;
  text-shadow: 0 0 25px #872aff70;
}

.hero p {
  font-size: 19px;
  line-height: 1.5;
  color: #ddd6ed;
  max-width: 570px;
}

.actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  margin: 25px 0 17px;
}

.trust {
  font-size: 14px;
  color: #e4dff0;
}

.trust b {
  color: #bd75ff;
}

/* LAUNCHER PREVIEW */

.launcher {
  background: linear-gradient(145deg, #19172f, #090a19);
  border: 1px solid #8b35e9;
  border-radius: 18px;
  padding: 12px;
  box-shadow: 0 0 35px #7b1cff55;
}

.windowbar {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 5px 7px 13px;
  font-weight: 900;
}

.windowbar .brandmark {
  width: 30px;
  height: 28px;
  font-size: 22px;
}

.dots {
  margin-left: auto;
  color: #b8accb;
}

.app {
  display: grid;
  grid-template-columns: 145px 1fr;
  min-height: 270px;
  border: 1px solid #292544;
  border-radius: 12px;
  overflow: hidden;
  background: #0b0c1d;
}

.side {
  background: #101026;
  padding: 13px 9px;
  border-right: 1px solid #282342;
}

.side div {
  padding: 10px 9px;
  margin: 4px 0;
  border-radius: 8px;
  font-size: 12px;
  color: #d4cce5;
}

.side .selected {
  background: linear-gradient(90deg, #7521d8, #391080);
  color: white;
}

.mainapp {
  padding: 20px;
  background:
    radial-gradient(ellipse at 80% 10%, #4a1b77aa, transparent 45%),
    #0b0c1c;
}

.game {
  display: flex;
  gap: 15px;
  align-items: center;
}

.grass {
  width: 68px;
  height: 68px;
  border-radius: 9px;
  background: linear-gradient(#55bd39 0 28%, #80552d 29% 100%);
}

.game h3 {
  margin: 0 0 5px;
  font-size: 21px;
}

.game small {
  color: #c9c1d9;
}

.online {
  color: #55e58d;
}

.play {
  display: block;
  width: min(280px, 100%);
  margin: 18px auto;
  background: linear-gradient(90deg, #9a28ff, #6400e9);
  padding: 12px;
  border-radius: 13px;
  text-align: center;
  font-weight: 900;
  box-shadow: 0 0 22px #872aff77;
}

.tiles {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.tile {
  background: #17162e;
  border: 1px solid #30274c;
  border-radius: 10px;
  padding: 14px 8px;
  text-align: center;
  font-size: 12px;
  color: #e5def3;
}

.tile strong {
  display: block;
  color: #b875ff;
  font-size: 22px;
}

/* FEATURES */

.features {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 16px;
  padding: 8px 0 30px;
}

.feature {
  background: linear-gradient(145deg, #17152d, #0d0d20);
  border: 1px solid #56318b;
  border-radius: 14px;
  text-align: center;
  padding: 17px 10px;
}

.feature .ico {
  font-size: 29px;
  color: #b65cff;
  text-shadow: 0 0 15px #8e2dff;
}

.feature h3 {
  font-size: 16px;
  margin: 5px 0;
}

.feature p {
  font-size: 13px;
  color: #c9c1d9;
  margin: 0;
}

/* PREVIEW AND REVIEWS */

.lower {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
  padding: 0 0 40px;
}

.panel {
  background: linear-gradient(145deg, #15142c, #0d0d1d);
  border: 1px solid #7135ad;
  border-radius: 16px;
  padding: 22px;
  min-height: 225px;
}

.panel h2 {
  margin: 0 0 7px;
  font-size: 23px;
}

.panel p {
  color: #d0c8e0;
}

.mini-preview {
  margin: 15px auto 0;
  width: 85%;
  border: 1px solid #8843d7;
  border-radius: 12px;
  padding: 10px;
  background: #0a0a18;
  box-shadow: 0 0 24px #7020ba55;
}

.mini-screen {
  height: 105px;
  border-radius: 7px;
  background: linear-gradient(120deg, #17183d, #4b267a, #f3a45d);
  display: flex;
  align-items: end;
  padding: 13px;
  font-weight: 900;
}

.stars {
  font-size: 30px;
  letter-spacing: 7px;
  text-align: center;
  color: #aaa1bb;
  margin: 20px 0 8px;
}

.empty {
  text-align: center;
  font-weight: 800;
  font-size: 19px;
}

.sub {
  text-align: center;
  color: #c9c1d9;
  font-size: 14px;
}

/* INFORMATION */

.info {
  padding: 38px 0 48px;
}

.section-title {
  text-align: center;
  font-size: 34px;
  margin: 0 0 8px;
}

.section-sub {
  text-align: center;
  color: var(--muted);
  margin: 0 0 25px;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.info-card {
  background: #111126;
  border: 1px solid #38245e;
  border-radius: 14px;
  padding: 20px;
}

.info-card h3 {
  margin: 0 0 8px;
}

.info-card p {
  color: var(--muted);
  line-height: 1.5;
  margin: 0;
}

/* DOWNLOAD */

.download {
  padding: 40px 22px;
  text-align: center;
  background: radial-gradient(ellipse, #3b1269, #111126 70%);
  border: 1px solid #7938b7;
  border-radius: 18px;
  margin-bottom: 42px;
}

.download h2 {
  font-size: 32px;
  margin: 0 0 10px;
}

.download p {
  color: #d0c8e0;
}

/* FAQ */

.faq {
  max-width: 850px;
  margin: auto;
}

details {
  background: #121127;
  border: 1px solid #38265b;
  border-radius: 12px;
  padding: 16px 18px;
  margin: 10px 0;
}

summary {
  cursor: pointer;
  font-weight: 750;
}

details p {
  color: var(--muted);
  line-height: 1.5;
}

/* FOOTER */

footer {
  border-top: 1px solid #ffffff18;
  padding: 25px 0;
  color: #bdb4ce;
  font-size: 13px;
  display: flex;
  justify-content: space-between;
  gap: 15px;
  flex-wrap: wrap;
}

/* RESPONSIVE */

@media(max-width:900px) {
  nav {
    gap: 14px;
    font-size: 14px;
  }

  .hero {
    grid-template-columns: 1fr;
    padding-top: 35px;
  }

  .launcher {
    max-width: 720px;
    width: 100%;
    margin: auto;
  }

  .features {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media(max-width:600px) {
  header {
    padding: 16px 0;
    flex-wrap: wrap;
  }

  .brand {
    font-size: 23px;
  }

  nav {
    order: 3;
    width: 100%;
    overflow: auto;
    gap: 20px;
    font-size: 13px;
  }

  .hero h1 {
    font-size: 48px;
    letter-spacing: -2px;
  }

  .hero p {
    font-size: 16px;
  }

  .app {
    grid-template-columns: 100px 1fr;
  }

  .side div {
    font-size: 10px;
    padding: 8px 5px;
  }

  .mainapp {
    padding: 12px;
  }

  .game h3 {
    font-size: 16px;
  }

  .grass {
    width: 48px;
    height: 48px;
  }

  .tiles {
    gap: 5px;
  }

  .tile {
    padding: 9px 3px;
    font-size: 10px;
  }

  .features {
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }

  .lower {
    grid-template-columns: 1fr;
  }

  .feature-grid {
    grid-template-columns: 1fr;
  }

  .section-title {
    font-size: 28px;
  }
}
</style>
</head>

<body>
<div class="wrap">

<header>
  <a class="brand" href="#top">
    <span class="brandmark">H</span>
    <span>HYPEX</span>
  </a>

  <nav>
    <a href="#top">⌂ Startseite</a>
    <a href="#funktionen">ϟ Funktionen</a>
    <a href="#vorschau">▷ Vorschau</a>
    <a href="#bewertungen">☆ Bewertungen</a>
    <a href="#faq">? FAQ</a>
  </nav>

  <a class="btn" href="#download">⇩ Download</a>
</header>

<main id="top">

<section class="hero">
  <div>
    <h1>Dein Spiel.<br>Dein <span class="accent">Hypex.</span></h1>

    <p>
      Der Minecraft Launcher für Java Edition –
      mit PvP-Profilen, Mod-Verwaltung,
      Skin-Studio und deinem eigenen Look.
    </p>

    <div class="actions">
      <a class="btn" href="#download">⇩ Hypex herunterladen</a>
      <a class="btn secondary" href="#funktionen">▷ Funktionen entdecken</a>
    </div>

    <div class="trust">
      <b>◆</b> Kostenlos geplant · Für Minecraft Java · Regelmäßige Updates
    </div>
  </div>

  <div class="launcher">
    <div class="windowbar">
      <span class="brandmark">H</span>
      HYPEX
      <span class="dots">− □ ×</span>
    </div>

    <div class="app">
      <aside class="side">
        <div class="selected">⌂　Übersicht</div>
        <div>♙　Profile</div>
        <div>♧　Mods</div>
        <div>▣　Skin-Studio</div>
        <div>☆　Creator</div>
        <div>⚙　Einstellungen</div>
      </aside>

      <div class="mainapp">
        <div class="game">
          <div class="grass"></div>
          <div>
            <h3>Minecraft Java</h3>
            <small>
              Version: 1.21.x<br>
              <span class="online">●</span> Launcher-Vorschau
            </small>
          </div>
        </div>

        <div class="play">▶　SPIELEN</div>

        <div class="tiles">
          <div class="tile"><strong>✦</strong>Performance<br>Profile</div>
          <div class="tile"><strong>✿</strong>Mods<br>verwalten</div>
          <div class="tile"><strong>◉</strong>Dein Design<br>anpassen</div>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="features" id="funktionen">
  <article class="feature">
    <div class="ico">⚔</div>
    <h3>PvP-Profile</h3>
    <p>Für PvP und Lifesteal</p>
  </article>

  <article class="feature">
    <div class="ico">✿</div>
    <h3>Mod-Verwaltung</h3>
    <p>Mods einfach verwalten</p>
  </article>

  <article class="feature">
    <div class="ico">◉</div>
    <h3>Skin-Studio</h3>
    <p>Dein Skin, dein Style</p>
  </article>

  <article class="feature">
    <div class="ico">♛</div>
    <h3>Creator-Bereich</h3>
    <p>Eigene Inhalte entdecken</p>
  </article>

  <article class="feature">
    <div class="ico">✧</div>
    <h3>Eigener Look</h3>
    <p>Design und Themes</p>
  </article>

  <article class="feature">
    <div class="ico">⟳</div>
    <h3>Updates</h3>
    <p>Update-System geplant</p>
  </article>
</section>

<section class="lower" id="vorschau">
  <div class="panel">
    <h2>▷　Launcher Vorschau</h2>
    <p>So könnte Hypex von innen aussehen:</p>

    <div class="mini-preview">
      <div class="windowbar">
        <span class="brandmark">H</span>
        HYPEX
      </div>

      <div class="mini-screen">
        Dein Minecraft. Deine Einstellungen.
      </div>
    </div>
  </div>

  <div class="panel" id="bewertungen">
    <h2>☆　Bewertungen</h2>
    <p>Was unsere Community sagt:</p>

    <div class="stars">☆ ☆ ☆ ☆ ☆</div>

    <div class="empty">
      Noch keine verifizierten Bewertungen
    </div>

    <div class="sub">
      Bewertungen erscheinen hier, sobald Nutzer echte Rezensionen abgegeben haben.
    </div>
  </div>
</section>

<section class="info">
  <h2 class="section-title">Alles an einem Ort</h2>
  <p class="section-sub">
    Die geplanten Funktionen von Hypex im Überblick.
  </p>

  <div class="feature-grid">
    <article class="info-card">
      <h3>PvP-Profile</h3>
      <p>
        Lege verschiedene Profile für deine Spielweisen an
        und organisiere deine Einstellungen.
      </p>
    </article>

    <article class="info-card">
      <h3>Mods & Modrinth</h3>
      <p>
        Verwalte kompatible Mods, Ressourcenpakete
        und Shader an einem Ort.
      </p>
    </article>

    <article class="info-card">
      <h3>Skin-Studio</h3>
      <p>
        Sieh dir Skins an, importiere PNG-Dateien
        und bearbeite Pixel.
      </p>
    </article>

    <article class="info-card">
      <h3>Creator-Bereich</h3>
      <p>
        Entdecke Creator und ihre Codes.
        Verfügbarkeit hängt vom Online-Dienst ab.
      </p>
    </article>

    <article class="info-card">
      <h3>Eigene Designs</h3>
      <p>
        Personalisiere die Oberfläche mit Themes
        und passenden Farben.
      </p>
    </article>

    <article class="info-card">
      <h3>Updates</h3>
      <p>
        Automatische Updates sind geplant
        und müssen vor Veröffentlichung getestet werden.
      </p>
    </article>
  </div>
</section>

<section class="download" id="download">
  <h2>Bereit für Hypex?</h2>

  <p>
    Der Download wird hier verlinkt,
    sobald eine geprüfte öffentliche Windows-Version veröffentlicht ist.
  </p>

  <span class="btn" style="opacity:.65;cursor:default">
    Download folgt
  </span>

  <p style="font-size:12px;margin-top:14px">
    Minecraft Java Edition · Windows · Versions- und Systemanforderungen folgen
  </p>
</section>

<section class="info" id="faq">
  <h2 class="section-title">Häufige Fragen</h2>
  <p class="section-sub">Das Wichtigste zu Hypex.</p>

  <div class="faq">
    <details>
      <summary>Ist Hypex kostenlos?</summary>
      <p>
        Hypex ist als kostenloser Launcher geplant.
        Minecraft selbst muss separat erworben werden.
      </p>
    </details>

    <details>
      <summary>Welche Minecraft-Versionen werden unterstützt?</summary>
      <p>
        Die unterstützten Versionen werden mit dem ersten
        geprüften Release bekanntgegeben.
      </p>
    </details>

    <details>
      <summary>Kann ich meine Mods verwalten?</summary>
      <p>
        Die Mod-Verwaltung und Modrinth-Integration gehören
        zum geplanten Funktionsumfang. Prüfe vor dem Download
        die Release-Notizen.
      </p>
    </details>

    <details>
      <summary>Wie funktionieren automatische Updates?</summary>
      <p>
        Sie werden erst angeboten, wenn die Update-Veröffentlichung
        eingerichtet und erfolgreich getestet wurde.
      </p>
    </details>
  </div>
</section>

</main>

<footer>
  <span>© 2026 Hypex. Ein unabhängiges Community-Projekt.</span>
  <span>Hypex ist nicht mit Mojang oder Microsoft verbunden.</span>
</footer>

</div>
</body>
</html>
