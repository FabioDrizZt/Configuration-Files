# ⚙️ Configuraciones para Proyectos de Desarrollo Web

Este repositorio contiene configuraciones predefinidas para diferentes tipos de proyectos de desarrollo web. Cada carpeta incluye todas las herramientas necesarias para mantener código limpio y profesional.

## 📁 Estructura del Repositorio

```
Configuration Files/
├── html-css/              # Solo HTML y CSS (sin Node.js necesario)
├── html-css-js/          # HTML, CSS y JavaScript (requiere Node.js)
├── react/                # Proyectos React (requiere Node.js)
├── backend-nodejs/       # Backend con Express y MongoDB (requiere Node.js)
└── README.md             # Este archivo
```

## 🚀 Guía Rápida de Uso

### 1. Elige la configuración adecuada

Según tu tipo de proyecto, elige una de estas carpetas:

| Carpeta | Para qué sirve | Requiere Node.js |
|---------|----------------|------------------|
| `html-css/` | Proyectos estáticos HTML/CSS | ❌ No |
| `html-css-js/` | Proyectos con JavaScript vanilla | ✅ Sí |
| `react/` | Aplicaciones React | ✅ Sí |
| `backend-nodejs/` | APIs y servidores Node.js | ✅ Sí |

### 2. Copia los archivos a tu proyecto

Copia **todos los archivos** de la carpeta elegida a la raíz de tu proyecto.

### 3. Instala dependencias (si aplica)

Si la configuración requiere Node.js:

```bash
npm install
```

### 4. Abre VS Code

Abre tu proyecto en VS Code y acepta instalar las extensiones recomendadas cuando te lo pida.

### 5. ¡Listo!

Ya puedes empezar a trabajar. Las herramientas se activarán automáticamente.

---

## 📋 Detalles de Cada Configuración

### 🌐 HTML + CSS (`html-css/`)

**Ideal para:** Primeros proyectos, páginas estáticas simples

**Características:**
- ✅ Formateo automático de HTML y CSS
- ✅ Validación nativa (sin Node.js)
- ✅ Auto-cierre de etiquetas
- ✅ Live Server integrado
- ✅ Preview de imágenes

**No requiere:** Node.js, npm, ni instalación de paquetes

---

### 💻 HTML + CSS + JavaScript (`html-css-js/`)

**Ideal para:** Proyectos con JavaScript vanilla, cuando necesitas validación estricta

**Características:**
- ✅ ESLint con reglas de Airbnb
- ✅ Stylelint para CSS
- ✅ Prettier para formateo
- ✅ Corrección automática de errores
- ✅ Scripts npm para linting

**Requisitos:** Node.js instalado

**Scripts útiles:**
```bash
npm run lint        # Revisa todo el código
npm run lint:fix    # Corrige errores automáticamente
npm run format      # Formatea el código
```

---

### ⚛️ React (`react/`)

**Ideal para:** Aplicaciones React modernas

**Características:**
- ✅ ESLint con reglas específicas de React
- ✅ React Hooks linting
- ✅ Stylelint para CSS
- ✅ Snippets de React predefinidos
- ✅ Soporte completo para JSX

**Requisitos:** Node.js instalado

**Scripts útiles:**
```bash
npm run lint        # Revisa código React y CSS
npm run lint:fix    # Corrige errores automáticamente
npm run format      # Formatea el código
```

---

### 🗄️ Backend Node.js (`backend-nodejs/`)

**Ideal para:** APIs REST, servidores Express, proyectos con MongoDB

**Características:**
- ✅ ESLint optimizado para Node.js
- ✅ Nodemon para desarrollo con auto-reload
- ✅ Extensión de MongoDB para VS Code
- ✅ Soporte para variables de entorno (.env)
- ✅ Reglas específicas para código de servidor

**Requisitos:** Node.js y MongoDB instalados

**Dependencias incluidas:**
- `express` - Framework web
- `mongoose` - ODM para MongoDB
- `dotenv` - Variables de entorno

