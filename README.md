# Memorama de ética en las TIC

Aplicación estática servida por Node.js, preparada para desplegarse en Railway desde un repositorio de GitHub.

## Pantallas

- `/` abre el menú de memorama y casos con decisiones.
- `/original/` abre el memorama original.

## Despliegue

Railway detecta `package.json` y ejecuta `npm start`. El servidor usa el puerto indicado por `PORT` y escucha en `0.0.0.0`.
