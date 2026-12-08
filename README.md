# Sistemas Expertos — Tercer Parcial

**Saulo Jaziel Tejeda Valle · CETI · Registro 23310404**

Extensión de un sistema experto de lógica proposicional implementado en Python. Incluye análisis de reglas en español, árboles semánticos, encadenamiento hacia adelante y hacia atrás, y un módulo de entrada y salida por voz.

El desarrollo continúa el [proyecto del segundo parcial](https://github.com/saulotejedaxd/Sistemas_expertos_P2), cuyas versiones se conservan en el repositorio original.

## Código y documentación

El programa, sus dependencias, casos de prueba y ejemplos se encuentran en [`3er-parcial/`](3er-parcial/).

**[Leer documentación del proyecto](3er-parcial/README.md)**

### Inicio rápido (Windows)

Con Python 3.13 instalado, abrir CMD desde la carpeta `3er-parcial` y ejecutar:

```bat
py -3.13 -m pip install -r requirements-voz.txt
py -3.13 p3_saulo.py
```

Para ejecutar el caso de demostración sin modificar la base de conocimiento principal:

```bat
py -3.13 p3_saulo.py --demo
```

La documentación del proyecto describe su estructura, requisitos de audio, funcionamiento de los encadenamientos y pruebas automatizadas.
