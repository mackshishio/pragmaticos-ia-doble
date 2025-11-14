# Esquema Directus – Pragmáticos

## Colección: tickets
- id (PK)
- user_created, date_created
- equipo
- titulo
- descripcion
- estado (relación Many-to-One → tickets_estados)
- diagnostico
- costo_materiales
- costo_mano_obra
- costos_adicionales
- costo_total
- fecha_apertura
- fecha_cierre
- responsable
- evidencias
- usuario_asignado
- comentarios
- ticket_code
- aprobado
- valor_total
- cliente

## Colección: tickets_estados
- id
- nombre
- codigo
- es_terminal (bool)
- orden (int)
- descripcion
- color

## Colección: historial
(Pendiente de ajustar con ChatGPT:
 ticket, tipo_evento, detalle, estado_anterior, estado_nuevo, visible_para_cliente, metadata, etc.)
