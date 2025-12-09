# ProyectoFinal (Node.js)

Pequeña guía para ejecutar el proyecto localmente.

Requisitos
- Node.js 18+ (recomendado)
- npm

Instalación

```bash
# desde la raíz del proyecto
npm install
```

Variables de entorno

Copia `.env.example` a `.env` y rellena los valores necesarios:

```bash
cp .env.example .env
# editar .env con las credenciales necesarias
```

Scripts útiles

```bash
# arrancar
npm run start

# modo desarrollo (watch)
npm run dev

# lint + fix
npm run lint

# formatear con prettier
npm run format
```

Notas
- El proyecto usa módulos ES ("type": "module" en `package.json`).
- Añade `JWT_SECRET` antes de usar endpoints que requieran autenticación.

