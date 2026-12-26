# Divide la cuenta

App web para dividir la cuenta de un restaurante desde el celular.

1. Toma una foto de la factura, elige una imagen o escribe los ítems a mano.
2. Revisa los platos y los precios leídos.
3. Elige entre cuántas cuentas se divide y cómo:
   - **Cada quien lo suyo:** cada cuenta marca sus platos, bebidas y postres. Lo que marcan varios se divide entre ellos.
   - **Partes iguales:** el total se divide sin elegir platos.
4. Agrega la propina (porcentaje, valor fijo o ninguna).
5. Mira cuánto paga cada uno y copia el resumen.

## Cómo está hecha

Todo está en `index.html`, sin instalación ni servidor. La foto se lee en el navegador con [Tesseract.js](https://github.com/naptha/tesseract.js), así que no sale del dispositivo. La primera lectura descarga el lector y necesita conexión.

La lectura automática puede equivocarse: revisa siempre los montos antes de pagar.

## Publicarla con GitHub Pages

En el repositorio: **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
