---

## ❓ Preguntas Frecuentes (FAQ)

### 📌 ¿Puedo correr este proyecto sin conexión a internet?
Sí, todos los productos y vistas están precargados. Sin embargo, para acceder al valor del dólar (vía Banco Central) o integrar WebPay Plus, necesitarás conexión.

---

### 🧪 ¿Qué endpoints están disponibles para prueba?
- `/productos` → GET de productos en formato JSON.
- `/valor-dolar` → GET del valor del dólar actualizado.
- `/contacto-form` → formulario HTML de contacto.
- (Revisar colección de Postman incluida)

---

### 🗂️ ¿Dónde están los mensajes enviados por contacto?
Los mensajes se almacenan en la tabla `contactos` de la base de datos SQLite (`ferremas.db`) pero puedes consultarlos en /mensajes.

---

### 💳 ¿Se puede simular un pago completo con WebPay?
Sí, usando las credenciales de integración oficial de Transbank (modo test) y siguiendo el flujo de compra desde `/catalogo` → `/carrito` → `/resumen-pago`.

---

### 🧰 ¿Cómo se agregan nuevos productos?
Puedes modificar y ejecutar el script `scripts/cargar_productos.py` o conectarte a la base de datos `ferremas.db` directamente y usar SQL.

---

### ⚠️ ¿Qué hacer si el botón "Pagar con WebPay" está deshabilitado?
Verifica que el carrito tenga al menos un producto agregado. El botón se activa dinámicamente si hay contenido.

---

### 📄 ¿Dónde está el script para exportar la base de datos?
En `scripts/exportar_sql.py`. Este genera `ferremas.sql`, una versión en texto plano del esquema y datos actuales.

---

### 🤖 ¿Fue este proyecto hecho con ayuda de inteligencia artificial?
Sí, se utilizó IA como asistente técnico para depurar el código, bajo estructura, documentación, supervisión y toma de decisiones propias de la desarrolladora.
