# web
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Olive &amp; Thyme — Food Portfolio</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <header class="site-header">
    <a class="logo" href="#">Olive <span>&amp;</span> Thyme</a>
    <nav aria-label="Main navigation">
      <a href="#about">About</a>
      <a href="#dishes">Dishes</a>
      <a href="#forum">Food forum</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-copy">
        <p class="eyebrow">A little love, served fresh</p>
        <h1>Good food brings<br>us <em>together.</em></h1>
        <p>
          Recipes, kitchen experiments, and delicious conversations
          from my home kitchen.
        </p>
        <a class="button" href="#dishes">Explore my dishes</a>
      </div>

      <div class="hero-image" role="img" aria-label="Fresh vegetables and a bowl of pasta">
        <span class="image-note">Fresh from the kitchen</span>
      </div>
    </section>

    <section class="about section" id="about">
      <p class="eyebrow">A seat at my table</p>
      <h2>Hi, I’m Alberto.</h2>
      <p class="section-intro">
        I’m a home cook who believes the best meals are simple, seasonal,
        and shared. This is where I collect favorite recipes and learn
        from fellow food lovers.
      </p>
    </section>

    <section class="dishes section" id="dishes">
      <div class="section-heading">
        <div>
          <p class="eyebrow">From my recipe notebook</p>
          <h2>Favorite dishes</h2>
        </div>
        <a class="text-link" href="#forum">Join the conversation →</a>
      </div>

      <div class="dish-grid">
        <article class="dish-card">
          <div class="dish-image pasta" role="img" aria-label="Tomato pasta"></div>
          <div class="dish-info">
            <p class="dish-type">WEEKDAY FAVORITE</p>
            <h3>Roasted Tomato Pasta</h3>
            <p>Sweet roasted tomatoes, garlic, basil, and a little parmesan.</p>
          </div>
        </article>

        <article class="dish-card">
          <div class="dish-image salad" role="img" aria-label="Colorful green salad"></div>
          <div class="dish-info">
            <p class="dish-type">FRESH &amp; SIMPLE</p>
            <h3>Garden Crunch Salad</h3>
            <p>Crisp greens, seasonal vegetables, and bright lemon dressing.</p>
          </div>
        </article>

        <article class="dish-card">
          <div class="dish-image pancakes" role="img" aria-label="Pancakes with berries"></div>
          <div class="dish-info">
            <p class="dish-type">SLOW MORNING</p>
            <h3>Berry Breakfast Stack</h3>
            <p>Fluffy pancakes topped with berries and a drizzle of honey.</p>
          </div>
        </article>
      </div>
    </section>

    <section class="forum section" id="forum">
      <div class="forum-heading">
        <p class="eyebrow">Pull up a chair</p>
        <h2>The Food Forum</h2>
        <p>Ask a cooking question, share a tip, or help someone out.</p>
      </div>

      <div class="forum-layout">
        <form class="question-form" action="#" method="post">
          <h3>Ask the community</h3>

          <label for="name">Your name</label>
          <input id="name" name="name" type="text" placeholder="e.g. Alberto" required>

          <label for="question">Your question</label>
          <textarea id="question" name="question" rows="4"
            placeholder="What would you like to know?" required></textarea>

          <button class="button" type="submit">Post a question</button>
          <p class="form-note">Demo form — connect it to a backend to save posts.</p>
        </form>

        <div class="questions">
          <h3>Community questions</h3>

          <article class="question-card">
            <span class="question-icon">Q</span>
            <div>
              <h4>How do I keep basil fresh?</h4>
              <p>Asked by Morgan · Kitchen tips</p>
              <a href="#reply">Read 4 replies →</a>
            </div>
          </article>

          <article class="question-card">
            <span class="question-icon">Q</span>
            <div>
              <h4>What’s your favorite easy lunch?</h4>
              <p>Asked by Alex · Meal ideas</p>
              <a href="#reply">Read 7 replies →</a>
            </div>
          </article>

          <article class="question-card">
            <span class="question-icon">Q</span>
            <div>
              <h4>Can I make pasta dough without eggs?</h4>
              <p>Asked by Sam · Recipe help</p>
              <a href="#reply">Read 2 replies →</a>
            </div>
          </article>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <a class="logo" href="#">Olive <span>&amp;</span> Thyme</a>
    <p>Made with care and a pinch of salt.</p>
  </footer>
</body>
</html>
