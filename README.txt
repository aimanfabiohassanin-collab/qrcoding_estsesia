ISTRUZIONI:

1. Carica il file index.html sul tuo hosting o servizio (es. GitHub Pages, Netlify).
2. Genera un QR Code in Excel con questa formula:
   =CONCAT("https://tuosito.com/index.html?valore=", ENCODEURL(A1))
   Dove A1 contiene la stringa da trasmettere.
3. Scannerizza il QR Code: la pagina mostrerà il valore passato come parametro.

Esempio URL:
https://tuosito.com/index.html?valore=ABC123
