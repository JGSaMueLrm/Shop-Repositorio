# 🎨 Artesanías Senati - E-Commerce Premium

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![React](https://img.shields.io/badge/React-19.2.0-61dafb.svg)
![Vite](https://img.shields.io/badge/Vite-7.2.4-646cff.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**Plataforma de e-commerce premium especializada en artesanías peruanas auténticas**

[Demo](#) • [Características](#características) • [Instalación](#instalación) • [Documentación](#documentación)

</div>

---

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Uso](#uso)
- [Módulos Principales](#módulos-principales)
- [Persistencia de Datos](#persistencia-de-datos)
- [Diseño y UI/UX](#diseño-y-uiux)
- [Scripts Disponibles](#scripts-disponibles)
- [Contribución](#contribución)
- [Licencia](#licencia)

---

## 🎯 Descripción

**Artesanías Senati** es una aplicación web de una sola página (SPA) desarrollada con React y Vite, diseñada para ofrecer una experiencia de compra premium de artesanías peruanas. La plataforma combina funcionalidad robusta con un diseño visual impactante, utilizando efectos de glassmorphism, animaciones fluidas y una paleta de colores elegante.

El proyecto está optimizado para ser una solución lista para producción, con gestión completa de productos, carrito de compras persistente, formularios de contacto validados y un sistema de gestión de personal.

---

## ✨ Características

### 🛍️ E-Commerce Completo
- ✅ **Catálogo de Productos**: Visualización de artesanías con imágenes, descripciones y precios
- ✅ **Búsqueda y Filtros**: Sistema de filtrado por categoría, precio y búsqueda por texto
- ✅ **Carrito de Compras**: Gestión completa con persistencia en `localStorage`
- ✅ **Gestión de Productos**: CRUD completo para agregar nuevos productos dinámicamente
- ✅ **Cálculo Automático**: Subtotales, totales y contador de items en tiempo real

### 🎨 Diseño Premium
- ✅ **Glassmorphism UI**: Efectos de vidrio esmerilado en tarjetas y componentes
- ✅ **Animaciones Fluidas**: Transiciones suaves y efectos de entrada/salida
- ✅ **Parallax Background**: Fondo con efecto de profundidad en la página principal
- ✅ **Tipografía Elegante**: Combinación de fuentes Outfit y Playfair Display
- ✅ **Responsive Design**: Adaptación perfecta a móviles, tablets y escritorio

### 📱 Módulos Funcionales
- ✅ **Home/Landing Page**: Página de inicio inmersiva con hero section y categorías destacadas
- ✅ **Catálogo de Productos**: Grid de productos con tarjetas interactivas
- ✅ **Carrito de Compras**: Gestión de items, cantidades y resumen de compra
- ✅ **Contacto**: Formulario validado con Formik y Yup
- ✅ **Gestión de Personal**: Sistema de registro de empleados con estadísticas

### 🔒 Persistencia de Datos
- ✅ **LocalStorage**: Datos del carrito y personal guardados automáticamente
- ✅ **Estado Sincronizado**: Actualización en tiempo real entre componentes
- ✅ **Recuperación Automática**: Los datos persisten entre sesiones del navegador

---

## 🛠️ Tecnologías

### Core
- **React** `19.2.0` - Biblioteca de interfaz de usuario
- **Vite** `7.2.4` - Build tool y dev server ultrarrápido
- **React Router DOM** `7.1.1` - Enrutamiento SPA

### UI/UX
- **Material Design Lite** `1.3.0` - Framework de componentes UI
- **Material Icons** - Iconografía de Google
- **Google Fonts** - Tipografías Outfit y Playfair Display
- **CSS3** - Animaciones, glassmorphism y efectos avanzados

### Formularios y Validación
- **Formik** `2.4.6` - Gestión de formularios
- **Yup** `1.6.1` - Validación de esquemas

### Desarrollo
- **ESLint** - Linting de código
- **Vite Plugin React** - Soporte para React en Vite

---

## 📁 Estructura del Proyecto

```
shop-senati/
├── public/                      # Archivos estáticos
├── src/
│   ├── context/
│   │   └── CartContext.jsx      # Context API para el carrito
│   ├── data/
│   │   └── products.js          # Datos de productos (artesanías)
│   ├── pages/
│   │   ├── home.jsx             # Página de inicio/landing
│   │   ├── product.jsx          # Catálogo de productos
│   │   ├── cart.jsx             # Carrito de compras
│   │   ├── contact.jsx          # Formulario de contacto
│   │   ├── personal.jsx         # Gestión de personal
│   │   └── nav.jsx              # Navegación y layout
│   ├── App.jsx                  # Componente raíz con rutas
│   ├── App.css                  # Estilos globales y animaciones
│   ├── main.jsx                 # Punto de entrada
│   └── index.css                # Estilos base
├── index.html                   # HTML principal
├── package.json                 # Dependencias y scripts
├── vite.config.js               # Configuración de Vite
└── README.md                    # Este archivo
```

---

## 🚀 Instalación

### Prerrequisitos
- **Node.js** >= 18.0.0
- **npm** >= 9.0.0 o **yarn** >= 1.22.0

### Pasos

1. **Clonar el repositorio**
```bash
git clone https://github.com/tu-usuario/shop-senati.git
cd shop-senati
```

2. **Instalar dependencias**
```bash
npm install
# o
yarn install
```

3. **Iniciar el servidor de desarrollo**
```bash
npm run dev
# o
yarn dev
```

4. **Abrir en el navegador**
```
http://localhost:5173
```

---

## 💻 Uso

### Desarrollo
```bash
npm run dev
```
Inicia el servidor de desarrollo con hot-reload en `http://localhost:5173`

### Producción
```bash
npm run build
```
Genera la versión optimizada para producción en la carpeta `dist/`

### Preview de Producción
```bash
npm run preview
```
Previsualiza la build de producción localmente

### Linting
```bash
npm run lint
```
Ejecuta ESLint para verificar la calidad del código

---

## 📦 Módulos Principales

### 🏠 Home (Landing Page)
**Archivo**: `src/pages/home.jsx`

Página de inicio con:
- Hero section con fondo parallax
- Categorías destacadas con tarjetas interactivas
- Sección de propuesta de valor
- Newsletter y CTA

**Características**:
- Animaciones de entrada escalonadas
- Efectos hover en categorías
- Diseño completamente responsive

---

### 🛍️ Catálogo de Productos
**Archivo**: `src/pages/product.jsx`

Sistema completo de gestión de productos:

**Funcionalidades**:
- ✅ Listado de productos en grid responsive
- ✅ Búsqueda en tiempo real por nombre/descripción
- ✅ Filtros por categoría y rango de precio
- ✅ Formulario para agregar nuevos productos
- ✅ Validación completa con Formik + Yup
- ✅ Botón "Agregar al Carrito" con feedback visual

**Categorías Disponibles**:
- Textiles
- Cerámica
- Joyería
- Tallados
- Decoración
- Accesorios

---

### 🛒 Carrito de Compras
**Archivo**: `src/pages/cart.jsx`

Gestión completa del carrito:

**Funcionalidades**:
- ✅ Visualización de items con imagen y detalles
- ✅ Incrementar/decrementar cantidades
- ✅ Eliminar items individuales
- ✅ Vaciar carrito completo
- ✅ Cálculo automático de subtotales y total
- ✅ Resumen de compra sticky
- ✅ Estado vacío con CTA a la tienda

**Persistencia**:
Los datos del carrito se guardan automáticamente en `localStorage` y se recuperan al recargar la página.

---

### 📧 Contacto
**Archivo**: `src/pages/contact.jsx`

Formulario de contacto profesional:

**Campos**:
- Nombre completo
- Email
- Motivo (Consulta, Soporte, Ventas, Reclamos)
- Mensaje

**Validaciones**:
- Nombre: mínimo 3 caracteres
- Email: formato válido
- Mensaje: mínimo 10 caracteres
- Todos los campos son requeridos

**Características**:
- Toast de éxito al enviar
- Información de contacto (dirección, teléfono, email, horario)
- Diseño con glassmorphism

---

### 👥 Gestión de Personal
**Archivo**: `src/pages/personal.jsx`

Sistema de registro de empleados:

**Campos**:
- Nombres
- Apellido Paterno
- Apellido Materno
- Edad (18-100)
- Género
- Email
- Teléfono (9 dígitos)

**Características**:
- ✅ Tarjetas de empleados con avatar inicial
- ✅ Estadísticas en tiempo real (Total, Hombres, Mujeres, Edad Promedio)
- ✅ Persistencia en `localStorage`
- ✅ Diseño diferenciado por género
- ✅ Validación completa

---

## 💾 Persistencia de Datos

### CartContext
**Archivo**: `src/context/CartContext.jsx`

Context API que gestiona el estado global del carrito:

**Funciones Disponibles**:
```javascript
const { 
  cartItems,           // Array de items en el carrito
  addToCart,           // Agregar producto
  removeFromCart,      // Eliminar producto
  updateQuantity,      // Actualizar cantidad
  clearCart,           // Vaciar carrito
  getCartTotal,        // Obtener total
  getCartCount         // Obtener cantidad de items
} = useCart();
```

**LocalStorage Keys**:
- `cart_items` - Datos del carrito
- `personal_data` - Datos del personal

---

## 🎨 Diseño y UI/UX

### Paleta de Colores
```css
--primary-color: #1A237E    /* Azul Profundo */
--accent-color: #D81B60     /* Rosa Vibrante */
--gold-color: #C5A059       /* Dorado Elegante */
--bg-dark: #0F172A          /* Fondo Oscuro */
--bg-light: #F8FAFC         /* Fondo Claro */
```

### Tipografía
- **Outfit** - Sans-serif moderna (300-800)
- **Playfair Display** - Serif elegante para títulos

### Efectos Visuales
- **Glassmorphism**: `backdrop-filter: blur(20px)`
- **Animaciones**: `fadeInUp`, `slideUpFade`, `float-slow`
- **Hover Effects**: Escalado y elevación de sombras
- **Parallax**: Fondo fijo con efecto de profundidad

### Responsive Breakpoints
- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px

---

## 📜 Scripts Disponibles

| Script | Descripción |
|--------|-------------|
| `npm run dev` | Inicia servidor de desarrollo |
| `npm run build` | Genera build de producción |
| `npm run preview` | Previsualiza build de producción |
| `npm run lint` | Ejecuta ESLint |

---

## 🤝 Contribución

Las contribuciones son bienvenidas. Para cambios importantes:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add: Amazing Feature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 👨‍💻 Autor

**Artesanías Senati Team**

- Website: [artesaniassenati.com](#)
- Email: contacto@artesaniassenati.com

---

## 🙏 Agradecimientos

- Material Design Lite por los componentes base
- Google Fonts por las tipografías
- Unsplash por las imágenes de muestra
- Comunidad de React por el ecosistema

---

<div align="center">

**Hecho con ❤️ para preservar y promover el arte peruano**

⭐ Si te gusta este proyecto, dale una estrella en GitHub

</div>
