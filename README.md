# Sistemas expertos — 3er parcial

**Saulo Jaziel Tejeda Valle · 23310404 · CETI**

Este repositorio contiene la extensión funcional del [motor del segundo parcial](https://github.com/saulotejedaxd/Sistemas_expertos_P2/tree/main/version_final), incluida su versión original, el análisis de reglas en español, los árboles semánticos y las nuevas funciones del tercer parcial.

## Empezar

Abre **[3er-parcial/README.md](3er-parcial/README.md)**. Para Windows: descarga el repositorio ZIP, descomprímelo, entra en `3er-parcial` y ejecuta `Iniciar_Saulo.bat`. Para una demostración que no altere la base original, ejecuta `Demo_Saulo.bat`.

Incluye encadenamiento hacia adelante, encadenamiento hacia atrás con trazas, interfaz de voz opcional (SpeechRecognition, PyAudio, pyttsx3), base JSON original, modelos SAT/tableaux, pruebas automáticas y [guion del video](3er-parcial/GUION_VIDEO_2-3_MIN.md).

## Verificar

En la carpeta `3er-parcial`:

```powershell
py -3 -m unittest test_p3 -v
py -3 -m unittest test_conectores test_error_solo_si test_sistema -v
py -m pip install -r requirements-voz.txt
```

**Origen:** [repositorio del segundo parcial](https://github.com/saulotejedaxd/Sistemas_expertos_P2). Este repositorio independiente se utiliza a petición del alumno, aunque el enunciado académico recomienda mantener la carpeta `3er-parcial` en el repositorio original. El curso/insignia externo no forman parte de este código.
