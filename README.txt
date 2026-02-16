INSTRUCCIONES PARA USAR EL PROYECTO

1. Instalar Node.js.
2. Abrir la carpeta del proyecto en VS Code.
3. Ejecutar:
   npm init -y
   npm install -D tailwindcss
   npx tailwindcss init
4. Reemplazar el tailwind.config.js generado por el que viene en esta carpeta.
5. Crear un archivo input.css con:
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
6. Compilar con:
   npx tailwindcss -i ./input.css -o ./dist/output.css --watch
7. Abrir index.html en el navegador.
