# FWP - Document Authoring Tool

Herramienta de autoría de documentos técnicos/académicos basada en componentes con exportación PDF de alta fidelidad.

![FWP Screenshot](https://via.placeholder.com/800x400?text=FWP+Document+Editor)

## 🚀 Inicio Rápido

```bash
# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev

# Abrir http://localhost:5173
```

---

## 📖 Guía de Uso

### Panel Izquierdo: Estructura

El panel izquierdo muestra todos los componentes de tu documento en forma de árbol jerárquico.

**Añadir componentes:**
1. Clic en **"+ Añadir componente"** (botón inferior)
2. Selecciona el tipo:
   - **Texto** - Párrafo editable
   - **Título H1/H2** - Encabezados
   - **Lista** - Viñetas o numerada
   - **Tabla** - Filas y columnas editables
   - **Imagen** - URL externa
   - **Contenedor** - Agrupa otros componentes

**Eliminar componentes:**
- Hover sobre el elemento → clic en 🗑️

---

### Panel Central: Canvas WYSIWYG

El canvas muestra tu documento en formato A4 con edición en vivo.

**Edición de texto:**
- Haz clic en cualquier texto para editarlo directamente
- Los cambios se guardan automáticamente al salir del campo

**Reordenar componentes:**
- Arrastra el ícono ⋮⋮ (grip) a la izquierda de cada componente
- Suelta en la nueva posición

**Portada:**
- La portada aparece automáticamente al inicio
- Edita título, subtítulo, autor y fecha haciendo clic

---

### Panel Derecho: Estilos y Exportación

#### Presets de Estilos

Selecciona un preset para cambiar colores y tipografías:

| Preset | Descripción |
|--------|-------------|
| **Académico** | Fuentes serif, colores formales |
| **Moderno** | Sans-serif, gradientes vibrantes |
| **Minimalista** | Espacios amplios, negro/blanco |
| **Corporativo** | Azul profesional, acentos naranja |
| **Creativo** | Combinación serif/sans, colores vivos |

#### CSS Personalizado

Inyecta CSS directamente para personalizar estilos:

```css
/* Ejemplos de CSS personalizado */

/* Cambiar color de títulos */
.canvas-page h1 { color: #2563eb; }

/* Aumentar espaciado de párrafos */
.canvas-page p { line-height: 2; margin-bottom: 1.5rem; }

/* Bordes redondeados en tablas */
.canvas-page table { border-radius: 8px; overflow: hidden; }

/* Fondo de contenedor */
.canvas-page .container-section { 
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
}
```

#### Portada

- **Mostrar/Ocultar:** Toggle con el ícono 👁️
- **Editar campos:** Clic directo en el canvas

---

## 📥 Importar HTML

1. Clic en **"Abrir importador"**
2. Pega tu código HTML:

```html
<h1>Mi Documento</h1>
<p>Este es un párrafo de introducción.</p>
<ul>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
</ul>
<table>
  <tr><th>Columna A</th><th>Columna B</th></tr>
  <tr><td>Valor 1</td><td>Valor 2</td></tr>
</table>
<img src="https://ejemplo.com/imagen.jpg" alt="Descripción">
```

3. Opciones:
   - **"Importar contenido"** → Añade como secciones del documento
   - **"Como portada"** → Reemplaza la portada por defecto

**Tags soportados:**
- `<h1>` a `<h6>` → Componente Texto con nivel
- `<p>` → Componente Texto (párrafo)
- `<ul>`, `<ol>` → Componente Lista
- `<table>` → Componente Tabla
- `<img>` → Componente Imagen
- `<div>`, `<section>` → Contenedor

---

## 📤 Exportar PDF

1. Clic en **"Exportar PDF"** (botón gradiente)
2. El botón mostrará "Exportando..." durante el proceso
3. El PDF se descargará automáticamente

**Características del PDF:**
- Formato A4
- Incluye CSS del preset activo + CSS personalizado
- Alta resolución (2x DPI)
- Preserva estilos y layout

---

## 🎨 Crear Preset Personalizado

Edita `src/presets/presets.ts`:

```typescript
{
  id: 'mi-preset',
  name: 'Mi Preset',
  colors: {
    primary: '#1e40af',    // Títulos
    secondary: '#3b82f6',  // Subtítulos
    accent: '#f59e0b',     // Acentos
    text: '#1f2937',       // Texto base
    background: '#ffffff', // Fondo
  },
  fonts: {
    heading: 'Georgia, serif',
    body: 'Arial, sans-serif',
  },
  margins: {
    page: '25mm',
    section: '1.5rem',
  },
}
```

---

## 🔧 Estructura del Proyecto

```
src/
├── components/
│   ├── LeftPanel/       # Inspector de estructura
│   ├── CenterPanel/     # Canvas WYSIWYG
│   ├── RightPanel/      # Estilos y exportación
│   ├── CoverPage/       # Portada del documento
│   └── renderers/       # Renderizadores de componentes
├── store/
│   └── documentStore.ts # Estado Zustand
├── utils/
│   ├── htmlParser.ts    # Importador HTML
│   └── pdfExport.ts     # Exportador PDF
├── presets/
│   └── presets.ts       # Presets de estilos
└── types/
    └── index.ts         # Interfaces TypeScript
```

---

## 📦 Dependencias

| Paquete | Uso |
|---------|-----|
| React 18 | UI Framework |
| Zustand | Estado global persistente |
| Tailwind CSS | Estilos |
| @dnd-kit | Drag and Drop |
| html2pdf.js | Exportación PDF |
| Lucide React | Iconos |

---

## 🐛 Solución de Problemas

**El PDF no incluye mis estilos:**
- Verifica que el CSS use selectores con `.canvas-page`
- Ejemplo: `.canvas-page h1` en vez de solo `h1`

**Las imágenes no se exportan:**
- Usa URLs absolutas con HTTPS
- Las imágenes deben ser públicas (CORS)

**El documento está vacío:**
- Clic en "Añadir componente" para comenzar
- O importa HTML existente

---

## 📄 Licencia

MIT
