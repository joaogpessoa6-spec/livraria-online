<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Mini Livraria Online</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Mini Livraria Online</h1>
    </header>

    <main>
        <div class="livro">
            <h2>Drácula – Bram Stoker</h2>
            <iframe src="livros/Dracula.pdf" width="100%" height="400px"></iframe>
            <a href="livros/Dracula.pdf" download>⬇️ Baixar Livro</a>
        </div>

        <div class="livro">
            <h2>O Morro dos Ventos Uivantes – Emily Brontë</h2>
            <iframe src="livros/O_Morro_dos_Ventos_Uivantes.pdf" width="100%" height="400px"></iframe>
            <a href="livros/O_Morro_dos_Ventos_Uivantes.pdf" download>⬇️ Baixar Livro</a>
        </div>

        <div class="livro">
            <h2>Dom Quixote – Miguel de Cervantes</h2>
            <iframe src="livros/Dom_Quixote.pdf" width="100%" height="400px"></iframe>
            <a href="livros/Dom_Quixote.pdf" download>⬇️ Baixar Livro</a>
        </div>
    </main>

    <footer>
        <p>© 2025 Mini Livraria Online</p>
    </footer>
</body>
</html>
style.css
css
Copiar código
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
    margin-bottom: 2em;
}

.livro h2 {
    margin-top: 0;
}

.livro iframe {
    border: 1px solid #ccc;
    border-radius: 8px;
}

.livro a {
    display: inline-block;
    margin-top: 0.5em;
    text-decoration: none;
    color: white;
    background-color: #4a90e2;
    padding: 0.5em 1em;
    border-radius: 5px;
    font-weight: bold;
}
Como usar
Baixe PDFs dos livros em domínio público, como:

Drácula

O Morro dos Ventos Uivantes

Dom Quixote
