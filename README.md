# Camino Resonante — GitHub Pages

Este repositorio publica el build estático (dist/) de la aplicación local-first Camino Resonante.

URL: https://nico0797.github.io/camino-resonante-app/

Para actualizar:
1. En el proyecto fuente, ejecuta 
pm test, 
pm run build y 
pm run test:e2e.
2. Copia todo el contenido de dist/ a este repositorio (conserva .nojekyll).
3. Si cambió el shell, incrementa CACHE en public/sw.js antes de compilar.
4. Haz commit y push a main; GitHub Pages publicará automáticamente.

No hay backend ni datos de ejemplo: la app guarda la información en IndexedDB en cada dispositivo.
