<div align="center">
  <img src="https://destinity.app/brand.png" alt="Destinity" width="300" />

  <h1>Destinity</h1>

  <p><strong>Las mejores aventuras pasan sobre la marcha.</strong></p>
  <p>Planificador de rutas local-first para viajeros que quieren algo más que un destino.</p>

  <p>
    <a href="./README.md">Read in English</a> ·
    <a href="https://destinity.app">Web</a> ·
    <a href="https://github.com/pigeonposse/destinity-app/releases/latest">Última versión</a>
  </p>
</div>

## Descargas

Este repositorio solo aloja los **instaladores** de Destinity para escritorio. El
código fuente vive en un repositorio privado.

- [Última versión](https://github.com/pigeonposse/destinity-app/releases/latest)
- [Todas las versiones](https://github.com/pigeonposse/destinity-app/releases)
- [App web](https://destinity.app)

Cada release incluye:

| Plataforma        | Instaladores                |
| ----------------- | --------------------------- |
| macOS (universal) | `.dmg`                      |
| Windows (x64)     | `.msi`, `.exe`              |
| Linux (x64)       | `.deb`, `.rpm`, `.AppImage` |

Verifica los archivos descargados con `sha256sum -c SHA256SUMS.txt`.

## Seguridad

Los binarios se compilan automáticamente desde el repositorio privado en cada tag
`v*`. No subas código ni archivos manualmente: solo deben llegar los artefactos
generados por CI mediante un token con permiso de escritura limitado a este
repositorio.
