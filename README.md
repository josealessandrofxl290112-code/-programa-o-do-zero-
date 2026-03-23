# -programa-o-do-zero-
Mini site para aprender programação do zero 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Contato</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <div class="logo">🔥 DevTop</div>
  <nav>
    <a href="index.html">Home</a>
    <a href="sobre.html">Sobre</a>
    <a href="contato.html">Contato</a>
  </nav>
</header>

<form>
  <h2>Contato</h2>

  <input type="text" placeholder="Nome">
  <br>

  <input type="email" placeholder="Email">
  <br>

  <textarea placeholder="Mensagem"></textarea>
  <br>

  <button class="btn" type="button" onclick="enviar()">Enviar</button>
</form>

<footer>
  © 2026 - Contato 🔥
</footer>

<script src="script.js"></script>

</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Programação Zero</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🚀 Programação Zero</h1>
  <button onclick="mostrarLogin()">Entrar</button>
</header>

<section class="hero">
  <h2>Aprenda programação do zero</h2>
  <p>Python, desafios, projetos e suporte com IA</p>
  <button onclick="mostrarLogin()">Começar Agora</button>
</section>

<section class="cursos">
  <h2>O que você vai aprender</h2>
  <ul>
    <li>🐍 Python do zero</li>
    <li>🧠 Lógica de programação</li>
    <li>⚙️ Projetos práticos</li>
    <li>🎯 Desafios</li>
  </ul>
</section>

<!-- LOGIN -->
<div id="login" class="box hidden">
  <h2>Login</h2>
  <input id="email" placeholder="Email">
  <input id="senha" type="password" placeholder="Senha">
  <button onclick="entrar()">Entrar</button>
  <button onclick="mostrarCadastro()">Criar conta</button>
</div>

<!-- CADASTRO -->
<div id="cadastro" class="box hidden">
  <h2>Criar Conta</h2>
  <input id="cadEmail" placeholder="Email">
  <input id="cadSenha" type="password" placeholder="Senha">
  <button onclick="cadastrar()">Cadastrar</button>
</div>

<!-- APP -->
<div id="app" class="hidden">

<div class="dashboard">
  <h2>Pontos: <span id="pontos">0</span></h2>
  <h3>Nível: <span id="nivel">Iniciante</span></h3>
</div>

<div class="card">
  <h3>Aula 1</h3>
  <p>print("Olá mundo")</p>
  <button onclick="ganhar(10)">Concluir</button>
</div>

<div class="card">
  <h3>Desafio</h3>
  <input id="resposta" placeholder="Digite o código">
  <button onclick="verificar()">Verificar</button>
</div>

<div class="card">
  <h3>IA</h3>
  <input id="pergunta" placeholder="Pergunte algo">
  <button onclick="ia()">Perguntar</button>
  <p id="respostaIA"></p>
</div>

<button onclick="logout()">Sair</button>

</div>

<script src="script.js"></script>
</body>
</html>body{
  font-family: Arial;
  margin:0;
  background:#0f172a;
  color:white;
}

header{
  display:flex;
  justify-content:space-between;
  padding:15px;
  background:#020617;
}

.hero{
  text-align:center;
  padding:50px;
}

.hero button{
  padding:10px 20px;
  background:green;
  border:none;
  color:white;
}

.cursos{
  padding:20px;
}

.box{
  background:#020617;
  padding:20px;
  max-width:300px;
  margin:20px auto;
}

input{
  width:100%;
  padding:10px;
  margin:5px 0;
}

.card{
  background:#020617;
  margin:15px;
  padding:15px;
}

.dashboard{
  padding:20px;
}

.hidden{
  display:none;
}
