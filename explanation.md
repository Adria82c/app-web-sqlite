# 🌐 Principios de Funcionamiento del SQLite Local Browser

Esta aplicación, a pesar de operar dentro de un navegador web (client-side), simula la funcionalidad de una base de datos local y persistente (`.sqlite`). Esto se logra mediante la combinación estratégica de tecnologías que evitan las restricciones de seguridad del navegador para el acceso directo a archivos.

## 🔒 1. La Restricción Fundamental: Seguridad del Navegador

El navegador web (Chrome, Firefox, Edge, etc.) opera en un entorno de "sandbox" (caja de arena) que previene que el código JavaScript acceda o escriba directamente a archivos arbitrarios en el sistema de archivos local del usuario (por ejemplo, en `C:\Users\TuNombre\documentos\mi_db.sqlite`).

**Conclusión:** La escritura directa en un archivo local (`.sqlite`) desde JavaScript en el navegador está bloqueada por razones de seguridad inherentes a la web.

## ⚙️ 2. El Motor de la Base de Datos: sql.js

Dado que no podemos usar un motor de DB tradicional, esta aplicación utiliza una tecnología moderna:

**Tecnología:** `sql.js`

- **¿Qué es?** Es una compilación del motor de la base de datos SQLite original, adaptada para ejecutarse como WebAssembly (Wasm) dentro del navegador.
- **Funcionamiento:** Cuando inicializas la aplicación, el motor `sql.js` crea una base de datos virtual que reside enteramente en la memoria RAM de tu pestaña del navegador.
- **Ventaja:** Permite ejecutar todos los comandos estándar de SQLite (DDL y DML como `CREATE TABLE`, `INSERT`, `SELECT`, etc.) usando JavaScript.

## 💾 3. La Persistencia: IndexedDB

Dado que la base de datos de `sql.js` está solo en memoria, se perdería al recargar o cerrar la pestaña. Para lograr la persistencia, usamos IndexedDB:

**Tecnología:** IndexedDB

- **¿Qué es?** Es la API de almacenamiento de datos estructurados del navegador, diseñada para grandes volúmenes de datos.

### Función de Guardado:

- Cuando se ejecuta un comando SQL que modifica la DB (`CREATE`, `INSERT`, `UPDATE`, etc.), la función `db.export()` de `sql.js` convierte la base de datos completa de memoria en un array binario de bytes (`Uint8Array`).
- Este array binario se guarda en IndexedDB bajo una clave específica.

### Función de Carga:

Al iniciar la aplicación (`initSqlite`), primero intenta recuperar el array binario de IndexedDB. Si existe, lo usa para inicializar el motor `sql.js`, restaurando el estado exacto de la base de datos guardada.

## 📥 4. Simulación de Archivos (Descargar/Cargar)

Los botones de gestión de archivos permiten interactuar con archivos `.sqlite` reales en tu sistema, actuando como puentes:

- **Descargar (.sqlite):** Exporta el array binario de la DB en memoria y utiliza la API Blob y un enlace temporal (`<a>` tag) para forzar al navegador a descargarlo como un archivo físico.
- **Cargar (.sqlite):** Utiliza un `FileReader` para leer un archivo `.sqlite` que el usuario selecciona. Convierte ese archivo de nuevo en un array binario y lo pasa a `sql.js` para inicializar la base de datos, sobrescribiendo el estado actual y guardándolo en IndexedDB.

## 🧪 5. Flujo de Trabajo y Comandos de Prueba

Sigue estos comandos para probar la funcionalidad de la base de datos y su persistencia.

### A. Crear y Llenar Datos

| Paso | Comando SQL | Objetivo |
|------|-------------|----------|
| **1. Crear Tabla** | `CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL, precio REAL, stock INTEGER);` | Crea una tabla con campos numéricos y de texto. |
| **2. Insertar 1** | `INSERT INTO productos (nombre, precio, stock) VALUES ('Laptop', 1200.50, 10);` | Agrega un primer registro. |
| **3. Insertar 2** | `INSERT INTO productos (nombre, precio, stock) VALUES ('Monitor', 350.99, 25);` | Agrega un segundo registro. |
| **4. Insertar 3** | `INSERT INTO productos (nombre, precio, stock) VALUES ('Teclado', 75.00, 50);` | Agrega un tercer registro. |

### B. Consultar y Modificar Datos

| Paso | Comando SQL | Objetivo |
|------|-------------|----------|
| **5. Consultar** | `SELECT * FROM productos WHERE stock > 15;` | Muestra solo los productos con más de 15 unidades en stock. |
| **6. Modificar** | `UPDATE productos SET precio = 1250.00 WHERE nombre = 'Laptop';` | Actualiza el precio del producto 'Laptop'. |
| **7. Consultar (otra vez)** | `SELECT * FROM productos;` | Muestra todos los datos para verificar el precio actualizado. |
| **8. Borrar** | `DELETE FROM productos WHERE stock < 20;` | Borra el registro de Laptop. |
| **9. Consultar (final)** | `SELECT * FROM productos;` | Muestra los registros restantes (Monitor y Teclado). |

### C. Probar Persistencia (Prueba Clave)

1. **Recarga el navegador (F5):** Esto simula cerrar y volver a abrir la aplicación.

2. **Ejecuta la última consulta (Paso 9):**
   ```sql
   SELECT * FROM productos;
   ```

3. **Verificación:** Si la aplicación funciona correctamente, deberías ver los dos registros restantes (Monitor y Teclado), confirmando que la base de datos se cargó exitosamente desde IndexedDB.

---

## 📝 Resumen

La base de datos es un objeto en memoria (`sql.js`), y su estado se sincroniza automáticamente con el almacenamiento persistente del navegador (IndexedDB) para asegurar que los datos no se pierdan.