<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="La historia detrás de la canción How To Disappear Completely de Radiohead, inspirada en los sueños de Thom Yorke y su crisis tras OK Computer.">
    <title>Radiohead - How To Disappear Completely</title>
    <style>
        :root {
            --bg-color: #f4f4f9;
            --text-color: #333;
            --accent-color: #2c3e50;
            --white: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            background-color: var(--bg-color);
            margin: 0;
            padding: 0;
        }

        header {
            background-color: var(--accent-color);
            color: var(--white);
            padding: 2rem 1rem;
            text-align: center;
        }

        main {
            max-width: 800px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        section {
            background: var(--white);
            padding: 2rem;
            margin-bottom: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        h1, h2 {
            color: var(--accent-color);
        }

        p {
            margin-bottom: 1.5rem;
            text-align: justify;
        }

        .image-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .image-gallery figure {
            margin: 0;
        }

        .image-gallery img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 4px;
            transition: transform 0.3s ease;
        }

        .image-gallery img:hover {
            transform: scale(1.05);
        }

        figcaption {
            font-size: 0.9rem;
            color: #666;
            margin-top: 0.5rem;
            text-align: center;
        }

        .source-link {
            display: inline-block;
            margin-top: 1rem;
            color: #2980b9;
            text-decoration: none;
            font-weight: bold;
        }

        .source-link:hover {
            text-decoration: underline;
        }

        .contact-form {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .contact-form input, .contact-form textarea {
            padding: 0.8rem;
            border: 1px solid #ccc;
            border-radius: 4px;
            width: 100%;
            box-sizing: border-box;
        }

        .contact-form button {
            padding: 0.8rem;
            background-color: var(--accent-color);
            color: var(--white);
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1rem;
        }

        .contact-form button:hover {
            background-color: #34495e;
        }

        footer {
            text-align: center;
            padding: 2rem;
            font-size: 0.9rem;
            color: #777;
        }

        @media (max-width: 600px) {
            main {
                margin: 1rem auto;
            }
            section {
                padding: 1rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>How To Disappear Completely</h1>
        <p>La historia detrás de una obra maestra de Radiohead</p>
    </header>

    <main>
        <section id="historia">
            <h2>El Origen de la Canción</h2>
            <p>
                El proceso de creación de la canción llamada "How To Disappear Completely", de Radiohead fue mediante un momento bastante duro que sufrió la banda tras el agotamiento extremo de su cantante, Thom Yorke; tras la gira de su innovador álbum "OK Computer". La canción fue basada en un sueño que tuvo el cantante, en el cual flotaba alrededor de un río (Liffey, para ser específicos) en Irlanda, como si fuese un fantasma que desaparece de todo.
            </p>
            <p>
                Los episodios de ansiedad extrema sufridos por Yorke y la sensación persistente de desubicación lo llevó a replantearse su papel como músico, además de su relación con la fama y la realidad misma. Durante esta crisis, Yorke encontró un apoyo inesperado en Michael Stipe, el cual le dio una serie de palabras que, más tarde, terminarían siendo parte de la letra de la canción.
            </p>
            <p>
                Tras varios intentos de hacer algo nuevo para la banda, terminaron llegando al resultado final de la canción, la cual fue compuesta a través de varias grabaciones de maquetas antes de ser finalizada a principios de los 2000. La canción finalmente fue lanzada en el cuarto álbum de la banda, volviéndose en una de las canciones más reconocidas de ese álbum, si no es que la más; y ha aparecido en diversos medios posteriormente, incluyendo la reedición que recopila el álbum Kid A, y Amnesiac, siendo lanzado el 5 de noviembre de 2021.
            </p>
            <a href="https://www.radiohead.com/library/#kida/how-to-disappear-completely" class="source-link" target="_blank" rel="noopener">Ver fuente oficial en Radiohead Public Library</a>
        </section>

        <section id="galeria">
            <h2>Galería Visual</h2>
            <div class="image-gallery">
                <figure>
                    <img src="images/kid_a.jpg" alt="Portada del álbum Kid A de Radiohead, donde se incluyó la canción.">
                    <figcaption>Álbum Kid A (2000)</figcaption>
                </figure>
                <figure>
                    <img src="images/thom_yorke.jpg" alt="Thom Yorke, vocalista de Radiohead, interpretando la canción en vivo.">
                    <figcaption>Thom Yorke en vivo</figcaption>
                </figure>
                <figure>
                    <img src="images/river_liffey.jpg" alt="Vista del río Liffey en Dublín, Irlanda, lugar que inspiró el sueño de Thom Yorke.">
                    <figcaption>Río Liffey, Irlanda</figcaption>
                </figure>
            </div>
        </section>

        <section id="contacto">
            <h2>Contacto</h2>
            <p>Si tienes alguna duda o comentario sobre esta historia, puedes escribirnos aquí:</p>
            <form class="contact-form" onsubmit="return false;">
                <label for="nombre">Nombre:</label>
                <input type="text" id="nombre" name="nombre" placeholder="Tu nombre" required>
                
                <label for="email">Correo Electrónico:</label>
                <input type="email" id="email" name="email" placeholder="tu@email.com" required>
                
                <label for="mensaje">Mensaje:</label>
                <textarea id="mensaje" name="mensaje" rows="4" placeholder="Escribe tu mensaje aquí..." required></textarea>
                
                <button type="submit">Enviar Mensaje</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 - Página informativa sobre Radiohead</p>
    </footer>

</body>
</html>

