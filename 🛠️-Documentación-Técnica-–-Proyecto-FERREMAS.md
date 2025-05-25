Bienvenido/a a la documentación oficial del proyecto **FERREMAS**, una solución web para la venta de productos de ferretería, desarrollada como parte del desafío de integración de plataformas.

---

## 🧩 Tecnologías Utilizadas

- **Python 3**
- **Flask** (microframework web)
- **SQLite + SQLAlchemy** (ORM)
- **Transbank WebPay Plus SDK** (integración de pagos)
- **API Banco Central de Chile** (valor del dólar)
- **Bootstrap 5** (estilos frontend)
- **Postman** (colección de pruebas)

---

## 📁 Estructura del Proyecto

```plaintext
eva2_ferremas/
├── app.py
├── database/
│   └── conexion.py
│   └── ferremas.db
├── models/
│   └── producto.py
│   └── contacto.py
├── routes/
│   └── productos.py
│   └── contacto.py
│   └── cambio.py
├── services/
│   └── pago.py
│   └── banco_central.py
├── scripts/
│   └── cargar_productos.py
│   └── exportar_sql.py
├── templates/
│   └── *.html
├── static/
│   └── (estilos, imágenes)
├── requirements.txt
└── README.md
```
🔗 Integraciones Clave

    WebPay Plus: flujo de pago completo desde el carrito hasta confirmación.

    Banco Central: consumo de valor dólar observado para conversión dinámica.

    Formulario de contacto: almacenamiento de mensajes en base de datos.

    Catálogo de productos: consulta desde API + carrito interactivo con localStorage.

📦 Archivos Exportables

    ferremas.sql: Dump de base de datos en formato plano.

✅ Estado Actual

    🔄 Proyecto funcional, probado localmente.

    📦 Preparado para empaquetar y entregar.

    📄 README completo + requerimientos técnicos listos.

