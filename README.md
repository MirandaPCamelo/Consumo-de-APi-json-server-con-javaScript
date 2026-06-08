# 📋 API CRUD con JSON Server

Proyecto completo para crear, leer, actualizar y eliminar datos usando JSON Server con interfaz web e integración con Postman.

## 🚀 Instalación y Setup

### 1. Instalar dependencias
```bash
npm install
```

### 2. Levantar el servidor JSON Server
```bash
npm start
```

El servidor estará disponible en: `http://localhost:3000`

### 3. Abrir la página web
Abre `index.html` en tu navegador (puedes hacer doble clic sobre el archivo o arrastrarlo al navegador).

---

## 📚 Endpoints disponibles

### **USUARIOS**
- `GET /usuarios` - Obtener todos los usuarios
- `GET /usuarios/:id` - Obtener usuario por ID
- `POST /usuarios` - Crear nuevo usuario
- `PUT /usuarios/:id` - Actualizar usuario
- `DELETE /usuarios/:id` - Eliminar usuario

### **POSTS**
- `GET /posts` - Obtener todos los posts
- `GET /posts/:id` - Obtener post por ID
- `DELETE /posts/:id` - Eliminar post

### **COMENTARIOS**
- `GET /comentarios` - Obtener todos los comentarios
- `GET /comentarios/:id` - Obtener comentario por ID
- `DELETE /comentarios/:id` - Eliminar comentario

---

## 🧪 Ejemplos con Postman

### **CREATE - Crear un nuevo usuario**
```http
POST http://localhost:3000/usuarios
Content-Type: application/json

{
  "nombre": "Pedro Sánchez",
  "email": "pedro@example.com",
  "ciudad": "Sevilla",
  "edad": 30
}
```

**Respuesta esperada (201 Created):**
```json
{
  "nombre": "Pedro Sánchez",
  "email": "pedro@example.com",
  "ciudad": "Sevilla",
  "edad": 30,
  "id": 4
}
```

---

### **READ - Obtener todos los usuarios**
```http
GET http://localhost:3000/usuarios
```

**Respuesta esperada (200 OK):**
```json
[
  {
    "id": 1,
    "nombre": "Juan García",
    "email": "juan@example.com",
    "ciudad": "Madrid",
    "edad": 28
  },
  {
    "id": 2,
    "nombre": "María López",
    "email": "maria@example.com",
    "ciudad": "Barcelona",
    "edad": 32
  },
  {
    "id": 3,
    "nombre": "Carlos Rodríguez",
    "email": "carlos@example.com",
    "ciudad": "Valencia",
    "edad": 25
  }
]
```

---

### **READ - Obtener un usuario específico**
```http
GET http://localhost:3000/usuarios/1
```

**Respuesta esperada (200 OK):**
```json
{
  "id": 1,
  "nombre": "Juan García",
  "email": "juan@example.com",
  "ciudad": "Madrid",
  "edad": 28
}
```

---

### **UPDATE - Actualizar un usuario**
```http
PUT http://localhost:3000/usuarios/1
Content-Type: application/json

{
  "nombre": "Juan García Actualizado",
  "email": "juan.actualizado@example.com",
  "ciudad": "Barcelona",
  "edad": 29
}
```

**Respuesta esperada (200 OK):**
```json
{
  "id": 1,
  "nombre": "Juan García Actualizado",
  "email": "juan.actualizado@example.com",
  "ciudad": "Barcelona",
  "edad": 29
}
```

---

### **DELETE - Eliminar un usuario**
```http
DELETE http://localhost:3000/usuarios/3
```

**Respuesta esperada (200 OK):**
```json
{}
```

---

## 🔗 Filtros y búsquedas avanzadas

JSON Server permite hacer queries avanzadas:

### Filtrar por campo
```http
GET http://localhost:3000/usuarios?ciudad=Madrid
```

### Búsqueda de texto
```http
GET http://localhost:3000/usuarios?q=Juan
```

### Paginación
```http
GET http://localhost:3000/usuarios?_start=0&_end=2
```

### Ordenamiento
```http
GET http://localhost:3000/usuarios?_sort=edad&_order=desc
```

### Combinaciones
```http
GET http://localhost:3000/usuarios?ciudad=Madrid&_sort=edad&_order=asc
```

---

## 📝 Ejemplos en JavaScript con Fetch

### Crear usuario
```javascript
const nuevoUsuario = {
  nombre: "Ana Martínez",
  email: "ana@example.com",
  ciudad: "Bilbao",
  edad: 27
};

fetch('http://localhost:3000/usuarios', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(nuevoUsuario)
})
.then(response => response.json())
.then(data => console.log('Usuario creado:', data))
.catch(error => console.error('Error:', error));
```

### Obtener todos los usuarios
```javascript
fetch('http://localhost:3000/usuarios')
  .then(response => response.json())
  .then(usuarios => console.log('Usuarios:', usuarios))
  .catch(error => console.error('Error:', error));
```

### Obtener usuario por ID
```javascript
fetch('http://localhost:3000/usuarios/1')
  .then(response => response.json())
  .then(usuario => console.log('Usuario:', usuario))
  .catch(error => console.error('Error:', error));
```

### Actualizar usuario
```javascript
const usuarioActualizado = {
  nombre: "Juan García Modificado",
  email: "juan.nuevo@example.com",
  ciudad: "Valencia",
  edad: 30
};

fetch('http://localhost:3000/usuarios/1', {
  method: 'PUT',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(usuarioActualizado)
})
.then(response => response.json())
.then(data => console.log('Usuario actualizado:', data))
.catch(error => console.error('Error:', error));
```

### Eliminar usuario
```javascript
fetch('http://localhost:3000/usuarios/1', {
  method: 'DELETE'
})
.then(response => console.log('Usuario eliminado'))
.catch(error => console.error('Error:', error));
```

---

## 🛠️ Tecnologías utilizadas

- **JSON Server** v0.17.4 - Mock API con archivo JSON
- **HTML5** - Estructura de la página
- **CSS3** - Estilos responsive
- **JavaScript Vanilla** - Fetch API para peticiones asíncronas

---

## 📖 Recursos útiles

- [JSON Server Documentación](https://github.com/typicode/json-server/tree/v0.17.4)
- [JSONPlaceholder Guide](https://jsonplaceholder.typicode.com/guide/)
- [MDN - Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API)
- [Postman Learning Center](https://learning.postman.com/)

---

## 💡 Características de la aplicación web

✅ Crear nuevos usuarios con formulario  
✅ Listar todos los usuarios  
✅ Editar usuarios existentes  
✅ Eliminar usuarios  
✅ Ver posts y comentarios en tabs  
✅ Interfaz responsive  
✅ Mensajes de éxito/error  
✅ Validación de formularios  
✅ Peticiones asíncronas con Fetch API  

---

## 🎯 Próximos pasos

1. Abre Postman y prueba todos los endpoints
2. Usa la interfaz web para realizar operaciones CRUD
3. Modifica `db.json` para agregar más datos
4. Personaliza los campos según tus necesidades
5. Agrega validaciones adicionales en JavaScript

¡Disfruta explorando JSON Server! 🚀
