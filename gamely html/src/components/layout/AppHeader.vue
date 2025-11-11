<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>AppHeader</title>
  <style>
    body {
      margin: 0;
      background: #000;
      font-family: Arial, sans-serif;
    }

    .app-header {
      background-color: #111;
      padding: 15px 0;
      border-bottom: 1px solid #333;
    }

    .header-content {
      display: flex;
      align-items: center;
      justify-content: space-between;
      width: 90%;
      max-width: 1400px;
      margin: 0 auto;
    }

    .logo {
      font-size: 2em;
      font-weight: bold;
      color: #fff;
      letter-spacing: 2px;
    }

    .menu {
      color: #fff;
      cursor: pointer;
      font-weight: bold;
      margin-left: 30px;
    }

    .menu span {
      color: #aaa;
      font-size: 0.8em;
      margin-left: 5px;
    }

    .search-bar {
      display: flex;
      flex-grow: 1;
      margin: 0 40px;
      max-width: 600px;
    }

    .search-bar input {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 5px 0 0 5px;
      background-color: #222;
      color: #fff;
      outline: none;
    }

    .search-bar input::placeholder {
      color: #888;
    }

    .search-button {
      padding: 10px 15px;
      border: none;
      background-color: #8A2BE2;
      color: white;
      border-radius: 0 5px 5px 0;
      cursor: pointer;
      font-size: 1.2em;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .user-icon {
      font-size: 1.2em;
      background-color: #1f1f1f;
      border-radius: 50%;
      padding: 8px;
      width: 45px;
      height: 45px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      color: white;
    }
  </style>
</head>
<body>

  <header class="app-header">
    <div class="header-content">
      <div class="logo">GAMELY</div>
      <nav class="menu">
        Menu <span>v</span>
      </nav>

      <div class="search-bar">
        <input type="text" placeholder="pesquisar" />
        <button class="search-button">
          <span>&#128269;</span>
        </button>
      </div>

      <div class="user-icon">
        <span>&#128722;</span>
      </div>
    </div>
  </header>

</body>
</html>
