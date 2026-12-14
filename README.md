# Si solo votara el grupo… Segunda vuelta presidencial de Chile 2025

Visualización interactiva de #MapasElectorales con estimaciones por grupo y región de la segunda vuelta del 14 de diciembre de 2025 entre José Antonio Kast y Jeannette Jara.

Autor. Vicente Inostroza (@vicenteinostroza en Instagram, @ViceInostroza en X).

## Advertencia

No se analizan personas. Los datos están agrupados por mesa y por local de votación, y las variables censales describen el entorno territorial de cada local. Las estimaciones provienen de inferencia ecológica y describen tendencias de grupos y territorios, no conductas individuales. El detalle está en `assets/MapasElectorales_2V2025_metodologia.pdf`.

## Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | Página interactiva (mapa por región, gráfico por región, tabla de grupos y metodología) |
| `data/datos.js` | Estimaciones, límites regionales y datos de contexto que usa la página |
| `data/estimaciones.csv` | Estimaciones por grupo y región, para reutilizar |
| `data/regiones.geojson` | Límites regionales simplificados de Chile continental |
| `assets/MapasElectorales_2V2025_estimaciones_por_grupo.xlsx` | Estimaciones, resumen nacional y matriz por región |
| `assets/MapasElectorales_2V2025_metodologia.pdf` | Metodología completa |
| `assets/logo_mapaselectorales.png` | Logo |
| `.nojekyll` | Indica a GitHub Pages que publique los archivos tal como están |

## Cómo publicarlo en GitHub Pages

1. Entra a GitHub y crea un repositorio nuevo con el botón **New**. Usa un nombre como `mapaselectorales-2v2025`, márcalo como **Public** y créalo sin README.
2. En el repositorio vacío, haz clic en **uploading an existing file**.
3. Descomprime el zip en tu computador y arrastra **todo el contenido de la carpeta** (no la carpeta misma) a la página de GitHub. Deben quedar `index.html`, `README.md`, `.nojekyll` y las carpetas `data` y `assets` en la raíz del repositorio. En macOS, el archivo `.nojekyll` está oculto. Muéstralo con Cmd + Shift + punto antes de arrastrar, o sáltatelo, porque la página funciona igual sin él.
4. Escribe un mensaje como "Publicación inicial" y presiona **Commit changes**.
5. Ve a **Settings**, luego **Pages**. En **Build and deployment**, elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**, y presiona **Save**.
6. Espera uno o dos minutos y recarga esa página. Aparecerá la dirección pública, con la forma `https://TU-USUARIO.github.io/mapaselectorales-2v2025/`.

### Alternativa con la terminal

```bash
cd mapaselectorales-2v2025
git init
git add .
git commit -m "Publicación inicial"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/mapaselectorales-2v2025.git
git push -u origin main
```

Luego activa GitHub Pages como en el paso 5.

## Probarlo antes de subirlo

Abre `index.html` con doble clic en tu navegador. La página carga D3 y la tipografía Fira Sans desde internet, así que necesita conexión.

## Fuentes

SERVEL, votos y descripción de votantes por mesa, segunda vuelta presidencial 2025. INE, Censo de Población y Vivienda 2024. Encuesta CEP N° 97 (octubre y noviembre de 2026). Límites regionales de la Biblioteca del Congreso Nacional.
