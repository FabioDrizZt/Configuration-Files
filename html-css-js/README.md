# Configuración para Proyectos HTML + CSS + JavaScript Vanilla (Módulo 3)

Configuración profesional con **ESLint 10 (Flat Config)**, **Stylelint 18**, **Prettier 3** y auditoría de accesibilidad **WCAG 2.2 AA** para proyectos con JavaScript ES6+ nativo, manipulación del DOM y consumo de APIs con `fetch`.

## 🚀 Instalación

1. Copiá todos los archivos de esta carpeta (incluyendo `.vscode/`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.prettierrc.json`, `.stylelintrc.json` y `eslint.config.mjs`) a tu proyecto.
2. Abrí una terminal en la raíz del proyecto y ejecutá:
   ```bash
   npm install
   ```
3. Abrí VS Code y aceptá instalar las extensiones recomendadas.

## ✨ Características

- ✅ **ESLint 10 (`eslint.config.mjs`)** compatible con ES Modules nativos del navegador (`import './api.js'`), `for..of`, `async/await` y reglas limpias sin dependencias obsoletas
- ✅ **Stylelint 18** para validar CSS moderno y utilidades Tailwind
- ✅ **Prettier 3** (`.prettierrc.json`) con formateo automático al guardar (`Ctrl + S`)
- ✅ **axe Accessibility Linter** para auditar HTML accesible (WCAG 2.2 AA)
- ✅ **Live Preview** preconfigurado en puerto `5500` (para no colisionar con el Backend en `4000`)

## 📝 Scripts Disponibles

- `npm run lint` — Revisa JavaScript y CSS en busca de errores
- `npm run lint:fix` — Corrige automáticamente errores de JS y CSS
- `npm run lint:js` — Solo revisa JavaScript
- `npm run lint:css` — Solo revisa CSS
- `npm run format` — Formatea todo el código con Prettier
- `npm run format:check` — Verifica el formato sin modificar archivos

## 🎯 Ideal para

- Módulo 3: Programación del Cliente (DOM, Eventos, WebStorage, Fetch API y Async/Await)
- Sprint 3 del Proyecto Integrador (`frontend/frontend-vanilla`)
