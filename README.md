# 🟩 Portafolio - Terminal Edition

> "Ejecución de soluciones digitales de alto rendimiento."

Este proyecto es un portafolio personal diseñado con una estética de terminal / hacker, enfocado en mostrar habilidades de desarrollo Full Stack con una interfaz inmersiva y de alto rendimiento.

## 🚀 Tecnologías

Construido utilizando el stack moderno para web:

- **[Astro](https://astro.build/)**: Framework web para rendimiento y contenido estático.
- **[React](https://react.dev/)**: Biblioteca para componentes interactivos de UI.
- **[Tailwind CSS v4](https://tailwindcss.com/)**: Framework de utilidades CSS para un diseño rápido y flexible.
- **[Tailwind Animations](https://www.npmjs.com/package/tailwind-animations)**: Plugin para animaciones fluidas.

## ✨ Características

- **Estética Terminal**: Diseño basado en consola con fuentes monoespaciadas y paleta de colores neón (Green #00FF41).
- **Alto Rendimiento**: Optimizado para velocidad gracias a la arquitectura de "Islas" de Astro.
- **Responsivo**: Adaptable a dispositivos móviles y escritorio.
- **Componentes Interactivos**: Secciones visuales como `HeroTerminal` con métricas de sistema ficticias.

## 🛠️ Instalación y Uso

Este proyecto utiliza `pnpm` como gestor de paquetes.

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd Portafolio
```

### 2. Instalar dependencias

```bash
pnpm install
```

### 3. Iniciar servidor de desarrollo

```bash
pnpm dev
```
La aplicación estará disponible en `http://localhost:4321`.

### 4. Construir para producción

```bash
pnpm build
```

## 📂 Estructura del Proyecto

```text
/
├── public/           # Archivos estáticos
├── src/
│   ├── components/   # Componentes reutilizables (ej. HeroTerminal.astro, Header.astro)
│   ├── layouts/      # Plantillas base (Layout.astro)
│   ├── pages/        # Rutas de la aplicación (index.astro)
│   └── styles/       # Estilos globales
└── astro.config.mjs  # Configuración de Astro
```

## 🎨 Paleta de Colores

- **Principal**: `#00FF41` (Terminal Green)
- **Fondo**: `#121212` (Dark Background)
- **Acentos**: `#333333` (Panels/Borders)

---
*Desarrollado por [LexarPe] - 2026*
