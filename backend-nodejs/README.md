# Configuración para Proyectos Backend (Node.js LTS + Express 5 + MongoDB)

Configuración oficial 2027 optimizada para APIs RESTful con **ES Modules (`import/export`)**, **Express 5** (con captura automática de errores `async/await`), **Mongoose 8** y flags nativos de Node.js (`--watch` y `--env-file-if-exists`).

## 🚀 Instalación

1. Copiá todos los archivos de esta carpeta a la raíz de tu servidor Backend.
2. Duplicá `.env.example` como `.env` y completá tus variables (`PORT=4000`, `MONGO_URI`, `JWT_SECRET`).
   - _Tip Windows:_ para MongoDB local usá `127.0.0.1` en lugar de `localhost` para evitar rechazos IPv6 (`::1`).
3. Instalá las dependencias:
   ```bash
   npm install
   ```
4. Abrí VS Code y aceptá instalar las extensiones recomendadas (incluye **MongoDB for VS Code** y **REST Client** para probar endpoints con archivos `.http`).

## ✨ Características

- ✅ **ES Modules nativos** (`"type": "module"` en `package.json`)
- ✅ **Express 5** — propaga automáticamente errores de controladores `async/await` al middleware global de errores sin colgar el servidor
- ✅ **Auto-reload y `.env` 100% nativos de Node.js** (`node --watch --env-file-if-exists=.env`, sin depender de `nodemon` ni `dotenv`)
- ✅ **ESLint 10 (`eslint.config.mjs`)** con soporte para `globals.node`, `globals.jest`, `_id` de MongoDB y parámetro `next` en middlewares Express
- ✅ **REST Client (`humao.rest-client`)** para versionar pruebas HTTP (`requests.http`) en Git junto al código
- ✅ **Puerto `4000` por defecto** para convivir sin colisiones con Live Preview (`5500`) o Vite (`5173`)

## 📝 Scripts Disponibles

- `npm run dev` — Inicia el servidor con recarga automática y variables `.env` cargadas
- `npm start` — Inicia el servidor en modo producción
- `npm run lint` — Revisa el código con ESLint 10
- `npm run lint:fix` — Corrige errores automáticamente
- `npm run format` — Formatea con Prettier
- `npm run format:check` — Verifica el formato sin editar archivos
