# The-Worst-Website-2.0
/* Costco student website - shared styles for all three pages */
* { box-sizing: border-box; }

:root {
  --costco-blue: #005daa;
  --costco-red: #e31837;
  --ink: #172235;
  --white: #ffffff;
  --soft-blue: #eaf3fc;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  color: var(--ink);
  line-height: 1.6;
}

body.home { background: #edf5ff; }
body.about { background: #fff5f3; }
body.research { background: #f1f7f1; }

header {
  background: var(--costco-blue);
  color: white;
  padding: 22px 5%;
  text-align: center;
  border-bottom: 6px solid var(--costco-red);
}

.logo {
  margin: 0;
  font-size: clamp(2rem, 5vw, 3.4rem);
  font-weight: 900;
  letter-spacing: 2px;
}
.logo span { color: #ffdf35; }
.tagline { margin: 2px 0 0; }

nav {
  background: #073d78;
  display: flex;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  padding: 12px;
  position: sticky; /* POSITIONING: navigation sticks to the top while scrolling */
  top: 0;
  z-index: 10;
}

nav a {
  color: white;
  text-decoration: none;
  font-weight: bold;
  padding: 9px 17px;
  border-radius: 5px;
}
nav a:hover, nav a[aria-current="page"] {
  background: var(--costco-red);
}

main {
  width: min(1100px, 92%);
  margin: 28px auto;
}

.hero, .panel, .photo-card, .research-card {
  background: white;
  border: 2px solid #d4dfeb;
  border-radius: 12px;
  padding: 22px; /* BOX MODEL: padding is space inside the border */
  margin: 0 0 22px; /* BOX MODEL: margin is space outside the border */
  box-shadow: 0 4px 12px rgba(0,0,0,.07);
}

.hero { position: relative; overflow: hidden; }
.hero img { width: 100%; height: 330px; object-fit: cover; border-radius: 8px; }
.hero-label {
  position: absolute; /* POSITIONING: placed over the hero image */
  left: 38px;
  bottom: 42px;
  background: rgba(0, 53, 112, .9);
  color: white;
  padding: 12px 18px;
  border-radius: 7px;
}

h2 { color: var(--costco-blue); }
h3 { color: #b5122b; }
.callout {
  background: #fff3c4;
  border-left: 6px solid #e4b500;
  padding: 14px 18px;
  margin: 18px 0;
}
.inline-demo span {
  display: inline;
  background: #ffe0e5;
  padding: 4px;
  border: 1px solid #d51c3b;
}
.block-demo div {
  display: block;
  background: #dcecff;
  border: 1px solid #005daa;
  padding: 8px;
  margin: 7px 0;
}
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 18px;
}
.photo-card { margin: 0; padding: 12px; }
.photo-card img {
  width: 100%;
  height: 175px;
  object-fit: cover;
  border-radius: 7px;
  display: block;
}
.photo-card figcaption { padding-top: 8px; font-weight: bold; }
.two-col {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 18px;
}
.source-list li { margin-bottom: 10px; overflow-wrap: anywhere; }
a { color: #005daa; }
footer {
  background: #073d78;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 40px;
}
footer a { color: white; }
.small-note { font-size: .92rem; color: #46566b; }
.fixed-note {
  position: fixed; /* POSITIONING: stays in the same screen position */
  right: 12px;
  bottom: 12px;
  background: var(--costco-red);
  color: white;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: .82rem;
  z-index: 20;
}
@media (max-width: 600px) {
  nav { gap: 4px; }
  nav a { padding: 8px 10px; }
  .hero img { height: 230px; }
  .hero-label { left: 28px; bottom: 30px; }
}
