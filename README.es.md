# Unstable Forms

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25393263.svg)](https://doi.org/10.5281/zenodo.25393263)

*Unstable Forms* (Formas inestables) es una serie abierta de shaders GLSL interactivos de **José Antonio Vertedor-Romero**
(VertexZenit:DigitalNode). Se turnan en la portada de <https://vertexzenit-digitalnode.github.io/>.

[English version](README.md)

| DataGEO | Interval |
|---|---|
| ![DataGEO](images/datageo.jpg) | ![Interval](images/interval.jpg) |

## Las obras

**DataGEO** (2026). Un vidrio poliédrico (tetraedro, octaedro, cubo, icosaedro, dodecaedro) lleno de una
niebla volumétrica, con ecos de alambre retardados y una malla interior. Se escribió como GLSL TOP para
TouchDesigner, donde lo mueve el análisis de audio. Esta es la versión WebGL2, más ligera, que responde al ratón.

**Interval** (2026). Un sólido reducido a cortes finos y equidistantes sobre fondo negro. Cada clic lo
convierte en el sólido siguiente y lo rompe un instante: bandas desgarradas, bloques cuantizados, canales
separados. Los cortes se leen en color de uno en uno, como un registro de escaneo.

## Verlos

Necesitan un servidor web local, porque la página carga los shaders como archivos:

```
python -m http.server
```

Después abre <http://localhost:8000/?shader=datageo> o <http://localhost:8000/?shader=interval>.
Arrastra para girar; haz clic para cambiar la forma. Si el sistema tiene activado «reducir movimiento», no arrancan.

## Archivos

- `src/datageo.frag`, `src/interval.frag`: los shaders (GLSL ES 3.00).
- `src/host.js`: los dibuja con WebGL2 y convierte arrastres, velocidad y clics en uniforms.
- `src/shaders.json`: la lista de shaders.
- `index.html`: la página de demostración.

## Autoría y uso de IA

- **José Antonio Vertedor-Romero**: autoría. Concepto, diseño y código original de DataGEO en TouchDesigner;
  dirección de Interval.
- **Claude Code (Anthropic)**: herramienta de IA generativa usada como codesarrollador, para el código y la
  versión WebGL de DataGEO y para el código de Interval.

## Cita

Vertedor-Romero, J. A. (2026). *Unstable Forms* (versión 1.0.0) [Software]. Zenodo.
<https://doi.org/10.5281/zenodo.25393263>
Ver `CITATION.cff`.

## Licencia

Código: [MIT](LICENSE). Textos e imágenes: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).
