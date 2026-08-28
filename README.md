```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Korn Blog | Nu Metal e História</title>

<style>
* {
margin: 0;
padding: 0;
box-sizing: border-box;
}

body {
font-family: Arial, Helvetica, sans-serif;
background: #0b0b0b;
color: #eee;
line-height: 1.6; 
}

header {
background: #050505;
border-bottom: 2px solid #7b00ff;
padding: 25px 8%;
display: flex;
justify-content: space-between;
align-items: center;
}

.logo {
color: #b000ff;
font-size: 30px;
font-weight: bold;
letter-spacing: 4px;
}

nav a {
color: #fff;
text-decoration: none;
margin-left: 25px;
transition: 0.3s;
}

nav a:hover {
color: #b000ff;
}

.hero {
min-height: 500px;
display: flex;
align-items: center;
padding: 60px 8%;
background:
linear-gradient(rgba(0,0,0,.7), rgba(0,0,0,.85)),
url("https://images.unsplash.com/photo-1501386761578-eac5c94b800a&quot;)
center/cover;
}

.hero-content {
max-width: 700px;
}

.hero h1 {
font-size: 60px;
text-transform: uppercase;
margin-bottom: 20px;
color: #fff;
}

.hero span {
color: #b000ff;
}

.hero p {
font-size: 20px;
color: #ccc;
}

.container {
width: 84%;
max-width: 1200px;
margin: 60px auto;
}

.section-title {
font-size: 32px;
margin-bottom: 30px;
border-left: 5px solid #b000ff;
padding-left: 15px;
}

.posts {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 25px;
}

.card {
background: #151515;
border: 1px solid #292929;
transition: 0.3s;
}

.card:hover {
transform: translateY(-5px);
border-color: #b000ff;
}

.card img {
width: 100%;
height: 200px;
object-fit: cover;
}

.card-content {
padding: 20px;
}

.card h3 {
margin-bottom: 10px;
color: #b000ff;
}

.card a {
display: inline-block;
margin-top: 15px;
color: #fff;
text-decoration: none;
font-weight: bold;
}

.about {
background: #151515;
padding: 40px;
border-left: 4px solid #b000ff;
}

.members {
display: grid;
grid-template-columns: repeat(5, 1fr);
gap: 15px;
}

.member {
background: #151515;
padding: 25px 15px;
text-align: center;
}

.member h3 {
color: #b000ff;
margin-bottom: 5px;
}

footer {
background: #050505;
text-align: center;
padding: 30px;
margin-top: 80px;
border-top: 1px solid #292929;
color: #888;
}

@media (max-width: 900px) {
.posts {
grid-template-columns: 1fr 1fr;
}

.members {
grid-template-columns: repeat(2, 1fr);
}

.hero h1 {
font-size: 42px;
}
}

@media (max-width: 600px) {
header {
flex-direction: column;
gap: 20px;
}

nav a {
margin: 0 8px;
}

.posts,
.members {
grid-template-columns: 1fr;
}

.hero h1 {
font-size: 35px;
}
}
</style>
</head>

<body>

<!-- CABEÇALHO -->
<header>
<div class="logo">KORN</div>

<nav>
<a href="#inicio">Início</a>
<a href="#noticias">Notícias</a>
<a href="#discografia">Discografia</a>
<a href="#integrantes">Integrantes</a>
<a href="#sobre">Sobre</a>
</nav>
</header>

<!-- HERO -->
<section class="hero" id="inicio">
<div class="hero-content">
<h1>O universo do <span>Korn</span></h1>

<p>
História, álbuns, músicas, integrantes, shows
e tudo sobre uma das bandas mais importantes
do nu metal.
</p>
</div>
</section>

<!-- NOTÍCIAS -->
<main>

<section class="container" id="noticias">

<h2 class="section-title">Últimas Notícias</h2>

<div class="posts">

<article class="card">
<img src="https://images.unsplash.com/photo-1524368535928-5b5e00ddc76b&quot;
alt="Show de rock">

<div class="card-content">
<h3>Novidades sobre a banda</h3>

<p>
Confira as principais novidades,
apresentações e acontecimentos
relacionados ao Korn.
</p>

<a href="#">Leia mais →</a>
</div>
</article>

<article class="card">
<img src="https://images.unsplash.com/photo-1492684223066-81342ee5ff30&quot;
alt="Festival de música">

<div class="card-content">
<h3>Korn nos palcos</h3>

<p>
Informações sobre shows, festivais
e apresentações da banda pelo mundo.
</p>

<a href="#">Leia mais →</a>
</div>
</article>

<article class="card">
<img src="https://images.unsplash.com/photo-1516280440614-37939bbacd81&quot;
alt="Microfone em palco">

<div class="card-content">
<h3>Clássicos do Korn</h3>

<p>
Relembre músicas e momentos que
marcaram a carreira da banda.
</p>

<a href="#">Leia mais →</a>
</div>
</article>

</div>
</section>

<!-- SOBRE -->
<section class="container" id="sobre">

<h2 class="section-title">Sobre o Korn</h2>

<div class="about">
<p>
Formado na Califórnia no início dos anos 1990,
o Korn tornou-se um dos nomes fundamentais do
movimento nu metal. O blog reúne conteúdos sobre
a trajetória da banda, seus discos, músicas,
integrantes e legado.
</p>
</div>

</section>

<!-- DISCOGRAFIA -->
<section class="container" id="discografia">

<h2 class="section-title">Discografia</h2>

<div class="posts">

<article class="card">
<div class="card-content">
<h3>Korn</h3>
<p>Álbum de estreia lançado em 1994.</p>
<a href="#">Ver álbum →</a>
</div>
</article>

<article class="card">
<div class="card-content">
<h3>Life Is Peachy</h3>
<p>Segundo álbum de estúdio da banda.</p>
<a href="#">Ver álbum →</a>
</div>
</article>

<article class="card">
<div class="card-content">
<h3>Follow the Leader</h3>
<p>Um dos trabalhos mais marcantes da carreira.</p>
<a href="#">Ver álbum →</a>
</div>
</article>

</div>
</section>

<!-- INTEGRANTES -->
<section class="container" id="integrantes">

<h2 class="section-title">Integrantes</h2>

<div class="members">

<div class="member">
<h3>Jonathan Davis</h3>
<p>Vocal</p>
</div>

<div class="member">
<h3>James "Munky" Shaffer</h3>
<p>Guitarra</p>
</div>

<div class="member">
<h3>Brian "Head" Welch</h3>
<p>Guitarra</p>
</div>

<div class="member">
<h3>Reginald "Fieldy" Arvizu</h3>
<p>Baixo</p>
</div>

<div class="member">
<h3>Ray Luzier</h3>
<p>Bateria</p>
</div>

</div>

</section>

</main>

<!-- RODAPÉ -->
<footer>
<p>&copy; 2026 Korn Blog — Fan site não oficial.</p>
</footer>

</body>
</html>
```
