# Mi mes

Registro de gastos para celular. Sitio estático, sin dependencias ni conexión bancaria. El código no contiene presupuestos o movimientos personales. Los registros se guardan en localStorage de cada navegador y origen. No se sincronizan con GitHub ni entre dispositivos.

## Publicar en GitHub Pages

1. Sube los archivos de esta carpeta a un repositorio. No subas respaldos personales JSON, capturas ni cartolas.
2. En Settings → Pages selecciona Deploy from a branch, rama main y carpeta /(root).
3. Abre la URL que entregue GitHub en Safari. El sitio publicado es público; los registros no se envían al servidor.
4. Crea un presupuesto o usa Recuperar respaldo para importar tu JSON privado.
5. En Safari usa Compartir → Añadir a pantalla de inicio. Haz la configuración/importación desde el acceso que utilizarás a diario: Safari y la app de inicio pueden tener almacenamiento separado.

## Respaldo

Guardar respaldo descarga un JSON privado. Guárdalo en Archivos o iCloud Drive y comprueba que se descargó. Recuperar respaldo reemplaza los datos locales tras confirmación cuando hay gastos. Cambiar el origen del sitio, de navegador, de celular o borrar datos de navegación requiere recuperar el respaldo. La reserva es una asignación del presupuesto; no prueba que exista una transferencia bancaria.

## Uso

El fondo es el dinero asignado al mes, después de otros pagos ya separados. Los bolsillos no pueden superar ese fondo. El bolsillo personal se reparte en semanas de siete días, con un cierre proporcional para el resto del mes. Un respaldo puede definir montos semanales exactos. Las semanas acumulan sobrantes y descuentan excesos. Las vistas de semanas futuras son vistas del plan, no ingresos adicionales.

Los otros bolsillos muestran el saldo mensual. Los registros pueden eliminarse si hubo un error. Los textos se insertan como texto y no como HTML. La importación valida fechas reales, montos enteros, categorías, meses e IDs únicos.

## Desarrollo

Node 18+: `npm test`. Para abrir localmente sirve la carpeta con un servidor HTTP, por ejemplo `python3 -m http.server 8080`. No requiere instalación ni build. Service worker offline después de una carga HTTPS correcta. Al publicar una actualización, cambia la versión de caché en sw.js.

## Alcance

Datos locales, sin autenticación ni respaldo automático en la nube. Pruebas automatizadas de cálculos y validación; comprobar en Safari los controles, la descarga del respaldo y el acceso desde pantalla de inicio.
