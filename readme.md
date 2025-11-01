# 📝 Backend To-Do List

API REST para gestión de tareas (To-Do List) construida con Node.js, Express y MongoDB.

## 📋 Descripción

Este proyecto es un backend completo para una aplicación de lista de tareas que permite realizar operaciones CRUD (Crear, Leer, Actualizar y Eliminar) sobre las tareas. Implementa una arquitectura MVC y se conecta a una base de datos MongoDB para la persistencia de datos.

## 🚀 Tecnologías Utilizadas

- **Node.js** (v22.18.0) - Entorno de ejecución de JavaScript
- **Express** (^5.1.0) - Framework web minimalista y flexible
- **MongoDB** - Base de datos NoSQL orientada a documentos
- **Mongoose** (^1.10.1) - ODM (Object Data Modeling) para MongoDB
- **Morgan** (^1.10.1) - Middleware para registro de peticiones HTTP
- **CORS** (^2.8.5) - Manejo de políticas de intercambio de recursos entre orígenes

## 📁 Estructura del Proyecto

```
backend-to-do-list/
├── src/
│   ├── controllers/     # Lógica de negocio
│   ├── models/          # Modelos de datos (Mongoose schemas)
│   ├── routes/          # Definición de rutas de la API
│   ├── server/          # Configuración del servidor
│   │   ├── config.js    # Configuración de Express
│   │   └── dbconfig.js  # Configuración de MongoDB
│   └── index.js         # Punto de entrada de la aplicación
├── public/              # Archivos estáticos
├── package.json
└── README.md
```

## ⚙️ Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/Pablo-German-Jimenez/back-end-to-do-list.git
cd backend-to-do-list
```

2. Instala las dependencias:
```bash
npm install
```

3. Configura las variables de entorno (crea un archivo `.env` si es necesario):
```env
PORT=3001
MONGODB_URI=tu_uri_de_mongodb
```

4. Inicia el servidor:
```bash
npm start
```

El servidor se ejecutará en `http://localhost:3001` (o el puerto que hayas configurado).

## 📚 Endpoints de la API

### Tareas (To-Do)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/todos` | Obtiene todas las tareas |
| GET | `/api/todos/:id` | Obtiene una tarea por ID |
| POST | `/api/todos` | Crea una nueva tarea |
| PUT | `/api/todos/:id` | Actualiza una tarea existente |
| DELETE | `/api/todos/:id` | Elimina una tarea |

## 🛠️ Scripts Disponibles

```json
{
  "start": "node src/index.js",
  "dev": "nodemon src/index.js"
}
```

## 👨‍💻 Autor

**Jimenez Pablo German**

- GitHub: [@Pablo-German-Jimenez](https://github.com/Pablo-German-Jimenez)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request para sugerencias o mejoras.

---

⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub


✨ Author
Created by Pablo Germán Jiménez
Design inspired by 💥 hip-hop vibes from Bboy Linkin

###### [Access to profile GitHub](https://github.com/Pablo-German-Jimenez)💻
###### [Access to profile Linkedin](https://www.linkedin.com/in/pablo-german-jimenez-0b706a200/)📊

💥 Breaker-boy for ever🎵 

 ![🔥#Bboys on fire 🎵 ](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExeG11M2dtOHdnYWUxN3N6NTFoZ2t5Z24xcmV5djJjcjI4ODlyZ3duZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/ANFZtmUiXncuUmKMwY/giphy.gif)
