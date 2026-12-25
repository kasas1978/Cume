# CUME

PWA estática sobre la prestación por cuidado de menores con cáncer u otra enfermedad grave (Real Decreto 957/2026, se aplica desde el 05/01/2027). No es oficial. `index.html` es toda la app; `lib/minisearch.min.js`, el buscador.

## Reglas comunes (iguales en todos los repositorios; 25/12/2026)

### Cómo trabajar
- Responde en español, directo y sin tecnicismos. Sin preámbulos, sin contar los pasos y sin resumen final: solo el resultado y las dudas.
- Lee antes de escribir y no releas lo que no ha cambiado.
- Edita solo lo que cambia; no reescribas archivos enteros ni repitas código sin cambios.
- No decidas por tu cuenta: pregunta antes y da todas las opciones de una vez, con pros y contras.
- Si ves un error, un riesgo o una idea excesiva, dilo claramente.
- Prueba antes de dar algo por terminado. Si no puedes probarlo, dilo.

### Publicar
- `main` es lo publicado: GitHub Pages lo sube solo.
- No subas ni fusiones nada en `main` sin confirmación expresa del propietario. Antes di repositorio y rama.
- En cada cambio de la app sube la versión y la caché (abajo se dice dónde); si no, no sale el aviso «Actualizar».
- Nunca guardes contraseñas ni tokens en el repositorio.
- El repositorio es público: en `CLAUDE.md`, `NOTAS.md` y los commits, ni datos personales ni nada de documentos internos.

### Botón atrás
- Desde cualquier menú, ventana o subpantalla vuelve a la pantalla anterior; nunca cierra la app.
- Solo se sale desde la pantalla de inicio y con un aviso. En web: `history.pushState` + `popstate`.

### Contenido
- No inventes nada. No resumas quitando cosas: explicación punto por punto, texto literal aparte y avisar de lo que no se incluya.
- Si cambia una norma, actualiza el texto literal y la explicación.

## Versión
- Sube `const VERSION='x.y'` en `index.html` (no cambies ese formato: lo lee el aviso de actualización) y `cume-vN` en `sw.js`.

## Datos en `index.html`
- `EN`: listado de enfermedades del anexo I, por grupos. Se numeran solas según su orden en la lista.
