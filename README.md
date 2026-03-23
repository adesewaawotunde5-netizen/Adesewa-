<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About Me – Enitan Funmilayo Omolola</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    :root {
      --cream: #faf7f2;
      --warm-brown: #4a3728;
      --copper: #b07d4e;
      --gold: #c9a84c;
      --muted: #9a8878;
      --light-border: #e8ddd4;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--cream);
      font-family: 'DM Sans', sans-serif;
      color: var(--warm-brown);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem;
    }

    .card {
      max-width: 680px;
      width: 100%;
      background: #fff;
      border: 1px solid var(--light-border);
      border-radius: 2px;
      padding: 3.5rem 4rem;
      box-shadow: 0 4px 40px rgba(74, 55, 40, 0.07);
      animation: fadeUp 0.8s ease both;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .top-rule {
      width: 48px;
      height: 2px;
      background: var(--gold);
      margin-bottom: 2rem;
    }

    .label {
      font-family: 'DM Sans', sans-serif;
      font-size: 0.68rem;
      font-weight: 500;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--copper);
      margin-bottom: 0.75rem;
    }

    h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.6rem;
      font-weight: 300;
      line-height: 1.15;
      color: var(--warm-brown);
      margin-bottom: 2rem;
    }

    h1 em {
      font-style: italic;
      color: var(--copper);
    }

    .divider {
      width: 100%;
      height: 1px;
      background: var(--light-border);
      margin: 2rem 0;
    }

    p {
      font-size: 0.97rem;
      font-weight: 300;
      line-height: 1.85;
      color: #6b5748;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      margin-top: 2rem;
      padding: 0.5rem 1rem;
      border: 1px solid var(--light-border);
      border-radius: 2px;
      font-size: 0.72rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
    }

    .badge::before {
      content: '';
      display: block;
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--gold);
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="top-rule"></div>
    <p class="label">About Me</p>
    <h1>Enitan <em>Funmilayo</em><br>Omolola</h1>
    <div class="divider"></div>
    <p>
      Hello! I run this page to share helpful recommendations and reviews of products I love.
      I am passionate about providing accurate information to help people make informed purchasing
      decisions. This page represents my online presence as an Amazon Affiliate, showcasing my
      dedication to quality and trustworthy content.
    </p>
    <div class="badge">Amazon Affiliate · Trusted Reviews</div>
  </div>
</body>
</html>
