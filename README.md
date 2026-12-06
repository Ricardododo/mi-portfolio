# Mi Portfolio Personal

Página web personal de **Ricardo Hernández**, desarrollador backend Java junior. Portfolio profesional con diseño moderno, responsive, tema claro/oscuro y todo contenido en un único archivo `index.html` (sin dependencias de build).

**Secciones:** Inicio (hero), Sobre mí, Stack, Experiencia, Proyectos, Certificaciones y Contacto.

## 🚀 Características

- **Diseño responsivo**: se adapta a móviles, tablets y escritorio
- **Modo oscuro/claro**: botón "Tema" con preferencia guardada en `localStorage` y respeto a `prefers-color-scheme`
- **Hero con "respuesta HTTP"**: el perfil resumido en formato JSON de una API (`GET /ricardo-hernandez` → `200 OK`)
- **Navegación suave**: scroll con anclas entre secciones y cabecera fija
- **Botón copiar email**: copia el correo al portapapeles con feedback visual
- **Accesibilidad**: foco visible, etiquetas ARIA y `prefers-reduced-motion`
- **Sin dependencias**: CSS y JavaScript embebidos; solo se cargan tipografías de Google Fonts

## 🛠️ Tecnologías

- **HTML5** - Estructura semántica
- **CSS3** - Variables CSS, Grid, Flexbox, dark mode por media query
- **JavaScript** - Vanilla JS (sin frameworks ni librerías)

## 📁 Estructura

```
mi-portfolio/
├── index.html     # Página completa (HTML + CSS + JS)
├── .gitignore     # Archivos ignorados por Git
└── README.md      # Este archivo
```

## 🎨 Paleta de Colores

| Elemento | Claro | Oscuro |
|----------|-------|--------|
| Fondo | `#F5F6F8` | `#0D1017` |
| Superficie | `#FFFFFF` | `#151A23` |
| Texto | `#111827` | `#E8ECF3` |
| Acento | `#2457F5` | `#84A5FF` |
| Código (hero) | `#0F172A` | `#090C12` |

## 📋 Próximas Mejoras

- [ ] Añadir foto propia (de momento usa el avatar de GitHub)
- [ ] Subir CV en PDF y activar el enlace de descarga
- [ ] Añadir certificaciones en la sección habilitada
- [ ] Optimizar meta tags para SEO

## 📄 Licencia

MIT License - Ricardo Hernández

---

Desarrollado por Ricardo Hernández © 2026
