# PHANTOM AUDIO — LIVE CONTROL

Centro de operaciones digital para Phantom Audio, con sede en San Patricio del Chañar, Neuquén.

## Qué incluye esta primera versión

- **Inicio:** resumen de eventos, inventario y estado de montaje.
- **Eventos:** alta, edición, búsqueda, estados y datos de contacto.
- **Equipamiento:** inventario con categoría, marca, modelo, código y estado.
- **Canales / Patch list:** canales por evento, fuente, micrófono/DI, phantom 48V, monitor y notas.
- **Checklist:** lista de preparación, montaje, prueba, desmontaje y control final.
- **Escenario:** organizador visual de posiciones y elementos por evento.
- **Informes y respaldo:** exportación e importación JSON e impresión.

## Publicación en GitHub Pages

1. Abrir **Settings → Pages** en este repositorio.
2. En **Build and deployment**, elegir **Deploy from a branch**.
3. Seleccionar la rama **main** y la carpeta **/(root)**.
4. Guardar. GitHub publicará el sitio en la URL que indique esa pantalla.

## Uso y datos

- No requiere instalación ni cuenta de usuario.
- Los datos se guardan en el navegador del dispositivo mediante localStorage.
- La aplicación incluye un service worker para almacenar el núcleo de la web y permitir abrirla sin conexión después de la primera visita en línea.
- Usar **Informes y respaldo → Descargar respaldo** con frecuencia. El archivo JSON se puede importar en otro dispositivo.
- La primera versión no sincroniza automáticamente entre teléfonos y computadoras.
- No almacenar contraseñas, datos bancarios ni información sensible de clientes.

## Importante para el trabajo técnico

Las listas de montaje son una guía general. Las decisiones de seguridad eléctrica, carga estructural, rigging, límites de potencia, protección auditiva, diseño de PA y ajuste de sistemas deben verificarse con personal competente, documentación del fabricante y mediciones reales. El organizador visual de escenario no está a escala ni calcula cobertura acústica.

## Próximas mejoras recomendadas

1. Fotografías de equipos y códigos QR.
2. Asignación de equipos a un evento y control de devolución.
3. Plantillas de riders por tipo de espectáculo.
4. Checklist personalizable por Phantom Audio.
5. Exportación PDF con identidad gráfica y datos comerciales confirmados.
6. Sincronización multi-dispositivo mediante una base de datos y autenticación, si Phantom Audio la necesita.

---
**PHANTOM AUDIO · LIVE CONTROL**  
Herramienta de trabajo · San Patricio del Chañar
