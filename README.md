# Mi punto de venta fast — Android

Proyecto inicial Android nativo para una ferretería, con interfaz Jetpack Compose y persistencia de productos/ventas mediante Room (SQLite).

## Requisitos
- Android Studio Ladybug o posterior.
- JDK 17.
- Android SDK 35.
- Conexión a Internet la primera vez para descargar dependencias Gradle.

## Abrir y ejecutar
1. Descomprime el ZIP.
2. Abre la carpeta `mi_punto_de_venta_fast` desde Android Studio.
3. Espera la sincronización de Gradle.
4. Conecta un teléfono Android con depuración USB o crea un emulador.
5. Pulsa Run.

## Generar APK
En Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
El APK de depuración normalmente queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Estado de esta entrega
- Inventario y ventas con base de datos local Room.
- Cálculo de costo y ganancia bruta de ventas.
- Pantallas de caja y reportes iniciales.
- Moneda PEN.
- Sin integración de impresora todavía.

## Pendiente antes de usar en un negocio real
- Persistir caja y movimientos con Room.
- Transacciones atómicas de venta e inventario.
- Autenticación y roles.
- Anulación/devolución y auditoría.
- Exportación/backup y restauración.
- Ticket digital y posterior impresión Bluetooth ESC/POS.
- Pruebas de cálculos, stock, cierres y concurrencia.
- Revisar datos tributarios y comprobantes electrónicos SUNAT: este prototipo no emite comprobantes electrónicos ni reemplaza un sistema autorizado.
