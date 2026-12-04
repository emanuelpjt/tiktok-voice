# Voz argentina para TikTok

Genera un MP3 con voz argentina (Tomás o Elena, voces neuronales de Microsoft) a partir del texto de `guion.txt`, más un archivo de subtítulos `.srt`.

## Cómo usarlo

1. Editá `guion.txt` desde GitHub (ícono del lápiz), pegá el guion y guardá con **Commit changes**.
2. Andá a la pestaña **Actions**. En un minuto aparece una ejecución de "Generar audio".
3. Cuando tenga el tilde verde, entrá y bajá al final de la página: en **Artifacts** está `audio`. Se descarga un .zip con `audio.mp3` y `subtitulos.srt`.

Para elegir voz o velocidad: **Actions → Generar audio → Run workflow**, elegí las opciones y ejecutá.

## Consejos para el texto

- Escribí los números como se dicen: "dos mil quince", "dieciséis coma ocho por ciento".
- Las siglas que se deletrean, separadas: "pe te ese".
- Un punto genera una pausa corta; un salto de línea, una pausa algo más larga.

## Aviso

Usa el servicio de lectura en voz alta de Microsoft Edge a través de la librería libre `edge-tts`. No es un servicio oficial para desarrolladores: es gratis, pero Microsoft lo puede cambiar o cortar sin aviso.
