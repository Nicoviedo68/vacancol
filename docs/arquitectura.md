# Arquitectura de Vacancol

> **Código fuente privado · Showcase**
>
> Esta nota describe el recorrido publicado en [cortechcol.com](https://cortechcol.com/) y en la [demo](https://cortechcol.com/vacancol-demo/). No incluye código, credenciales ni la infraestructura del servidor.

## Piezas

| Pieza | Qué hace, según lo publicado |
| --- | --- |
| Hoja de vida | Entra al análisis. La IA saca el perfil, la experiencia y el cargo que se busca. |
| Portales de empleo | Se revisan tres veces al día. En la demo las fuentes se ven como bolsa de empleo, red profesional, portal remoto y web de empresas. |
| n8n | El portafolio presenta Vacancol como un proyecto propio con n8n e IA. |
| IA | Puntúa el encaje, explica los motivos, redacta la carta y apoya la alerta anti-estafa. |
| PostgreSQL | Etiqueta de base de datos del proyecto en el portafolio. |
| Panel de vacantes | Filtros, búsqueda, estados y la acción de postular, descartar o marcar una oferta como no disponible. |
| Correo | Avisa las vacantes nuevas y es el canal que se vigila para clasificar respuestas. |
| Gmail | Sale la postulación hacia la dirección de la vacante, solo después de la aprobación. |

## Recorrido

1. La persona entrega la hoja de vida. La IA la lee y deja un perfil: experiencia y cargo buscado.
2. A las **8:00, 13:00 y 17:00** (hora de Bogotá) se revisan los portales de empleo.
3. Cada oferta queda con un puntaje de encaje y con los motivos. Las repetidas se quitan. Las sospechosas se bloquean con la alerta anti-estafa; otras quedan marcadas para revisar antes de aplicar.
4. El resultado llega al panel. Ahí se filtra por modalidad (remoto, híbrido, presencial), ciudad y cargo, y se puede buscar por cargo, empresa o ciudad.
5. Cuando aparecen vacantes nuevas que encajan, sale un aviso por correo.
6. Para cada oferta hay una carta editable. Si la postulación es por correo, la hoja de vida va adjunta en PDF y el envío sale del Gmail de la persona **solo cuando ella lo aprueba**. Si la oferta se gestiona en el portal de la empresa, la carta queda lista para pegar y el panel permite marcarla como aplicada.
7. El correo se sigue vigilando. Las respuestas se clasifican en entrevistas, pruebas y rechazos.
8. El panel guarda el estado: por aprobar, aplicada, respondida, entrevista, rechazada, descartada o no disponible. Descartar una vacante la saca de los pendientes y no se vuelve a sugerir.

```mermaid
flowchart LR
  CV["Hoja de vida"]
  Portales["Portales de empleo"]
  N8N["n8n · 8:00, 13:00 y 17:00"]
  IA["IA · perfil, puntaje, carta y anti-estafa"]
  DB[("PostgreSQL")]
  Panel["Panel de vacantes"]
  Correo["Aviso por correo"]
  Gmail["Gmail · envío con aprobación"]
  Resp["Respuestas · entrevista, prueba, rechazo"]

  CV --> IA
  Portales --> N8N
  N8N --> IA
  IA --> DB
  DB --> Panel
  N8N --> Correo
  Panel --> Gmail
  Resp --> N8N
```

```mermaid
sequenceDiagram
  participant Persona
  participant Portales as Portales de empleo
  participant N8N as n8n
  participant IA
  participant DB as PostgreSQL
  participant Panel as Panel de vacantes
  participant Gmail

  Persona->>IA: Hoja de vida
  Portales->>N8N: Revisión a las 8:00, 13:00 y 17:00
  N8N->>IA: Ofertas para puntuar, filtrar y redactar
  IA->>DB: Perfil, puntaje, carta y alerta anti-estafa
  DB->>Panel: Vacantes con estado
  N8N->>Persona: Aviso por correo
  Persona->>Panel: Aprueba la postulación
  Panel->>Gmail: Envío a la dirección de la vacante
  N8N->>Panel: Clasifica entrevista, prueba o rechazo
```

## Compuerta de aprobación

La regla publicada en la demo es explícita: la búsqueda corre sola y **nada se envía sin aprobación**. Confirmar arma el mensaje desde Gmail hacia la dirección de la vacante. La carta se puede editar antes. Cerrar el cuadro devuelve al panel sin enviar.

La otra salida es manual: abrir el portal de la empresa, pegar la carta y volver al panel para dejar la vacante como aplicada.

## La demo pública

[cortechcol.com/vacancol-demo/](https://cortechcol.com/vacancol-demo/) es una demo con vacantes, empresas y personas de ejemplo.

- No envía correos.
- No abre portales.
- Los cambios se guardan solo en el navegador.
- Hay versión en español y en inglés.
- Se puede reiniciar.

Los números del resumen de búsqueda (ofertas leídas, relevantes, duplicadas, bloqueadas) pertenecen a esos datos de ejemplo. Este repositorio no los trata como métricas de operación.

El portafolio también publica un video de 1:14, [vacancol.mp4](https://cortechcol.com/_assets/videos/vacancol.mp4), resumido como filtros, aplicar en un clic y alerta anti-estafa.

## Qué queda fuera de esta nota

No hay diagrama de red, nombres de host, rutas de servidor ni detalle de flujos que no esté en las páginas públicas. El modelo de IA no se nombra aquí porque el portafolio de Vacancol no publica cuál es.

## Fuentes

- [cortechcol.com](https://cortechcol.com/), sección Búsqueda de empleo.
- [Demo de Vacancol](https://cortechcol.com/vacancol-demo/).
- [Video del recorrido](https://cortechcol.com/_assets/videos/vacancol.mp4).
