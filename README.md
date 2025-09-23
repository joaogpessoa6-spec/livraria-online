Estrutura de arquivos
livraria-online/
├── index.html
├── style.css
└── livros/
     └── Dracula.pdf

index.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Leitura do Livro: Drácula</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Drácula</h1>
    </header>

    <main>
        <div class="leitor-pdf">
            <!-- Visualizador de PDF -->
            <iframe src="livros/Dracula.pdf" width="100%" height="600px"></iframe>
        </div>

        <div class="acoes">
            <a href="livros/Dracula.pdf" download>⬇️ Baixar Livro</a>
        </div>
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

.leitor-pdf {
    border: 1px solid #ccc;
    border-radius: 8px;
    overflow: hidden;
    margin-bottom: 1em;
}

.acoes {
    text-align: center;
}

.acoes a {
    display: inline-block;
    padding: 0.5em 1em;
    text-decoration: none;
    color: white;
    background-color: #4a90e2;
    border-radius: 5px;
    font-weight: bold;
}
