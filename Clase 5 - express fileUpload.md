# Clase Práctica: Subida de CV y Avatar con Express

## Objetivo

Crear una API en Express que permita subir un curriculum (PDF/DOC/DOCX) y una imagen de perfil (JPG/PNG), validarlos, renombrarlos, almacenarlos y luego consultarlos.

## Instalación

```bash
npm init -y
npm install express express-fileupload
```

## Estructura del proyecto

/proyecto
 ├── app.js
 └── /uploads
      └── /usuarios
           ├── /cv
           └── /avatar

## Código completo (app.js)

```js
// Importamos las dependencias necesarias
const express = require("express"); // Framework para crear el servidor
const fileUpload = require("express-fileupload"); // Middleware para manejar archivos
const fs = require("fs"); // Módulo nativo para trabajar con sistema de archivos
const path = require("path"); // Módulo para manejar rutas de archivos

const app = express();

// Activamos el middleware que permite recibir archivos desde el cliente
app.use(fileUpload());

// Permite trabajar con JSON en las peticiones
app.use(express.json());

// Permite acceder a los archivos subidos desde el navegador
// Ejemplo: http://localhost:3000/uploads/...
app.use("/uploads", express.static("uploads"));

const PORT = 3000;

/*
Endpoint para subir archivos
Recibe dos archivos:
- cv (curriculum)
- avatar (imagen de perfil)
*/
app.post("/usuario/upload", (req, res) => {
  const usuarioId = 1; // Simulación de usuario

  // Validamos que existan archivos en la petición
  // req.files es agregado por express-fileupload
  if (!req.files || !req.files.cv || !req.files.avatar) {
    return res.status(400).json({
      ok: false,
      msg: "Debe enviar CV y avatar",
    });
  }

  // Extraemos los archivos
  const cv = req.files.cv;
  const avatar = req.files.avatar;

  // Obtenemos la extensión del archivo usando path.extname()
  // Esto devuelve algo como ".pdf" o ".jpg"
  const extCV = path.extname(cv.name).toLowerCase();
  const extAvatar = path.extname(avatar.name).toLowerCase();

  // Definimos las extensiones permitidas
  const allowedCV = [".pdf", ".doc", ".docx"];
  const allowedImg = [".jpg", ".jpeg", ".png"];

  // Validamos el tipo de archivo del CV
  if (!allowedCV.includes(extCV)) {
    return res.status(400).json({
      ok: false,
      msg: "Formato de CV no permitido",
    });
  }

  // Validamos el tipo de archivo de la imagen
  if (!allowedImg.includes(extAvatar)) {
    return res.status(400).json({
      ok: false,
      msg: "Formato de imagen no permitido",
    });
  }

  // Generamos un timestamp para evitar nombres duplicados
  const timestamp = Date.now();

  // Creamos nombres únicos para los archivos
  // Ejemplo: 1-1710000000.pdf
  const cvName = `${usuarioId}-${timestamp}${extCV}`;
  const avatarName = `${usuarioId}-${timestamp}${extAvatar}`;

  // Definimos las rutas donde se guardarán los archivos
  const cvPath = `uploads/usuarios/cv/${cvName}`;
  const avatarPath = `uploads/usuarios/avatar/${avatarName}`;

  // Eliminamos archivos anteriores del usuario (si existen)
  deleteIfExists("uploads/usuarios/cv/", usuarioId);
  deleteIfExists("uploads/usuarios/avatar/", usuarioId);

  // Guardamos el archivo CV usando mv()
  // mv() mueve el archivo desde memoria al sistema de archivos
  cv.mv(cvPath, (err) => {
    if (err) {
      return res.status(500).json({
        ok: false,
        msg: "Error al guardar CV",
      });
    }

    // Guardamos el avatar después de guardar el CV
    avatar.mv(avatarPath, (err) => {
      if (err) {
        return res.status(500).json({
          ok: false,
          msg: "Error al guardar avatar",
        });
      }

      // Respuesta exitosa
      return res.json({
        ok: true,
        msg: "Archivos subidos correctamente",
        data: {
          cv: cvName,
          avatar: avatarName,
        },
      });
    });
  });
});

/*
Función para eliminar archivos anteriores de un usuario
Recorre la carpeta y elimina los archivos cuyo nombre comienza con el ID del usuario
*/
function deleteIfExists(folder, usuarioId) {
  // Verificamos si la carpeta existe
  if (!fs.existsSync(folder)) return;

  // Leemos todos los archivos dentro de la carpeta
  const files = fs.readdirSync(folder);

  files.forEach((file) => {
    // Si el archivo pertenece al usuario (ej: "1-...")
    if (file.startsWith(usuarioId.toString())) {
      // Eliminamos el archivo
      fs.unlinkSync(path.join(folder, file));
    }
  });
}

/*
Endpoint para obtener el CV de un usuario
Busca el archivo por ID
*/
app.get("/usuario/:id/cv", (req, res) => {
  const files = fs.readdirSync("uploads/usuarios/cv");

  // Buscamos el archivo que comience con el ID del usuario
  const file = files.find((f) => f.startsWith(req.params.id));

  if (!file) {
    return res.status(404).json({
      ok: false,
      msg: "CV no encontrado",
    });
  }

  // Enviamos el archivo al cliente
  res.sendFile(path.resolve(`uploads/usuarios/cv/${file}`));
});

/*
Endpoint para obtener el avatar de un usuario
*/
app.get("/usuario/:id/avatar", (req, res) => {
  const files = fs.readdirSync("uploads/usuarios/avatar");

  const file = files.find((f) => f.startsWith(req.params.id));

  if (!file) {
    return res.status(404).json({
      ok: false,
      msg: "Avatar no encontrado",
    });
  }

  res.sendFile(path.resolve(`uploads/usuarios/avatar/${file}`));
});

// Levantamos el servidor
app.listen(PORT, () => {
  console.log(`Servidor corriendo en http://localhost:${PORT}`);
});
```

## Pruebas

POST http://localhost:3000/usuario/upload  
Body form-data:
- cv: archivo PDF o Word  
- avatar: imagen  

GET http://localhost:3000/usuario/1/cv  
GET http://localhost:3000/usuario/1/avatar  

## Conceptos clave explicados

express-fileupload: middleware que permite recibir archivos desde el cliente usando req.files  

req.files: objeto que contiene los archivos enviados en la petición  

path.extname(): obtiene la extensión del archivo para validarla  

mv(): método que mueve el archivo desde memoria al servidor  

fs.readdirSync(): lee los archivos dentro de una carpeta  

fs.unlinkSync(): elimina un archivo del sistema  

sendFile(): envía un archivo al cliente  

status(): define el código HTTP de la respuesta  

json(): envía una respuesta en formato JSON  