# PHANTOM AUDIO — LIVE CONTROL

Centro de operaciones digital para Phantom Audio, con sede en San Patricio del Chañar, Neuquén.

## Módulos incluidos

- **Inicio:** indicadores de agenda, inventario y tareas de montaje.
- **Eventos:** alta, edición, búsqueda, estados, cliente, lugar, fecha y contacto.
- **Clientes:** registro reutilizable de productores, instituciones, empresas y particulares.
- **Presupuestos:** conceptos, cantidades, precios, descuentos, cálculo automático del total, estados e impresión.
- **Órdenes de trabajo:** cliente, evento asociado, fecha, responsable, alcance y seguimiento operativo.
- **Equipamiento:** inventario con categoría, marca, modelo, código y estado.
- **Mantenimiento:** historial de revisiones y reparaciones, costos, estado y actualización del estado del equipo en reparaciones.
- **Canales / Patch list:** canales por evento, fuente, micrófono/DI, phantom 48V, monitor y notas.
- **Checklist:** secuencia de preparación, montaje, prueba, desmontaje y control final por evento.
- **Escenario:** organizador visual de posiciones por evento.
- **Informes y respaldo:** exportación e importación JSON e impresión.

## Publicación en GitHub Pages

1. Abrir **Settings → Pages** en este repositorio.
2. En **Build and deployment**, elegir **Deploy from a branch**.
3. Seleccionar la rama **main** y la carpeta **/(root)**.
4. Guardar. GitHub publicará el sitio en la URL que indique esa pantalla.

## Uso y datos

- No requiere instalación ni cuenta de usuario.
- Los datos se guardan en el navegador del dispositivo mediante localStorage.
- El service worker guarda el núcleo de la web para abrirla sin conexión después de la primera visita en línea.
- Descargar respaldos JSON periódicamente. El archivo se puede importar en otro dispositivo.
- No hay sincronización automática entre teléfonos y computadoras.
- No almacenar contraseñas, datos bancarios ni información sensible.
- Los presupuestos son herramientas de cálculo y registro: revisar impuestos, condiciones comerciales, costos reales y alcance antes de enviarlos al cliente.
- La impresión abre una vista imprimible del documento; el usuario puede guardarla como PDF desde el navegador.

## Importante para el trabajo técnico

Las listas de montaje son una guía general. Las decisiones de seguridad eléctrica, carga estructural, rigging, límites de potencia, protección auditiva, diseño de PA y ajuste de sistemas deben verificarse con personal competente, documentación del fabricante y mediciones reales. El organizador visual de escenario no está a escala ni calcula cobertura acústica. La app no reemplaza un software de predicción acústica, gestión de RF ni medición profesional.

## Próximas mejoras recomendadas

1. Asignación de equipos a eventos con control de salida y devolución.
2. Fichas técnicas, fotografías y etiquetas QR para cada equipo.
3. Plantillas de riders por tipo de espectáculo.
4. Checklist personalizable por Phantom Audio.
5. Costos internos, anticipos, pagos y rentabilidad por trabajo.
6. Sincronización multi-dispositivo mediante una base de datos y autenticación, si Phantom Audio la necesita.

---
**PHANTOM AUDIO · LIVE CONTROL**  
Herramienta de trabajo · San Patricio del Chañar
