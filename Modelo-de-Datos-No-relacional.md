## Modelado de Datos

El sistema implementa una arquitectura de persistencia híbrida para optimizar el rendimiento y garantizar tanto la consistencia transaccional como la flexibilidad en el manejo de datos no estructurados. A continuación, se detalla la estructura de la capa no relacional.

### Modelo de Base de Datos No Relacional (MongoDB)
De acuerdo con los lineamientos de la cátedra, se adopta un enfoque de persistencia híbrida utilizando **MongoDB Atlas**[cite: 94]. Su implementación se justifica para el almacenamiento flexible de información no estructurada, la ingesta de metadatos de archivos multimedia pesados y el registro continuo de trazas de auditoría técnica en tiempo real, garantizando la trazabilidad sin penalizar el rendimiento del motor transaccional primario (PostgreSQL). Con esto se da cumplimiento a las **US-19** y **US-20** del Product Backlog.

#### A. Colección: `auditoria_estados_ot`
Esta colección registra el historial y la trazabilidad exacta de las transiciones de estado que sufre una Orden de Trabajo (OT) a lo largo de su ciclo de vida, permitiendo capturar datos dinámicos de los eventos asíncronos.

* **Estructura del Documento (Ejemplo JSON):**
```json
{
  "_id": "ObjectId",
  "orden_trabajo_id": 1045,
  "estado_anterior": "EN_PRESUPUESTO",
  "estado_nuevo": "APROBADO",
  "cambiado_por_usuario_id": 44, 
  "fecha_cambio": "2026-06-11T15:30:00Z",
  "canal_origen": "Portal Cliente (WebSockets)",
  "detalles_adicionales": {
    "ip_origen": "190.137.42.10",
    "comentario_cliente": "Aprobado, por favor utilicen repuestos originales."
  }
}
```
-- 
### Descripción de Campos Críticos:

* orden_trabajo_id: Vinculación lógica con la entidad transaccional gestionada en PostgreSQL.  
* canal_origen: Identifica si el cambio fue provocado de forma asíncrona mediante el protocolo WebSockets en el Portal del Cliente o por persistencia clásica HTTP.  
* detalles_adicionales: Subdocumento polimórfico que permite almacenar comentarios variables e información de red según la naturaleza del evento.


-----


#### B. Colección: `adjuntos_diagnostico`

Almacena las referencias lógicas y los metadatos dinámicos de los registros visuales y fotografías de diagnóstico que los técnicos mecánicos cargan desde la fosa del taller.  

Estructura del Documento (Ejemplo JSON):

```json
{
  "_id": "ObjectId",
  "orden_trabajo_id": 1045,
  "cargado_por_tecnico_id": 12,
  "fecha_carga": "2026-06-11T11:15:00Z",
  "url_secure_cdn": "[https://res.cloudinary.com/fccapp/image/upload/v12345/ot_1045_pastillas.jpg](https://res.cloudinary.com/fccapp/image/upload/v12345/ot_1045_pastillas.jpg)",
  "metadata_imagen": {
    "size_bytes": 142050,
    "format": "jpg",
    "etiqueta_diagnostico": "Frenos delanteros desgastados",
    "compresión_automatica": true
  }
}
```


--


### Descripción de Campos Críticos:

* url_secure_cdn: Enlace HTTPS directo al servicio de almacenamiento e infraestructura cloud externa (Cloudinary).  

* metadata_imagen: Estructura flexible que documenta el peso, formato y si el archivo pasó exitosamente por los scripts de compresión automática del backend para la mitigación del impacto ambiental en el ancho de banda