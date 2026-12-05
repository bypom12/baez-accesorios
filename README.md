# Báez Accesorios — Sistema Privado de Stock, Precios y Ganancias

Aplicación web con **pantalla de acceso protegido** (usuario y contraseña cifrada con SHA-256) y guardado automático en el navegador (`localStorage`).

## Cómo funciona la seguridad
1. Al abrir el enlace por primera vez, el sistema te pedirá crear tu **Usuario** y **Contraseña privada**.
2. Nadie podrá ver tus productos, costos, ventas ni ganancias sin iniciar sesión.
3. Si abrís la web desde otro celular o computadora, usá el botón **Guardar Respaldo** (`.json`) para llevar tus datos y credenciales al otro equipo.

## Cómo actualizar tu repositorio en GitHub desde VS Code
Reemplazá el archivo `index.html` dentro de tu carpeta `baez-accesorios` y ejecutá en la terminal de VS Code:
```bash
git add .
git commit -m "Agregando acceso privado con usuario y clave"
git push
```
