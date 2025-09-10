# Guía Windows: Endpoint Node.js + MySQL (registro de datos personales)

## 1) Instalar Node.js y MySQL

### 1.1 Node.js LTS

Abre **PowerShell** y ejecuta:

```powershell
winget install OpenJS.NodeJS.LTS -s winget
node -v
npm -v
```

> Si `winget` no está disponible, descarga el instalador LTS desde la web oficial de Node.js, instálalo, cierra y reabre PowerShell, y repite `node -v` y `npm -v`.

### 1.2 MySQL 8 (MySQL Installer)

1. Descarga **MySQL Installer (Community)** desde la web oficial.
2. Instala **MySQL Server 8.x** (y **MySQL Workbench**, opcional).
3. Elige puerto **3306**, crea contraseña para `root`.
4. Verifica/enciende el servicio:

```powershell
sc query MySQL80
net start MySQL80
```

---

## 2) Crear la base de datos y la tabla

Abre **MySQL Workbench** o usa PowerShell:

```powershell
mysql -u root -p
```

En la consola de MySQL, copia y pega este SQL:

```sql
CREATE DATABASE IF NOT EXISTS personas_db
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_spanish_ci;

USE personas_db;

CREATE TABLE IF NOT EXISTS personas (
  id               INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  nombre           VARCHAR(100) NOT NULL,
  apellido         VARCHAR(100) NOT NULL,
  email            VARCHAR(255) NOT NULL UNIQUE,
  telefono         VARCHAR(20),
  fecha_nacimiento DATE
);
```

---

## 3) Crear el proyecto y dependencias

En **PowerShell**:

```powershell
mkdir registro-personas
cd registro-personas
npm init -y
npm i express mysql2
mkdir public
```

---

## 4) Crear el servidor (un solo archivo)

Crea el archivo **`server.js`** dentro de la carpeta `registro-personas` con este contenido:

```js
// server.js (simple para principiantes)
const express = require('express');
const path = require('path');
const mysql = require('mysql2');

const app = express();
const PORT = 3000;

// ⚠️ Cambia la contraseña y usuario si no usas root
const db = mysql.createConnection({
  host: '127.0.0.1',
  user: 'root',
  password: 'YOUR_PASSWORD', // <-- reemplaza por tu contraseña real
  database: 'personas_db'
});

// Conexión a MySQL
db.connect((err) => {
  if (err) {
    console.error('DB connection error:', err);
    process.exit(1);
  }
  console.log('DB connected');
});

// Middlewares muy básicos
app.use(express.urlencoded({ extended: false })); // para formularios HTML
app.use(express.json()); // por si quieres enviar JSON
app.use(express.static(path.join(__dirname, 'public'))); // sirve index.html

// Endpoint para guardar
app.post('/api/personas', (req, res) => {
  const { nombre, apellido, email, telefono, fecha_nacimiento } = req.body;

  // Validación mínima
  if (!nombre || !apellido || !email) {
    return res.status(400).json({ error: 'nombre, apellido y email son obligatorios' });
  }

  const sql = 'INSERT INTO personas (nombre, apellido, email, telefono, fecha_nacimiento) VALUES (?, ?, ?, ?, ?)';
  db.query(sql, [nombre, apellido, email, telefono || null, fecha_nacimiento || null], (err, result) => {
    if (err) {
      if (err.code === 'ER_DUP_ENTRY') {
        return res.status(409).json({ error: 'El email ya existe' });
      }
      console.error('DB error:', err);
      return res.status(500).json({ error: 'Error en la base de datos' });
    }
    res.status(201).json({ id: result.insertId, message: 'Guardado' });
  });
});

// Endpoint para listar (ver lo guardado)
app.get('/api/personas', (_req, res) => {
  db.query('SELECT id, nombre, apellido, email, telefono, fecha_nacimiento FROM personas ORDER BY id DESC', (err, rows) => {
    if (err) return res.status(500).json({ error: 'Error en la base de datos' });
    res.json(rows);
  });
});

app.listen(PORT, () => {
  console.log(`Server running: http://localhost:${PORT}`);
});
```

> **Importante:** reemplaza `YOUR_PASSWORD` por la contraseña real del usuario `root` que configuraste en MySQL.
> (Si prefieres crear un usuario distinto, puedes hacerlo luego; para principiantes está bien usar `root` localmente).

---

## 5) Crear el formulario HTML

Crea el archivo **`public/index.html`** con este contenido:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Registro de Persona</title>
</head>
<body>
  <h1>Registro de Persona</h1>

  <!-- Enviaremos el formulario por fetch para no recargar la página -->
  <form id="personaForm">
    <div>
      <label>Nombre</label><br>
      <input type="text" name="nombre" required>
    </div>
    <div>
      <label>Apellido</label><br>
      <input type="text" name="apellido" required>
    </div>
    <div>
      <label>Email</label><br>
      <input type="email" name="email" required>
    </div>
    <div>
      <label>Teléfono (opcional)</label><br>
      <input type="text" name="telefono">
    </div>
    <div>
      <label>Fecha de nacimiento (opcional)</label><br>
      <input type="date" name="fecha_nacimiento">
    </div>
    <button type="submit">Guardar</button>
  </form>

  <p id="msg"></p>

  <script>
    const form = document.getElementById('personaForm');
    const msg = document.getElementById('msg');

    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      msg.textContent = '';

      const data = Object.fromEntries(new FormData(form).entries());

      try {
        const resp = await fetch('/api/personas', {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams(data)
        });

        const json = await resp.json();
        if (resp.ok) {
          msg.textContent = `Guardado (ID: ${json.id})`;
          form.reset();
        } else {
          msg.textContent = json.error || 'Error';
        }
      } catch {
        msg.textContent = 'Error de red';
      }
    });
  </script>
</body>
</html>
```

> Enviamos el formulario como **`application/x-www-form-urlencoded`** para que `express.urlencoded` lo lea sin configuraciones extra.

---

## 6) Ejecutar el proyecto

En **PowerShell**, dentro de la carpeta `registro-personas`:

```powershell
node server.js
```

Abre tu navegador y visita:

* Formulario: **[http://localhost:3000](http://localhost:3000)**
* Ver registros: **[http://localhost:3000/api/personas](http://localhost:3000/api/personas)**

Prueba llenar el formulario y enviar. Luego abre `/api/personas` para ver lo guardado.

---

## 7) Errores comunes y soluciones rápidas

* **`DB connection error` al iniciar `server.js`**

  * Asegúrate de que MySQL está iniciado:

    ```powershell
    net start MySQL80
    ```
  * Verifica credenciales en `server.js` (usuario/contraseña/BD).
  * Si cambiaste el puerto por defecto, ajusta `host`/`port`.

* **`ER_DUP_ENTRY` al guardar**

  * Ya existe un registro con el mismo `email` (la columna `email` es `UNIQUE`). Usa otro correo.

* **`http://localhost:3000` no carga**

  * Verifica que `node server.js` sigue corriendo en la consola (no cierres la ventana).
  * Revisa si otro programa usa el puerto 3000; si es así, cambia `PORT` en `server.js`.

* **No tienes el comando `mysql` en PowerShell**

  * Abre **MySQL Workbench** y ejecuta el SQL desde ahí, o agrega MySQL al PATH durante la instalación.

---

## 8) (Opcional) Crear usuario distinto a root para la app

En MySQL:

```sql
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'app_pass';
GRANT SELECT, INSERT, UPDATE, DELETE ON personas_db.* TO 'app_user'@'localhost';
FLUSH PRIVILEGES;
```

Luego, en `server.js` cambia:

```js
user: 'app_user',
password: 'app_pass',
```

