# TikTok Server

Servicio Node.js que ofrece una ruta de imagen de perfil. Incluye dos puntos de entrada independientes, `main.js` con Puppeteer y `scrapping.js` con Axios y Cheerio. Ambos usan el puerto 3000.

## Instalación

Necesitas Node.js con npm y, si usas `main.js`, un entorno compatible con el navegador de Puppeteer. Desde la raíz de un clon nuevo ejecuta lo siguiente.

```sh
npm ci
node --check main.js
node --check scrapping.js
```

La instalación de Puppeteer puede descargar un navegador. Si el entorno no permite esa descarga y solo vas a utilizar la variante sin navegador, usa `PUPPETEER_SKIP_DOWNLOAD=true npm ci`.

## Arranque

Ejecuta `node main.js` o `node scrapping.js`, uno por vez. No hay un script `npm start`. Para una prueba en un entorno local aislado solicita `http://localhost:3000/imagen/tu_perfil` sustituyendo el último segmento por un perfil público propio o autorizado.

Si el puerto está ocupado, detén la otra variante. Si falla la respuesta externa, revisa la disponibilidad del servicio y la compatibilidad del formato. La ruta depende de un tercero y una instalación correcta por sí sola no garantiza una imagen. No hace falta un archivo `.env` para arrancar.
