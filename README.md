# 🎬 kVER España - Top 10 Streaming & Descubridor

**kVER España** es una aplicación web de página única (SPA) diseñada para ayudar a los usuarios a decidir qué ver en las principales plataformas de streaming disponibles en España. Utiliza la API de **The Movie Database (TMDB)** para mostrar tendencias en tiempo real, rankings por plataforma, búsquedas personalizadas y recomendaciones aleatorias.

---

## ✨ Características Principales

* **Estreno Destacado (Hero Section):** Muestra automáticamente la película número 1 en tendencias del día con su fondo en alta resolución y sinopsis.
* **Top 10 por Plataforma (España):** Filtra los contenidos más populares en **Netflix**, **Disney+**, **Prime Video** y **Max** configurados específicamente para la región `ES`.
* **Top Global:** Explora las 10 películas y 10 series más populares del día a nivel mundial.
* **Selector Interactivo (Películas / Series):** Navegación fluida mediante pestañas y un efecto *slider* horizontal para alternar entre películas y series sin recargar la página.
* **Buscador en Tiempo Real:** Encuentra rápidamente cualquier película o serie y accede directamente a su ficha oficial en TMDB al hacer clic en su tarjeta.
* **Modo "¡Sorpréndeme!":** Genera recomendaciones aleatorias de películas o series con un solo clic para esos momentos en los que no sabes qué elegir.
* **Diseño Responsivo:** Interfaz oscura moderna adaptable a dispositivos móviles, tablets y ordenadores de escritorio.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica de la aplicación.
* **CSS3:** Estilos personalizados con variables CSS, Flexbox, CSS Grid, animaciones y diseño responsivo (*Media Queries*).
* **JavaScript (Vanilla ES6+):** Lógica de navegación SPA, manipulación del DOM y consumo asíncrono (`fetch` / `async-await`) de APIs REST.
* **TMDB API:** Fuente de datos para metadatos, pósteres, rankings y disponibilidad por región.
* **Font Awesome 6.5:** Iconografía de la interfaz.

---

## 📂 Estructura del Proyecto

```text
├── index.html          # Estructura principal y vistas de la aplicación (Hero, Explorador, Random)
├── style.css           # Hoja de estilos, paleta de colores y diseño adaptable
├── script.js           # Lógica de negocio, navegación SPA y peticiones a la API de TMDB
├── config.js           # Archivo local con tu API Key (ignorado en Git)
├── config.example.js   # Plantilla de configuración para nuevos desarrolladores
├── .gitignore          # Exclusión de archivos sensibles (config.js)
└── README.md           # Documentación del proyecto
```

---

## 🚀 Instalación y Uso

Al tratarse de un proyecto desarrollado con tecnologías web estándar (*Vanilla*), no requiere instalación de dependencias ni compilación:

1. **Clona el repositorio** o descarga los archivos en tu equipo:
   ```bash
   git clone https://github.com/tu-usuario/kver-espana.git
   ```
2. **Configura tu API Key:**
   * Duplica el archivo `config.example.js` y renómbralo a `config.js`.
   * Abre `config.js` y reemplaza `'TU_API_KEY_DE_TMDB_AQUI'` por tu clave personal obtenida en [TMDB](https://www.themoviedb.org/):
   ```javascript
   const CONFIG = {
       API_KEY: 'TU_PROPIA_API_KEY_AQUI'
   };
   ```
   *(Nota: `config.js` está incluido en `.gitignore` para evitar que tu clave se suba públicamente a GitHub).*
3. **Ejecuta la aplicación:**
   Abre el archivo `index.html` directamente en tu navegador web favorito o utiliza una extensión como *Live Server* en Visual Studio Code.

---

## 🔮 Mejoras Futuras (Roadmap)

* [ ] Implementar la reproducción de tráileres mediante modal en los botones de la sección *Hero* (`#btn-trailer` y `#btn-info`).
* [ ] Conectar la lógica del formulario lateral de filtros avanzados (género y rango de años) en la vista **¡Sorpréndeme!**.
* [ ] Añadir autocompletado en tiempo real en la caja de sugerencias del buscador (`#search-suggestions`).
* [ ] Permitir búsqueda pulsando la tecla `Enter` además del botón de lupa.

---

## 📄 Créditos y Atribución

* Este producto utiliza la API de **TMDB**, pero no está avalado ni certificado por TMDB.
