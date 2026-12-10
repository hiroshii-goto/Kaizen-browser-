
<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>KAIZEN’S WISHLIST GIFT| Temu Showcase</title>

<style>

* { box-sizing: border-box; }

body {
  margin: 0;
  background: #101b2c;
  color: #f4ead8;
  font-family: Georgia, serif;
  text-align: center;
}

header {
  padding: 28px 15px;
  background: linear-gradient(135deg,#101b2c,#183c65);
  border-bottom: 2px solid #c69b43;
}

.profile {
  width: 95px;
  height: 95px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #d6ad55;
  background: #243d58;
}

h1 {
  color: #e8c878;
  letter-spacing: 5px;
}

.subtitle {
  color: #c7b98e;
}

.upload {
  display: inline-block;
  margin-top: 10px;
  padding: 8px 13px;
  background: #c69b43;
  color: #101b2c;
  border-radius: 20px;
  cursor: pointer;
}

.upload input {
  display: none;
}

main {
  padding: 20px;
  max-width: 850px;
  margin: auto;
}

h2 {
  color: #e8c878;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
  gap: 18px;
}

.card {
  background: #192b43;
  border: 1px solid #98773c;
  border-radius: 14px;
  padding: 12px;
  text-align: left;
}

.card img {
  width: 100%;
  height: 190px;
  object-fit: cover;
  border-radius: 9px;
  background: #263b55;
}

.card h3 {
  color: #e8c878;
}

.price {
  color: #f0c96d;
  font-size: 23px;
  font-weight: bold;
}

footer {
  margin-top: 35px;
  padding: 22px;
  color: #c7b98e;
  border-top: 1px solid #98773c;
}

</style>
</head>

<body>

<header>

  <img id="pfp" class="profile"
  src="https://placehold.co/200x200/183c65/e8c878?text=K"
  alt="KAIZEN profile picture">

  <h1>🐉 KAIZEN’S</h1>

  <div class="subtitle">TEMU PRODUCT SHOWCASE</div>

  <label class="upload">
    Upload My PFP
    <input type="file" accept="image/*"
    onchange="changePFP(event)">
  </label>

</header>

<main>

  <h2>GIFTS THAT I REQUESTED: </h2>

  <p>This is the gifts that I wanted for Christmas exchange!.</p>

  <section class="products">

    <!-- PRODUCT 1 -->

    <article class="card">

      <img src="images/geto.jpg"
      alt="Suguru Geto Plushie">

      <h3>1. baby Suguru Geto Plushie</h3>

      <p>jujutsu kaisen character surprise for me heheh but he is cheap promise <3</p>

      <div class="price">₱300</div>

    </article>

    <!-- PRODUCT 2 -->

    <article class="card">

      <img src="images/snake.jpg"
      alt="Green Snake Plushie">

      <h3>2. My oc snake  Plushie</h3>

      <p>A therapist snake I loved especially good for my beloveds but I know is a bit weird just wished for it.</p>

      <div class="price">₱250</div>

    </article>

    <!-- PRODUCT 3 -->

    <article class="card">

      <img src="images/nezha.jpg"
      alt="Ne Zha 2 Collectible Cards">

      <h3>3. Ne Zha 2 Collectible Cards</h3>

      <p>Finally my favorite movie card they are from Kayou I KNOW IS EXPENSIVE but don’t worry is not a box version cuz if is..then bai hehehe.</p>

      <div class="price">₱180</div>

    </article>

  </section>

</main>

<footer>

  <h2>🐉 FINAL!!</h2>

  This is my wishlist gift however I promise is not gonna be expensive cuz if it is just change the different price unless is okay if is like same thing but has cheap money like example cards but they are expensive like 800 and change into 318 that’s how it works hope u understand!
  - KAIZEN 

  <p>TEMU IS THE ONLY SHOP APP I KNOW…</p>

</footer>

<script>

function changePFP(event) {

  const file = event.target.files[0];

  if (file) {

    document.getElementById("pfp").src =
      URL.createObjectURL(file);

  }

}

</script>

</body>
</html>