**Scripts útiles:**
```bash
npm start           # Inicia servidor en producción
npm run dev         # Inicia servidor en desarrollo (con auto-reload)
npm run lint        # Revisa el código
npm run lint:fix    # Corrige errores automáticamente
```

**Ejercitaciones solo con Jest (sin Express en la raíz):** el `package.json` de esta carpeta sirve de **referencia** para APIs con Express/Mongo. Si integrás el kit en una plantilla de ejercicios que ya tiene su propio `package.json` (p. ej. solo `jest`), copiá la carpeta como `Configuration-Files/backend-nodejs/` dentro del repo del assignment y **fusioná** en la raíz únicamente scripts y `devDependencies` de ESLint/Prettier; no añadas `express`/`mongoose` salvo que el ejercicio lo use. Guía paso a paso y tabla de adaptaciones (ESM/CJS, Jest, stubs): en el material del curso, archivo **`instructions_backend.md`**, sección **10** (*Integración de Configuration-Files/backend-nodejs en ejercitaciones y plantillas*).

---

## 🛠️ Herramientas Incluidas

Todas las configuraciones incluyen:

### Extensiones de VS Code
- **Prettier** - Formateo automático
- **Error Lens** - Muestra errores en línea
- **Auto Rename Tag** - Renombra etiquetas HTML emparejadas
- Y más según el tipo de proyecto...

### Configuraciones del Editor
- Formateo automático al guardar
- Minimapa deshabilitado
- Números de línea visibles
- Word wrap activado
- Coloreado de brackets
- Y más...

### Linters y Validadores
- **ESLint** - Para JavaScript (donde aplica)
- **Stylelint** - Para CSS (donde aplica)
- Validación nativa de HTML

---

## 📚 Para Profesores

### Recomendación de Uso por Nivel

1. **Principiantes (HTML/CSS)**
   - Usar `html-css/` - Sin complicaciones, solo extensiones

2. **Intermedio (JavaScript)**
   - Usar `html-css-js/` - Introducir herramientas profesionales

3. **Avanzado (React)**
   - Usar `react/` - Configuración completa para React

4. **Backend**
   - Usar `backend-nodejs/` - Para proyectos de servidor

### Workflow Sugerido

1. **Primera clase:** Instalar VS Code y explicar extensiones
2. **Proyectos iniciales:** Usar `html-css/` (sin Node.js)
3. **Cuando introduzcan JS:** Migrar a `html-css-js/` y enseñar `npm install`
4. **Proyectos React:** Usar `react/`
5. **Proyectos Backend:** Usar `backend-nodejs/`

---

## ❓ Preguntas Frecuentes

### ¿Necesito instalar Node.js para todos los proyectos?

**No.** Solo necesitas Node.js para:
- `html-css-js/`
- `react/`
- `backend-nodejs/`

El proyecto `html-css/` funciona solo con VS Code y sus extensiones.

### ¿Puedo mezclar configuraciones?

**No es recomendable.** Cada carpeta está optimizada para su tipo de proyecto específico. Mezclar configuraciones puede causar conflictos.

### ¿Qué hago si tengo errores al instalar?

1. Asegúrate de tener Node.js instalado (si es necesario)
2. Verifica que estás en la carpeta correcta del proyecto
3. Intenta eliminar `node_modules/` y `package-lock.json` y vuelve a ejecutar `npm install`

---

## 📝 Notas Importantes

- Todas las configuraciones usan **JavaScript**, no TypeScript
- Las reglas están relajadas para principiantes (warnings en lugar de errores)
- `console.log` está permitido en todas las configuraciones (útil para debugging)
- El formateo automático se activa al guardar (`Ctrl + S`)

---

## 🎯 Contribuciones

Si encuentras algún problema o tienes sugerencias para mejorar estas configuraciones, no dudes en comunicarlo.

---

**¡Feliz coding! 🚀**

