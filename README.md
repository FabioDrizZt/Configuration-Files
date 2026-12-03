# ⚙️ Andamiaje Tecnológico — Configuraciones Oficiales 2027 (Programación II — UCSE)

Este repositorio provee las **configuraciones de entorno estandarizadas** de la cátedra **Programación II (UCSE)** para acompañar progresivamente los **4 Módulos** del ciclo lectivo sin fricción inicial ni _Carga Cognitiva Extraña_.

---

## 📁 Estructura Evolutiva por Módulo

```text
Configuration-Files/
├── html-css/         # Módulo 1 (U1–U2): HTML5 + CSS3 + Tailwind + WCAG 2.2 AA (sin Node.js)
├── backend-nodejs/   # Módulo 2 (U3–U4): Node.js LTS + Express 5 + Mongoose 8 + REST Client
├── html-css-js/      # Módulo 3 (U5–U6): JS Vanilla (ES6+) + DOM + Fetch API + Stylelint 18
├── react/            # Módulo 4 (U7–U8): React 19 + Vite 6 + Hooks + Accesibilidad JSX
└── README.md         # Guía general de uso y política de herramientas en exámenes
```

| Carpeta               | Módulo Asociado     | Stack Principal                                                                    | ¿Requiere Node.js? |
| :-------------------- | :------------------ | :--------------------------------------------------------------------------------- | :----------------: |
| **`html-css/`**       | Módulo 1 · Sprint 1 | HTML5, CSS3, Tailwind CSS, Prettier, `axe-linter` (WCAG 2.2 AA)                    |       ❌ No        |
| **`backend-nodejs/`** | Módulo 2 · Sprint 2 | Node.js (`--watch`, `--env-file`), Express 5, Mongoose 8, ESLint 10, REST Client   | ✅ Sí (`>= 20.12`) |
| **`html-css-js/`**    | Módulo 3 · Sprint 3 | JS ES6+ (ES Modules), ESLint 10 Flat Config, Stylelint 18, Prettier 3              | ✅ Sí (`>= 20.12`) |
| **`react/`**          | Módulo 4 · Sprint 4 | React 19, Vite 6, ESLint 10 (`react-hooks` + `jsx-a11y`), Stylelint 18, Prettier 3 | ✅ Sí (`>= 20.12`) |

---

## 🚀 Guía Rápida de Uso

1. **Elegí la carpeta** según el Módulo o Trabajo Práctico en el que estés trabajando.
2. **Copiá todos los archivos** (incluyendo los archivos ocultos que empiezan con punto: `.vscode/`, `.prettierrc.json`, `.editorconfig`, `.gitattributes`, etc.) a la raíz de tu proyecto.
3. **Instalá las dependencias** (en Módulos 2, 3 y 4):
   ```bash
   npm install
   ```
4. **Abrí el proyecto en VS Code** y hacé clic en **"Instalar"** cuando aparezca la notificación de extensiones recomendadas del workspace.
5. **¡Listo!** Al guardar (`Ctrl + S`), tu código se formatea automáticamente y **Error Lens** te muestra advertencias de sintaxis y accesibilidad en tiempo real.

---

## 🛠️ Estándares Técnicos Incluidos (Edición 2027)

- **ESLint 10 (_Flat Config_ — `eslint.config.mjs`):** configuración moderna y limpia basada en `@eslint/js` oficial (cero paquetes deprecados al ejecutar `npm install`), exigiendo `let`/`const` (`no-var`), igualdad estricta (`===`) y reglas de React Hooks / Express según el entorno.
- **Prettier 3 (`.prettierrc.json`):** configuración JSON agnóstica de CommonJS/ESM con `"endOfLine": "auto"` para evitar falsos errores de salto de línea en Windows.
- **Stylelint 18 (`.stylelintrc.json`):** validación de CSS estándar compatible con Media Queries clásicas, modernas y directivas de Tailwind CSS.
- **Accesibilidad Web en Vivo (`deque-systems.vscode-axe-linter` + `eslint-plugin-jsx-a11y`):** detecta antes de entregar incumplimientos de **WCAG 2.2 Nivel AA** (`<img>` sin `alt`, formularios sin `<label>`, roles inválidos).
- **Higiene Git Multiplataforma (`.gitattributes` + `.editorconfig`):** normaliza finales de línea (`LF`) para que equipos con Windows, Linux y macOS trabajen en el Proyecto Integrador sin conflictos fantasma en sus Pull Requests.
- **Puertos Desacoplados por Defecto:**
  - `html-css/` y `html-css-js/` (_Live Preview_): puerto **`5500`**
  - `react/` (_Vite_): puerto **`5173`**
  - `backend-nodejs/` (_Express 5_): puerto **`4000`**

---

## 🤖 Política de Extensiones de IA: Cursada vs. Exámenes Parciales (CG8 / RA9)

Este repositorio **no fuerza la instalación de ningún agente de IA** para proteger a los estudiantes durante las instancias evaluativas presenciales:

1. **En el Proyecto Integrador Anual:** se permite usar asistentes de IA Generativa como herramienta profesional de productividad, declarando obligatoriamente su uso y validación manual en cada Pull Request (`## Uso de IA`) y en `DEVLOG.md`.
2. **En Exámenes Parciales Presenciales (con grabación OBS):**
   - ✅ **Permitido:** todas las extensiones de este repositorio (`ESLint`, `Prettier`, `Stylelint`, `Error Lens`, `axe-linter`, `REST Client`, `MongoDB`) y **únicamente autocompletado _inline_ sin chat ni prompt** (ej.: [**Gemini Code Assist**](https://marketplace.visualstudio.com/items?itemName=Google.geminicodeassist) `Google.geminicodeassist`). Los archivos `.vscode/settings.json` incluidos ya preconfiguran `geminicodeassist.inlineSuggestions.enableAuto: true` y `geminicodeassist.displayInlineContextHint: false` para ocultar los prompts flotantes.
   - 🚫 **Estricto — Antes de iniciar OBS en un parcial:** deshabilitá cualquier extensión de chat o agente autónomo (GitHub Copilot Chat, Cursor Agent, Continue, Codeium Chat, etc.) y cerrá aplicaciones personales para cumplir con el protocolo de integridad académica y la **Ley 25.326**.

---

## 📚 Nota para Ejercitaciones Automatizadas (Classmoji.io + Jest)

El `package.json` de `backend-nodejs/` sirve como base para servidores Express + MongoDB. Si integrás el kit en un repositorio de TP que evalúa funciones puras solo con `jest`, fusioná únicamente los scripts y `devDependencies` de linting/formato (`eslint.config.mjs` ya incluye `globals.jest` preconfigurado para reconocer `describe`, `test` y `expect`).
