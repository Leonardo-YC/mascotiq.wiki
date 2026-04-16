Para gestionar los archivos multimedia sin sobrecargar la base de datos o el servidor, Mascotiq integra **UploadThing**, un servicio de almacenamiento en la nube optimizado para aplicaciones Next.js.

## Casos de Uso en Mascotiq

- **Perfiles de Mascotas:** Cuando un usuario registra a su mascota en el [Dashboard del Cliente](Dashboard-Cliente), puede subir una fotografía. UploadThing procesa la imagen y devuelve una URL segura que se almacena en la tabla `pets`.
- **Catálogo de Productos:** Los administradores pueden subir imágenes de los suplementos desde el [Panel de Administración](Panel-Admin).

## Configuración
La conexión se autoriza de forma segura mediante las variables `UPLOADTHING_SECRET` y `UPLOADTHING_APP_ID`.