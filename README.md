# Divide la cuenta

App web para dividir la cuenta de un restaurante desde el celular.

1. Toma una foto de la factura, elige una imagen o escribe los ítems a mano.
2. Revisa los platos y los precios leídos. Si un plato se compartió, pon entre cuántas personas (si no lo cambias, cuenta como de una sola).
3. Elige entre cuántas cuentas se divide y cómo:
   - **Cada quien lo suyo:** cada cuenta marca sus platos, bebidas y postres. De lo compartido, cada quien paga solo su parte.
   - **Partes iguales:** el total se divide sin elegir platos.
   Si hay invitados, agrégalos y marca qué cuentas invitan a cada uno: lo suyo se divide entre esas cuentas.
4. Agrega la propina (porcentaje, valor fijo o ninguna).
5. Mira cuánto paga cada uno y copia el resumen.

## Cómo está hecha

La app está en `index.html`, sin instalación ni servidor; los demás archivos son el ícono y los datos para agregarla a la pantalla de inicio.

La foto se lee en el navegador con los modelos [PP-OCRv5 de PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) (licencia Apache 2.0) y [ONNX Runtime Web](https://onnxruntime.ai), así que no sale del dispositivo. La primera lectura descarga los modelos (unos 13 MB, más el motor) desde Hugging Face y jsDelivr; después quedan guardados.

La lectura automática puede equivocarse: revisa siempre los montos antes de pagar.

## Publicarla con GitHub Pages

En el repositorio: **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
