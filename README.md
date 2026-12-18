# Background remover

Free background remover that runs entirely in your browser. Images are never uploaded: the AI model runs locally via WebAssembly.

Live: https://fabiometa7.github.io/background-remover/

- Drop, choose or paste one or more images
- Download as transparent PNG, or on white, black or a custom colour
- No account, no limits, no watermark

Built with [@imgly/background-removal](https://github.com/imgly/background-removal-js) (AGPL-3.0). The first image downloads the model (about 40-80 MB) once; the browser caches it afterwards.

License: AGPL-3.0, matching the library it uses.
