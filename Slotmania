<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SlotMania - Gioca e Vinci Online</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
    * { margin:0; padding:0; box-sizing:border-box;}
    body { font-family:'Roboto', sans-serif; background:#f4f4f4; color:#333;}
    a { text-decoration:none; color:#ff4500;}
    header { background:#ff4500; color:white; padding:20px 0; text-align:center;}
    nav { background:#222; text-align:center; padding:10px 0;}
    nav a { color:white; margin:0 15px; font-weight:bold;}
    .hero { background:#ff6347; text-align:center; padding:80px 20px; color:white;}
    .hero h1 { font-size:3em; margin-bottom:20px; }
    .hero a { background:white; color:#ff4500; padding:15px 30px; border-radius:5px; font-weight:bold; transition:0.3s;}
    .hero a:hover { background:#fff2f0;}
    .section { padding:50px 20px; max-width:1200px; margin:0 auto;}
    .section h2 { text-align:center; margin-bottom:40px; color:#ff4500; }
    /* Slider */
    .slider { position:relative; overflow:hidden; width:100%; max-width:1000px; margin:0 auto;}
    .slides { display:flex; transition:transform 0.5s ease-in-out;}
    .slide { min-width:100%; box-sizing:border-box; padding:20px; text-align:center;}
    .slide img { width:100%; max-height:250px; object-fit:cover; border-radius:10px; margin-bottom:15px;}
    .slide h3 { margin-bottom:10px; color:#ff4500;}
    .slide a { display:inline-block; margin-top:10px; background:#ff4500; color:white; padding:10px 20px; border-radius:5px; transition:0.3s;}
    .slide a:hover { background:#ff6347;}
    .slider-buttons { position:absolute; top:50%; width:100%; display:flex; justify-content:space-between; transform:translateY(-50%);}
    .slider-buttons button { background:rgba(0,0,0,0.5); border:none; color:white; padding:10px; cursor:pointer; border-radius:50%; font-size:18px; transition:0.3s;}
    .slider-buttons button:hover { background:rgba(0,0,0,0.8);}
    /* Blog */
    .blog { display:flex; flex-wrap:wrap; gap:20px; justify-content:center;}
    .blog-card { background:white; border-radius:10px; width:300px; padding:20px; box-shadow:0 5px 15px rgba(0,0,0,0.1); transition:0.3s;}
    .blog-card:hover { transform:translateY(-5px);}
    footer { background:#222; color:white; text-align:center; padding:20px;}
    @media(max-width:768px) { .blog { flex-direction:column; align-items:center; } }
</style>
</head>
<body>

<header>
    <h1>SlotMania</h1>
    <p>Il portale delle migliori slot online e bonus esclusivi!</p>
</header>

<nav>
    <a href="#slider">Recensioni Slot</a>
    <a href="#bonus">Bonus & Promozioni</a>
    <a href="#blog">Blog</a>
</nav>

<section class="hero">
    <h1>Gioca alle Slot e Vinci!</h1>
    <a href="#slider">Scopri le Migliori Slot</a>
</section>

<section class="section" id="slider">
    <h2>Recensioni Slot</h2>
    <div class="slider">
        <div class="slides">
            <div class="slide">
                <img src="https://via.placeholder.com/800x250.png?text=Starburst" alt="Starburst">
                <h3>Starburst</h3>
                <p>Una slot coloratissima con vincite esplosive e bonus incredibili.</p>
                <a href="https://tuo-affiliate-link.com" target="_blank">Gioca Ora</a>
            </div>
            <div class="slide">
                <img src="https://via.placeholder.com/800x250.png?text=Gonzo's+Quest" alt="Gonzo's Quest">
                <h3>Gonzo's Quest</h3>
                <p>Avventura e moltiplicatori che ti faranno vincere grandi premi!</p>
                <a href="https://tuo-affiliate-link.com" target="_blank">Prova Ora</a>
            </div>
            <div class="slide">
                <img src="https://via.placeholder.com/800x250.png?text=Book+of+Ra" alt="Book of Ra">
                <h3>Book of Ra</h3>
                <p>Classico intramontabile con free spins e tesori nascosti.</p>
                <a href="https://tuo-affiliate-link.com" target="_blank">Gioca Ora</a>
            </div>
        </div>
        <div class="slider-buttons">
            <button id="prev">&#10094;</button>
            <button id="next">&#10095;</button>
        </div>
    </div>
</section>

<section class="section" id="bonus">
    <h2>Bonus & Promozioni</h2>
    <div class="blog">
        <div class="blog-card">
            <h3>Bonus di Benvenuto</h3>
            <p>Registrati ora e ricevi fino a 500€ di bonus sulle prime giocate!</p>
            <a href="https://tuo-affiliate-link.com" target="_blank">Ottieni il Bonus</a>
        </div>
        <div class="blog-card">
            <h3>Free Spins Settimanali</h3>
            <p>Gioca le tue slot preferite e accumula free spins ogni settimana.</p>
            <a href="https://tuo-affiliate-link.com" target="_blank">Scopri di più</a>
        </div>
    </div>
</section>

<section class="section" id="blog">
    <h2>Ultime News dal Mondo delle Slot</h2>
    <div class="blog">
        <div class="blog-card">
            <h3>Nuove Slot del 2025</h3>
            <p>Scopri le ultime novità e le slot più promettenti del 2025.</p>
            <a href="#">Leggi Articolo</a>
        </div>
        <div class="blog-card">
            <h3>Strategie per Vincere</h3>
            <p>Consigli pratici per aumentare le tue possibilità di vincita online.</p>
            <a href="#">Leggi Articolo</a>
        </div>
    </div>
</section>

<footer>
    <p>&copy; 2025 SlotMania - Tutti i diritti riservati</p>
</footer>

<script>
    const slides = document.querySelector('.slides');
    const slideCount = document.querySelectorAll('.slide').length;
    let index = 0;

    document.getElementById('next').addEventListener('click', () => {
        index = (index + 1) % slideCount;
        slides.style.transform = `translateX(-${index * 100}%)`;
    });

    document.getElementById('prev').addEventListener('click', () => {
        index = (index - 1 + slideCount) % slideCount;
        slides.style.transform = `translateX(-${index * 100}%)`;
    });

    // Slider automatico
    setInterval(() => {
        index = (index + 1) % slideCount;
        slides.style.transform = `translateX(-${index * 100}%)`;
    }, 5000);
</script>

</body>
</html>
