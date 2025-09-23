# livraria-online
Estrutura de arquivos
livraria-online/
├── index.html
├── style.css
└── livros/
     └── O_Relogio_do_Tempo.pdf

index.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Minha Livraria Online</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Bem-vindo à Minha Livraria</h1>
    </header>

    <main>
        <div class="livro">
            <h2>O Relógio do Tempo</h2>
            <a href="livros/O_Relogio_do_Tempo.pdf" target="_blank">📖 Ler PDF</a>
            <a href="livros/O_Relogio_do_Tempo.pdf" download>⬇️ Baixar PDF</a>
        </div>

        <!-- Adicione mais livros aqui -->
    </main>

    <footer>
        <p>© 2025 Minha Livraria Online</p>
    </footer>
</body>
</html>

style.css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f9;
    color: #333;
    margin: 0;
    padding: 0;
}

header, footer {
    background-color: #4a90e2;
    color: white;
    text-align: center;
    padding: 1em 0;
}

main {
    padding: 2em;
}

.livro {
    background-color: white;
    border: 1px solid #ccc;
    border-radius: 8px;
    padding: 1em;
    margin-bottom: 1em;
}

.livro h2 {
    margin-top: 0;
}

.livro a {
    display: inline-block;
    margin-top: 0.5em;
    margin-right: 1em;
    text-decoration: none;
    color: #4a90e2;
    font-weight: bold;
}
