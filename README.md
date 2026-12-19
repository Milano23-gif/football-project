# football-project
Independent soccer articles, player profiles, and analysis.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Football Project</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #0b1018;
  color: #ffffff;
  line-height: 1.6;
}

header {
  background: #111925;
  border-bottom: 1px solid #293241;
  padding: 20px 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo {
  font-size: 23px;
  font-weight: 900;
  letter-spacing: -1px;
}

.logo span {
  color: #b9f542;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

nav a {
  color: #cbd5e1;
  text-decoration: none;
  font-size: 14px;
}

nav a:hover {
  color: #b9f542;
}

a:focus-visible {
  outline: 2px solid #b9f542;
  outline-offset: 5px;
}

.hero {
  padding: 90px 5%;
  background: linear-gradient(120deg, #172b26, #0b1018);
}

.tag {
  color: #b9f542;
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 2px;
}

h1 {
  font-size: clamp(38px, 7vw, 78px);
  line-height: 1.05;
  letter-spacing: -2px;
  max-width: 800px;
  margin: 20px 0;
}

.hero p {
  color: #b9c4d3;
  max-width: 580px;
}

.button {
  display: inline-block;
  background: #b9f542;
  color: #0b1018;
  padding: 13px 24px;
  border-radius: 6px;
  font-weight: bold;
  text-decoration: none;
  margin-top: 15px;
}

main {
  max-width: 1400px;
  margin: auto;
  padding: 40px 5%;
}

.articles {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr));
  gap: 22px;
}

article {
  background: #151e2b;
  border: 1px solid #293241;
  padding: 26px;
  border-radius: 12px;
  transition: border-color 0.2s;
}

article:hover {
  border-color: #b9f542;
}

article h3 {
  font-size: 23px;
  line-height: 1.3;
}

article p {
  color: #b9c4d3;
}

footer {
  padding: 35px 5%;
  border-top: 1px solid #293241;
  color: #a4afbd;
  font-size: 13px;
}

@media (max-width: 600px) {
  header {
    flex-direction: column;
    align-items: flex-start;
  }

  nav {
    gap: 15px;
  }

  .hero {
    padding: 60px 5%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">FOOTBALL<span>.</span>PROJECT</div>

  <nav aria-label="Main navigation">
    <a href="#home">Home</a>
    <a href="#stories">Stories</a>
    <a href="#players">Players</a>
    <a href="#about">About</a>
  </nav>
</header>

<section class="hero" id="home">
  <div class="tag">INDEPENDENT FOOTBALL MEDIA</div>

  <h1>Football beyond the headlines.</h1>

  <p>Discover overlooked talent, untold stories and a different perspective on football across North America, Central America and the Caribbean.</p>

  <a class="button" href="#stories">Explore stories</a>
</section>

<main id="stories">

  <h2>Upcoming stories</h2>

  <div class="articles">

    <article>
      <div class="tag">CENTRAL AMERICA</div>
      <h3>The next generation of Panamanian football</h3>
      <p>Exploring emerging talent and the future of the national game.</p>
    </article>

    <article id="players">
      <div class="tag">SCOUTING</div>
      <h3>Talent beyond the spotlight</h3>
      <p>Discovering players who deserve greater recognition.</p>
    </article>

    <article>
      <div class="tag">ANALYSIS</div>
      <h3>The business of regional football</h3>
      <p>Understanding the economics, development and culture behind the game.</p>
    </article>

  </div>

</main>

<footer id="about">
  <strong>FOOTBALL PROJECT</strong>
  <p>Independent football journalism and analysis.</p>
  <p>Not affiliated with any football federation.</p>
  <p>© 2026 Football Project</p>
</footer>

</body>
</html>
