# Configuración para Proyectos React 19 con Vite 6 (Módulo 4)

Configuración oficial 2027 optimizada para Single Page Applications (**SPA**) en **React 19** y **Vite 6** con JavaScript, **ESLint 10 (Flat Config)**, reglas de **React Hooks**, accesibilidad JSX (**`jsx-a11y` + `axe-linter`**), **Stylelint 18** y **Prettier 3**.

## 🚀 Instalación

1. Copiá todos los archivos de esta carpeta a la raíz de tu proyecto React.
2. Instalá las dependencias:
   ```bash
   npm install
   ```
3. Abrí VS Code y aceptá instalar las extensiones recomendadas.

## ✨ Características

- ✅ **Vite 6** — Servidor de desarrollo instantáneo en puerto `5173` y builds optimizados
- ✅ **React 19** con JavaScript moderno (sin ruido de `prop-types` ni `import React`)
- ✅ **ESLint 10 (`eslint.config.mjs`)** con reglas oficiales de React Hooks, Fast Refresh y accesibilidad `jsx-a11y`
- ✅ **Stylelint 18** con soporte para CSS nativo y directivas de Tailwind CSS
- ✅ **Prettier 3** con soporte JSX y formateo automático al guardar (`Ctrl + S`)

## 📝 Scripts Disponibles

- `npm run dev` — Inicia el servidor de desarrollo Vite con Hot Module Replacement (HMR)
- `npm run build` — Compila la aplicación para producción en `dist/`
- `npm run preview` — Previsualiza localmente el build de producción
- `npm run lint` — Audita código JavaScript/JSX y CSS
- `npm run lint:fix` — Corrige errores automáticamente
- `npm run format` — Formatea todo el proyecto con Prettier
- `npm run format:check` — Verifica el formato sin editar archivos
