# Ciudad en Movimiento — Implementación y Despliegue UX/UI

Solución web responsive y accesible construida en **HTML5 semántico y CSS3 puro** (sin JavaScript), diseñada para acompañar a las personas durante las tres etapas de su trayecto (**Antes**, **Durante** y **Al llegar**).

## Perfiles atendidos
1. **Ruta Saludable (`ruta-saludable.html`):** Selección entre caminata o bicicleta, rutas verdes, sombra, hidratación y métricas de actividad.
2. **Salida del Trabajo (`salida-trabajo.html`):** Escaneo rápido en menos de 5 segundos, accesos directos a destinos frecuentes, ETA y desvío ante congestión.
3. **Personas Mayores (`personas-mayores.html`):** Cumplimiento WCAG AAA, tipografía ampliada (~19 px), botones de 56 px (Ley de Fitts), veredas planas con bancas y botón de ayuda visible.

## Sistema visual (Regla 60-30-10)
- **60 % Blanco (`#ffffff`):** Fondos y aire visual para reducir fatiga cognitiva.
- **30 % Gris (`#f3f4f6` a `#111827`):** Contenedores, tarjetas, bordes, encabezados y texto de alto contraste.
- **10 % Verde (`#15803d` / `#14532d`):** Acciones primarias, pestañas activas, indicadores de progreso y foco de teclado.

## Estructura del proyecto
```text
├── index.html
├── ruta-saludable.html
├── salida-trabajo.html
├── personas-mayores.html
├── README.md
├── css/
│   ├── tokens.css
│   └── styles.css
└── assets/
    └── img/
        ├── hero-ciudad.svg
        ├── mapa-ruta-saludable.svg
        ├── mapa-salida-trabajo.svg
        └── mapa-personas-mayores.svg
```

## Despliegue en GitHub Pages
1. Subir todos los archivos y carpetas (`css/`, `assets/`) a la raíz de un repositorio público en GitHub.
2. Ir a **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
3. Publicación activa en: `https://TU-USUARIO.github.io/TU-REPOSITORIO/`
