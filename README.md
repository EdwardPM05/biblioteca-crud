# Biblioteca CRUD

Sistema para gestionar libros, autores, miembros y préstamos de una biblioteca.

**Tecnologías:** React, Express y MySQL.

## Instalación

1. Crea la base de datos con el script `BibliotecaDB.txt`.
2. Inicia el backend:

   ```bash
   cd sistema-biblioteca-back
   npm install
   cp .env.example .env   # completa tu usuario y contraseña de MySQL
   node app.js
   ```

3. En otra terminal, inicia el frontend:

   ```bash
   cd sistema-biblioteca-fronted
   npm install
   npm start
   ```

El backend usa el puerto 3000. Si React avisa que está ocupado, acepta el puerto que propone.
