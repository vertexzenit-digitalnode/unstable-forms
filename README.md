# Unstable Forms

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25393263.svg)](https://doi.org/10.5281/zenodo.25393263)

*Unstable Forms* is a growing series of interactive GLSL shaders by **José Antonio Vertedor-Romero**
(VertexZenit:DigitalNode). They take turns on the home page of <https://vertexzenit-digitalnode.github.io/>.

[Versión en español](README.es.md)

| DataGEO | Interval |
|---|---|
| ![DataGEO](images/datageo.jpg) | ![Interval](images/interval.jpg) |

## The works

**DataGEO** (2026). A polyhedral glass (tetrahedron, octahedron, cube, icosahedron, dodecahedron)
filled with a raymarched haze, with delayed wireframe echoes and an inner mesh. It was written as a
GLSL TOP for TouchDesigner, where audio analysis drives it. This is the lighter WebGL2 version, driven
by the pointer.

**Interval** (2026). A solid reduced to evenly spaced hairline slices on a black ground. Each click
turns it into the next solid and breaks it for a moment: torn bands, quantised blocks, split channels.
One slice at a time is read out in colour, like a scanning register.

## See them

They need a local web server, because the page loads the shaders as files:

```
python -m http.server
```

Then open <http://localhost:8000/?shader=datageo> or <http://localhost:8000/?shader=interval>.
Drag to rotate; click to change the shape. With "reduce motion" turned on in the system, they do not start.

## Files

- `src/datageo.frag`, `src/interval.frag`: the shaders (GLSL ES 3.00).
- `src/host.js`: draws them with WebGL2 and turns drags, speed and clicks into uniforms.
- `src/shaders.json`: the list of shaders.
- `index.html`: the demo page.

## Authorship and use of AI

- **José Antonio Vertedor-Romero**: author. Concept, design and the original TouchDesigner code of DataGEO;
  direction of Interval.
- **Claude Code (Anthropic)**: generative AI tool used as co-developer, for the code and the WebGL port of
  DataGEO and for the code of Interval.

## Cite

Vertedor-Romero, J. A. (2026). *Unstable Forms* (version 1.0.0) [Software]. Zenodo.
<https://doi.org/10.5281/zenodo.25393263>
See `CITATION.cff`.

## Licence

Code: [MIT](LICENSE). Texts and images: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
