<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MUNEWS by Zen</title>
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif;scroll-behavior:smooth}
    body{background:#09090d;color:white}
    header{background:linear-gradient(135deg,#d00000,#111);padding:25px;text-align:center}
    header img{width:90px;margin-bottom:10px}
    header h1{font-size:45px;letter-spacing:2px}
    header p{color:#eee;margin-top:8px}
    nav{background:#151515;display:flex;justify-content:center;gap:18px;padding:14px;position:sticky;top:0;z-index:99;flex-wrap:wrap}
    nav a{color:white;text-decoration:none;font-weight:bold}
    nav a:hover{color:#ff3333}
    .hero{padding:90px 20px;text-align:center;background:linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.95)),url('https://images.unsplash.com/photo-1579952363873-27f3bade9f55?auto=format&fit=crop&w=1600&q=80');background-size:cover;background-position:center}
    .hero h2{font-size:46px;color:#ff3333}
    .hero p{max-width:760px;margin:15px auto;color:#eee;line-height:1.6}
    .disclaimer{background:#111;padding:15px;text-align:center;color:#bbb;border-bottom:1px solid #222}
    section{padding:45px 8%;border-bottom:1px solid #222}
    h2{color:#ff3333;margin-bottom:18px;font-size:30px}
    .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:18px}
    .card{background:#16161d;padding:22px;border-radius:16px;box-shadow:0 0 15px #000;line-height:1.6}
    .card h3{color:#ff4444;margin-bottom:10px}
    .badge{display:inline-block;background:#d00000;padding:8px 13px;border-radius:20px;margin:5px}
    .news{background:#111;padding:18px;border-left:5px solid #d00000;border-radius:10px;margin-bottom:15px;line-height:1.6}
    button{background:#d00000;color:white;border:0;padding:12px 20px;border-radius:10px;font-weight:bold;cursor:pointer}
    button:hover{background:#ff2222}
    footer{text-align:center;padding:25px;background:#080808;color:#aaa;line-height:1.7}
    .lineup-box{text-align:center;background:#121218;padding:25px;border-radius:18px}
    .pitch{display:grid;gap:14px;margin-top:20px}
    .row{display:flex;justify-content:center;gap:12px;flex-wrap:wrap}
    .player{background:#d00000;padding:10px 14px;border-radius:20px;font-weight:bold}
    .small{color:#bbb;font-size:14px;margin-top:10px}
    .gallery img{width:100%;height:190px;object-fit:cover;border-radius:14px;margin-bottom:10px}
  </style>
</head>
<body>

<header>
  <img src="https://upload.wikimedia.org/wikipedia/en/7/7a/Manchester_United_FC_crest.svg" alt="Manchester United Logo">
  <h1>MUNEWS</h1>
  <p>By Zen — Media Independen Seputar Manchester United</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#lineup">Line Up</a>
  <a href="#profil">Profil</a>
  <a href="#sejarah">Sejarah</a>
  <a href="#trofi">Trofi</a>
  <a href="#pemain">Pemain</a>
  <a href="#legend">Legend</a>
  <a href="#galeri">Galeri</a>
  <a href="#berita">Berita</a>
  <a href="#kontak">Kontak</a>
</nav>

<div class="hero" id="home">
  <h2>Glory Glory Manchester United</h2>
  <p>
    Selamat datang di MUNEWS by Zen, media independen seputar Manchester United.
    Website ini berisi profil klub, line-up 2025/26, sejarah, trofi, pemain,
    legenda, mantan pemain, berita, galeri, dan update The Red Devils.
  </p>
  <button onclick="alert('Selamat datang di MUNEWS by Zen!')">Masuk MUNEWS</button>
</div>

<div class="disclaimer">
  MUNEWS by Zen adalah media independen dan bukan website resmi Manchester United Football Club.
</div>

<section id="lineup">
  <h2>Line Up Manchester United 2025/26</h2>
  <div class="lineup-box">
    <h3>Formasi Fanmade: 3-4-2-1</h3>
    <p class="small">Line-up prediksi berdasarkan skuad 2025/26.</p>

    <div class="pitch">
      <div class="row"><div class="player">Benjamin Šeško</div></div>
      <div class="row">
        <div class="player">Bruno Fernandes</div>
        <div class="player">Bryan Mbeumo</div>
      </div>
      <div class="row">
        <div class="player">Patrick Dorgu</div>
        <div class="player">Casemiro</div>
        <div class="player">Kobbie Mainoo</div>
        <div class="player">Diogo Dalot</div>
      </div>
      <div class="row">
        <div class="player">Lisandro Martínez</div>
        <div class="player">Matthijs de Ligt</div>
        <div class="player">Leny Yoro</div>
      </div>
      <div class="row"><div class="player">Senne Lammens</div></div>
    </div>
  </div>

  <br>

  <div class="cards">
    <div class="card">
      <h3>Cadangan</h3>
      <p>Altay Bayındır, Tom Heaton, Harry Maguire, Noussair Mazraoui, Luke Shaw, Manuel Ugarte, Mason Mount, Amad Diallo, Matheus Cunha, Joshua Zirkzee, Chido Obi.</p>
    </div>
    <div class="card">
      <h3>Pemain Pinjaman</h3>
      <p>Marcus Rashford, Jadon Sancho, Rasmus Højlund, Ethan Wheatley.</p>
    </div>
  </div>
</section>

<section id="profil">
  <h2>Profil Manchester United</h2>
  <div class="cards">
    <div class="card"><h3>Nama Klub</h3><p>Manchester United Football Club</p></div>
    <div class="card"><h3>Julukan</h3><p>The Red Devils</p></div>
    <div class="card"><h3>Berdiri</h3><p>1878</p></div>
    <div class="card"><h3>Stadion</h3><p>Old Trafford, Manchester, Inggris</p></div>
    <div class="card"><h3>Warna Klub</h3><p>Merah, putih, dan hitam</p></div>
    <div class="card"><h3>Rival Besar</h3><p>Liverpool, Manchester City, Leeds United, Arsenal</p></div>
  </div>
</section>

<section id="sejarah">
  <h2>Sejarah Singkat MU</h2>
  <p>
    Manchester United awalnya bernama Newton Heath sebelum berubah menjadi Manchester United.
    Klub ini dikenal sebagai salah satu klub terbesar di dunia, dengan sejarah panjang,
    tragedi Munich 1958, era Sir Matt Busby, era Sir Alex Ferguson, dan basis fans global.
  </p>
</section>

<section id="trofi">
  <h2>Prestasi Besar</h2>
  <div class="cards">
    <div class="card"><h3>20x</h3><p>Juara Liga Inggris</p></div>
    <div class="card"><h3>3x</h3><p>Liga Champions / European Cup</p></div>
    <div class="card"><h3>13x</h3><p>FA Cup</p></div>
    <div class="card"><h3>6x</h3><p>League Cup</p></div>
    <div class="card"><h3>1x</h3><p>FIFA Club World Cup</p></div>
    <div class="card"><h3>1x</h3><p>Europa League</p></div>
  </div>
</section>

<section id="pemain">
  <h2>Skuad 2025/26</h2>
  <span class="badge">Senne Lammens</span>
  <span class="badge">Altay Bayındır</span>
  <span class="badge">Tom Heaton</span>
  <span class="badge">Diogo Dalot</span>
  <span class="badge">Leny Yoro</span>
  <span class="badge">Matthijs de Ligt</span>
  <span class="badge">Lisandro Martínez</span>
  <span class="badge">Harry Maguire</span>
  <span class="badge">Luke Shaw</span>
  <span class="badge">Noussair Mazraoui</span>
  <span class="badge">Patrick Dorgu</span>
  <span class="badge">Casemiro</span>
  <span class="badge">Kobbie Mainoo</span>
  <span class="badge">Bruno Fernandes</span>
  <span class="badge">Mason Mount</span>
  <span class="badge">Manuel Ugarte</span>
  <span class="badge">Matheus Cunha</span>
  <span class="badge">Bryan Mbeumo</span>
  <span class="badge">Amad Diallo</span>
  <span class="badge">Joshua Zirkzee</span>
  <span class="badge">Benjamin Šeško</span>
  <span class="badge">Chido Obi</span>
</section>

<section id="legend">
  <h2>Legenda & Mantan Pemain Manchester United</h2>
  <p>Daftar pemain besar, ikonik, dan mantan pemain yang pernah membela MU.</p>
  <br>

  <div class="cards">
    <div class="card"><h3>Legenda Era Klasik</h3><p>Sir Bobby Charlton, George Best, Denis Law, Duncan Edwards, Nobby Stiles, Bill Foulkes, Roger Byrne, Harry Gregg, Jack Rowley, Johnny Carey.</p></div>
    <div class="card"><h3>Era 80-90an</h3><p>Bryan Robson, Mark Hughes, Steve Bruce, Gary Pallister, Paul Ince, Andrei Kanchelskis, Eric Cantona, Brian McClair, Norman Whiteside.</p></div>
    <div class="card"><h3>Class of '92</h3><p>Ryan Giggs, Paul Scholes, David Beckham, Gary Neville, Phil Neville, Nicky Butt.</p></div>
    <div class="card"><h3>Era Treble 1999</h3><p>Roy Keane, Peter Schmeichel, Ole Gunnar Solskjær, Dwight Yorke, Andy Cole, Teddy Sheringham, Jaap Stam, Denis Irwin, Ronny Johnsen, Jesper Blomqvist.</p></div>
    <div class="card"><h3>Era 2000an</h3><p>Ruud van Nistelrooy, Rio Ferdinand, Nemanja Vidić, Patrice Evra, Michael Carrick, Edwin van der Sar, Darren Fletcher, John O'Shea, Wes Brown.</p></div>
    <div class="card"><h3>Era Ronaldo & Rooney</h3><p>Cristiano Ronaldo, Wayne Rooney, Carlos Tevez, Nani, Park Ji-sung, Dimitar Berbatov, Antonio Valencia, Javier Hernández, Rafael, Fabio.</p></div>
    <div class="card"><h3>Mantan Pemain Modern</h3><p>Robin van Persie, Juan Mata, Ander Herrera, Zlatan Ibrahimović, Romelu Lukaku, David de Gea, Paul Pogba, Anthony Martial, Marcus Rashford, Jadon Sancho, Rasmus Højlund.</p></div>
    <div class="card"><h3>Pernah Bela MU Walau Sebentar</h3><p>Radamel Falcao, Ángel Di María, Alexis Sánchez, Bastian Schweinsteiger, Henrik Larsson, Michael Owen, Odion Ighalo, Wout Weghorst, Marcel Sabitzer, Sergio Reguilón, Sofyan Amrabat.</p></div>
    <div class="card"><h3>Kiper Terkenal</h3><p>Peter Schmeichel, Edwin van der Sar, David de Gea, Fabien Barthez, Tim Howard, Ben Foster, Dean Henderson.</p></div>
    <div class="card"><h3>Pemain Lain</h3><p>Daley Blind, Marouane Fellaini, Henrikh Mkhitaryan, Memphis Depay, Morgan Schneiderlin, Matteo Darmian, Chris Smalling, Phil Jones, Jesse Lingard, Scott McTominay, Fred.</p></div>
  </div>
</section>

<section id="galeri">
  <h2>Galeri MUNEWS</h2>
  <div class="cards gallery">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1579952363873-27f3bade9f55?auto=format&fit=crop&w=900&q=80" alt="Football Stadium">
      <h3>Matchday</h3>
      <p>Atmosfer pertandingan penuh semangat.</p>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1508098682722-e99c643e7f0b?auto=format&fit=crop&w=900&q=80" alt="Football">
      <h3>Football Vibes</h3>
      <p>Semangat sepak bola untuk para Red Devils.</p>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1518091043644-c1d4457512c6?auto=format&fit=crop&w=900&q=80" alt="Fans">
      <h3>Fans</h3>
      <p>Red Army selalu mendukung dari seluruh dunia.</p>
    </div>
  </div>
</section>

<section id="berita">
  <h2>Update MUNEWS</h2>

  <div class="news">
    <h3>Update Skuad</h3>
    <p>MU memiliki kombinasi pemain muda, pemain berpengalaman, dan pemain baru untuk musim 2025/26.</p>
  </div>

  <div class="news">
    <h3>Old Trafford</h3>
    <p>Old Trafford dikenal sebagai Theatre of Dreams dan menjadi rumah bersejarah Manchester United.</p>
  </div>

  <div class="news">
    <h3>Fanbase Global</h3>
    <p>Manchester United memiliki salah satu basis penggemar terbesar di dunia.</p>
  </div>
</section>

<section>
  <h2>Jadwal Pertandingan</h2>
  <div class="cards">
    <div class="card">
      <h3>Premier League</h3>
      <p>Tambahkan jadwal terbaru MU secara manual di bagian ini.</p>
    </div>
    <div class="card">
      <h3>FA Cup / Carabao Cup</h3>
      <p>Tambahkan lawan, tanggal, jam, dan skor setelah pertandingan selesai.</p>
    </div>
  </div>
</section>

<section id="kontak">
  <h2>Kontak MUNEWS</h2>
  <p>Admin: Zen</p>
  <p>WhatsApp: 083120237549</p>
  <br>
  <button onclick="window.location.href='https://wa.me/6283120237549'">Chat Admin</button>
</section>

<footer>
  <p>© 2026 MUNEWS by Zen. Media berita independen Manchester United.</p>
  <p>Manchester United adalah merek dagang pemilik resminya. Website ini bukan situs resmi klub.</p>
</footer>

</body>
</html>
