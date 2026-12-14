<p align="center">
  <img src="assets/banner.svg" alt="Vacancol. Buscador de vacantes con IA y postulación asistida. Búsqueda a las 8:00, 13:00 y 17:00, hora de Bogotá." width="100%">
</p>

<p align="center">
  <img src="assets/badge-n8n.svg" alt="Stack: n8n" height="28">
  <img src="assets/badge-postgresql.svg" alt="Stack: PostgreSQL" height="28">
  <img src="assets/badge-ia.svg" alt="Stack: IA" height="28">
  <img src="assets/badge-produccion.svg" alt="Estado: En producción" height="28">
  <a href="https://cortechcol.com/vacancol-demo/"><img src="assets/badge-demo.svg" alt="Demo en vivo" height="28"></a>
</p>

# Vacancol

Buscador de vacantes con IA y postulación asistida. Proyecto propio de [Cortech](https://cortechcol.com).

> **Código fuente privado · Showcase**
>
> Este repositorio presenta el producto. El código de producción permanece en un servidor privado y no se publica aquí.

## Qué es

Vacancol analiza la hoja de vida con IA, revisa los portales de empleo tres veces al día y trae las ofertas que mejor encajan con el perfil, de cualquier área. La persona elige los filtros, recibe el aviso al correo y la postulación sale desde su Gmail cuando la aprueba.

En [cortechcol.com](https://cortechcol.com/) aparece en la sección **Búsqueda de empleo**, con el panel de vacantes y las etiquetas n8n, PostgreSQL y empleo. El panel analiza el CV con IA y reúne las ofertas que encajan con el perfil.

## Problema que resuelve

Buscar empleo exige recorrer varios portales, comparar cada aviso con la experiencia propia y postular de uno en uno. Las mismas ofertas se repiten y algunos avisos conviene frenarlos antes de enviar la hoja de vida.

Vacancol junta esa revisión en un solo panel: arma el perfil desde la hoja de vida, pone un puntaje de encaje, quita las repetidas, bloquea las ofertas sospechosas y deja en la persona la decisión de postular.

## Funcionalidades clave

Publicadas en el portafolio y en la [demo](https://cortechcol.com/vacancol-demo/):

- Lectura de la hoja de vida con IA: perfil, experiencia y cargo que se busca.
- Búsqueda automática a las **8:00, 13:00 y 17:00**, hora de Bogotá.
- Puntaje de encaje y motivos de cada vacante.
- Filtros de modalidad (remoto, híbrido, presencial), ciudad y cargos de interés.
- Búsqueda por cargo, empresa o ciudad.
- Eliminación de ofertas repetidas.
- Alerta anti-estafa: bloquea ofertas sospechosas y marca las que hay que revisar antes de aplicar.
- Aviso por correo cuando llegan vacantes nuevas que encajan con el perfil.
- Carta por oferta, editable antes de enviar, con la hoja de vida adjunta en PDF.
- Postulación desde Gmail, solo con aprobación, o carta lista para pegar en el portal de la empresa.
- Estados en el panel: por aprobar, aplicada, respondida, entrevista, rechazada, descartada y no disponible.
- Clasificación de las respuestas de las empresas: entrevistas, pruebas y rechazos.

La demo agrupa las fuentes en bolsa de empleo, red profesional, portal remoto y web de empresas. Los conteos de esa pantalla son datos de ejemplo.

## Cómo funciona

1. Analiza la hoja de vida con IA y entiende el perfil, la experiencia y el cargo que se busca.
2. Tres veces al día revisa los portales de empleo y trae las mejores ofertas, con un puntaje de encaje.
3. La persona elige los filtros: modalidad, ciudad y cargos. El flujo quita las repetidas y bloquea las ofertas sospechosas.
4. Avisa por correo cuando llegan vacantes nuevas que encajan con el perfil.
5. Prepara la carta de cada oferta y aplica desde Gmail solo cuando hay aprobación.
6. Vigila el correo y clasifica las respuestas: entrevistas, pruebas y rechazos.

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

El detalle del recorrido está en [docs/arquitectura.md](docs/arquitectura.md). El diagrama usa solo piezas nombradas en el portafolio y en la demo.

## Stack

| Pieza | Papel publicado |
| --- | --- |
| n8n | Proyecto propio con n8n. La demo publica el horario de las tres búsquedas. |
| PostgreSQL | Base de datos con la que el portafolio etiqueta a Vacancol. |
| IA | Lee la hoja de vida, puntúa el encaje, prepara la carta y apoya la alerta anti-estafa. |
| Panel web | Filtros, estados y aprobación de cada postulación. |
| Correo | Aviso de vacantes nuevas y lectura de las respuestas de las empresas. |
| Gmail | Envía la postulación a la dirección de la vacante, solo con aprobación. |

## Demo en vivo

[Abrir la demo de Vacancol](https://cortechcol.com/vacancol-demo/)

La página pública usa vacantes, empresas y personas de ejemplo. El envío de correo y la apertura de portales están desactivados. Los cambios se guardan solo en ese navegador.

En el portafolio hay un recorrido en video de 1:14: [ver el video](https://cortechcol.com/_assets/videos/vacancol.mp4). El sitio lo resume así: filtros, aplicar en un clic y alerta anti-estafa.

## Capturas

<p align="center">
  <img src="assets/demo.gif" alt="Demo pública de Vacancol: resumen de la última búsqueda, fuentes y filtros de ciudad, modalidad y estado." width="380">
</p>

<p align="center"><i>Demo pública del panel. Los conteos del recorrido son datos de ejemplo.</i></p>

## Autor

**Nicolás Cortés Oviedo** · Bogotá, Colombia

- Sitio: [cortechcol.com](https://cortechcol.com)
- LinkedIn: [nicolas-cortes-oviedo](https://www.linkedin.com/in/nicolas-cortes-oviedo)
- Correo: [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)

[Volver al perfil en GitHub](https://github.com/Nicoviedo68)

---

Código fuente privado · Showcase
