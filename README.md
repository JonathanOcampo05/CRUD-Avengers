# CRUD-Avengers

Aplicación web tipo CRUD para administrar el roster de los Vengadores. Permite registrar, consultar, editar y eliminar héroes desde una interfaz moderna con tema oscuro, glassmorphism y animaciones sutiles.

---

## Descripción

**CRUD-Avengers** es una aplicación de página única (SPA) construida con HTML, Tailwind CSS (vía CDN) y JavaScript vanilla. Gestiona una entidad **Héroe** con cinco campos y persiste los datos en `localStorage` del navegador, lo que la hace 100% funcional sin necesidad de servidor ni base de datos externa.

La interfaz toma como inspiración estética la "Iniciativa Vengadores": fondos con gradientes animados (blobs), tarjetas tipo *glass*, tipografía display (`Space Grotesk`) y una paleta de rojo brasa, dorado y tinta oscura.

## Entidad y campos

Cada héroe registrado contiene **5 campos**:

| Campo | Tipo | Descripción |
|---|---|---|
| Nombre del héroe | Texto | Iron Man, Thor, Spider-Man... |
| Identidad real | Texto | Tony Stark, Steve Rogers... |
| Poder principal | Texto | Habilidad o equipamiento característico |
| Primera aparición | Número | Año de la primera aparición |
| Estado | Enum | Activo / Retirado / Caído en combate |

## Tecnologías utilizadas

- **HTML5** — estructura semántica
- **Tailwind CSS** (vía CDN `https://cdn.tailwindcss.com`) — utilidades de estilo + configuración inline con tema personalizado
- **JavaScript ES6+ (vanilla)** — lógica CRUD, manejo de estado y eventos
- **LocalStorage API** — persistencia local de los datos
- **Google Fonts** — `Space Grotesk` (display) e `Inter` (cuerpo)
- **SVG inline** — íconos vectoriales sin dependencias externas

## Funcionalidades

- ✅ **Crear** — Reclutar un nuevo héroe desde el formulario
- ✅ **Leer** — Visualizar el roster completo en tarjetas con avatar generado a partir del nombre
- ✅ **Actualizar** — Editar cualquier héroe existente (el formulario cambia a modo edición)
- ✅ **Eliminar** — Dar de baja con confirmación modal
- ✅ **Buscar** — Filtro en vivo por nombre, identidad o poder
- ✅ **Estadísticas** — Conteo dinámico de Total / Activos / Retirados / Caídos
- ✅ **Validación** — Campos requeridos, rango de año y selección obligatoria de estado
- ✅ **Persistencia** — Los datos sobreviven al recargar la página
- ✅ **Datos semilla** — En la primera visita carga 6 héroes de ejemplo
- ✅ **Notificaciones** — Toasts contextuales para cada acción (crear, editar, eliminar)
- ✅ **Responsive** — Funciona en móvil, tablet y desktop
- ✅ **Accesibilidad** — Labels, atributos ARIA, cierre de modal con tecla `Esc`

## Instrucciones para ejecutar el proyecto

Como toda la lógica vive en el cliente y Tailwind se carga vía CDN, **no necesitas instalar nada**.

### Opción A · Abrir directamente

1. Clona el repositorio:
   ```bash
   git clone https://github.com/JonathanOcampo05/CRUD-Avengers.git
   cd CRUD-Avengers
   ```
2. Abre `index.html` con doble clic, o arrástralo a tu navegador.

### Opción B · Servidor local (recomendado)

Si tienes Python o Node instalados:

```bash
# Con Python 3
python -m http.server 8000

# Con Node (npx)
npx serve .
```

Luego visita `http://localhost:8000` en tu navegador.

### Requisitos

- Cualquier navegador moderno (Chrome, Edge, Firefox, Safari)
- Conexión a internet (solo para cargar el CDN de Tailwind y Google Fonts la primera vez)

## Evidencias / Capturas de pantalla

> Las capturas se añadirán a la carpeta `screenshots/` después de la primera ejecución. Se sugiere capturar:
>
> - `screenshots/01-home.png` — Vista general con el roster cargado
> - `screenshots/02-form.png` — Formulario de reclutamiento
> - `screenshots/03-edit.png` — Formulario en modo edición
> - `screenshots/04-delete.png` — Modal de confirmación de eliminación
> - `screenshots/05-search.png` — Búsqueda filtrando héroes
> - `screenshots/06-mobile.png` — Vista responsive en móvil

```
![Vista principal](screenshots/01-home.png)
![Formulario](screenshots/02-form.png)
```

## Uso de Inteligencia Artificial

**Sí, este proyecto fue desarrollado con asistencia de IA.**

- **Modelo utilizado:** Claude (Anthropic) — Claude Opus 4.7 a través de Claude Code
- **Para qué se usó:**
  - Generación del esqueleto HTML con Tailwind CDN y configuración del tema
  - Diseño de la interfaz (glassmorphism, gradientes, animaciones de blobs)
  - Implementación de la lógica CRUD en JavaScript vanilla
  - Persistencia con `localStorage` y datos semilla
  - Sistema de toasts y modal de confirmación
  - Redacción de este README

**Lo que aporté yo:**
- Definición del concepto y entidad (Avengers)
- Decisiones de diseño y estilo (HTML + Tailwind CDN, evitando un look "geométrico básico")
- Configuración del repositorio remoto y publicación en GitHub
- Validación funcional en el navegador

---

## Autor

**Jonathan Ocampo** — Estudiante de Administración de Bases de Datos
GitHub: [@JonathanOcampo05](https://github.com/JonathanOcampo05)
