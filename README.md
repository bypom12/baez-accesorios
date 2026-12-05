# Báez Accesorios — Sistema Web de Stock, Precios y Ganancias

Aplicación web autónoma diseñada para **Báez Accesorios** (Paraguay) con guardado automático en el navegador (`localStorage`) y respaldo exportable en JSON y CSV.

## Cómo abrir en Visual Studio Code
1. Descomprimí la carpeta `baez-accesorios`.
2. Abrí **Visual Studio Code** -> `Archivo > Abrir carpeta...` y seleccioná `baez-accesorios`.
3. Hacé doble clic sobre `index.html` en tu explorador de archivos (o usá la extensión **Live Server** en VS Code) para ejecutarlo.

## Cómo subir a GitHub Pages
1. Creá un repositorio público llamado `baez-accesorios` en tu cuenta de GitHub.
2. En la terminal de VS Code (`Ctrl + Ñ`), ejecutá:
   ```bash
   git init
   git add .
   git commit -m "Sistema web Baez Accesorios"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/baez-accesorios.git
   git push -u origin main
   ```
3. Entrá en **Settings > Pages** en GitHub, seleccioná la rama `main` y carpeta `/ (root)`, y guardá.
