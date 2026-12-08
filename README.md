# Sistemas Expertos — Tercer parcial

**Saulo Jaziel Tejeda Valle · Registro 23310404 · CETI**

Este repositorio contiene una copia de la extensión desarrollada sobre el segundo parcial. **Para cumplir el requisito de conservar el mismo repositorio**, utiliza la entrega publicada en [Sistemas_expertos_P2/3er-parcial](https://github.com/saulotejedaxd/Sistemas_expertos_P2/tree/main/3er-parcial).

El código y las instrucciones de instalación están en **[3er-parcial/README.md](3er-parcial/README.md)**.

## Windows (Python 3.13)

Descarga y descomprime el repositorio. Abre la carpeta `3er-parcial` en el Explorador de archivos, escribe `cmd` en la barra de direcciones y ejecuta **una línea a la vez**:

```bat
py -3.13 -m pip install -r requirements-voz.txt
py -3.13 -c "import pyaudio, speech_recognition, pyttsx3; print('VOZ LISTA')"
py -3.13 -m unittest test_p3 test_conectores test_error_solo_si test_sistema test_voz_p3 -v
py -3.13 p3_saulo.py --demo
```

Con `--demo` utiliza una base separada para enseñar el encadenamiento adelante, atrás y `Dictar META`: **«Juan puede graduarse»**. `VOZ LISTA` solo confirma las bibliotecas; también deben probarse micrófono y bocinas con hardware real.

**[Guion del video de 2–3 minutos](3er-parcial/GUION_VIDEO_2-3_MIN.md)**.
