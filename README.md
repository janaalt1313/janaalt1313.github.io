# janaalt1313.github.io
FKK3000 Adventskalender

[index.txt](https://github.com/user-attachments/files/35741457/index.txt)
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Adventskalender</title>

  <style>
    * {
      box-sizing: border-box;
    }

    html,
    body {
      margin: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: Arial, sans-serif;
      background: #222;
    }

    /* Das Kalenderbild füllt den Bildschirm */
    #kalender {
      position: fixed;
      inset: 0;
      background-image: url("bilder/kalender.jpg");
      background-size: cover;
      background-position: center;
      overflow: hidden;
    }

    /* Das Raster nimmt die verfügbare Bildschirmhöhe ein */
    #tuerchen {
      width: 100%;
      height: 100%;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      grid-template-rows: repeat(6, minmax(0, 1fr));
      gap: clamp(3px, 1vw, 8px);
      padding: clamp(8px, 3vh, 24px) clamp(8px, 3vw, 24px);
      align-items: center;
      justify-items: center;
    }

    .tuer {
      position: relative;
      width: auto;
      height: 72%;
      aspect-ratio: 4 / 3;
      min-width: 0;
      min-height: 0;
      padding: 0;
      border: 1px dashed rgba(255, 255, 255, 0.85);
      border-radius: 0;
      background: transparent;
      color: #ffb9e1;
      font-family: Arial, sans-serif;
      font-size: clamp(16px, 2.5vw, 32px);
      font-weight: 300;
      line-height: 1;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.35);
      cursor: pointer;
      overflow: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    /* Unterschiedliche Größen, ohne Drehung */
    .tuer:nth-child(5n + 1) {
      height: 88%;
    }

    .tuer:nth-child(5n + 2) {
      height: 62%;
    }

    .tuer:nth-child(5n + 3) {
      height: 76%;
    }

    .tuer:nth-child(5n + 4) {
      height: 68%;
    }

    .tuer:nth-child(5n) {
      height: 82%;
    }

    /* Türchen 24 ist in der Reihenfolge das 8. Türchen */
    #tuerchen .tuer:nth-child(8) {
      height: 110%;
      font-size: clamp(24px, 5vw, 48px);
      z-index: 2;
    }

    /* Das Foto bleibt im jeweiligen Türchen */
    .tuer img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    @media (max-width: 600px) {
      #tuerchen {
        padding: 8px;
        gap: 3px;
      }

      .tuer {
        font-size: clamp(14px, 4vw, 24px);
      }

      #tuerchen .tuer:nth-child(8) {
        font-size: clamp(20px, 6vw, 36px);
      }
    }
  </style>
</head>

<body>
  <main id="kalender">
    <div id="tuerchen" aria-label="Adventskalender"></div>
  </main>

  <script>
    const raster = document.querySelector("#tuerchen");

    // Gemischte Reihenfolge der Türchennummern
    const zahlen = [
      12, 3, 21, 7, 18, 1, 15, 24,
      5, 20, 9, 14, 2, 23, 11, 6,
      17, 4, 22, 10, 19, 8, 16, 13
    ];

    zahlen.forEach((nummer) => {
      const tuer = document.createElement("button");
      const datei = String(nummer).padStart(2, "0");

      tuer.type = "button";
      tuer.className = "tuer";
      tuer.textContent = nummer;
      tuer.setAttribute("aria-label", `Türchen ${nummer} öffnen`);

      tuer.addEventListener("click", () => {
        if (tuer.classList.contains("geoeffnet")) return;

        const foto = document.createElement("img");
        foto.src = `bilder/${datei}.jpg`;
        foto.alt = `Foto hinter Türchen ${nummer}`;

        tuer.textContent = "";
        tuer.appendChild(foto);
        tuer.classList.add("geoeffnet");
        tuer.setAttribute("aria-label", `Foto hinter Türchen ${nummer}`);
      });

      raster.appendChild(tuer);
    });
  </script>
</body>
</html>
