## Corpus paralelos y comparables

[Tutorial: corpus paralelos disponibles](https://github.com/mtuoc/tutorials/wiki/Tutorial:-corpus-paralelos-disponibles)

[Tutorial: Instrucciones de Unix básicas para el tratamiento de corpus textuales](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Instrucciones-de-Unix-b%C3%A1sicas-para-el-tratamiento-de-corpus-textuales)

[Tutorial: Alineación automática de dos documentos con LF‐Aligner](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Alineaci%C3%B3n-autom%C3%A1tica-de-dos-documentos-con-LF%E2%80%90Aligner)

[Tutorial: Alineación automática de documentos con hunalign y MTUOC‐autoaligner](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Alineaci%C3%B3n-autom%C3%A1tica-de-documentos-con-hunalign-y-MTUOC%E2%80%90autoaligner)

[Tutorial: Creación de corpus paralelos a partir de sitios webs](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Creaci%C3%B3n-de-corpus-paralelos-a-partir-de-sitios-webs)

[Tutorial: Creación de corpus comparables a partir de la Wikipedia](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Creaci%C3%B3n-de-corpus-comparables-a-partir-de-la-Wikipedia)

## Conversión de memorias Trados a texto tabulado

Para hacer esta conversión puedes utilizar los scripts de este repositorio: [https://github.com/mtuoc/MTUOC-SDLTM2tabtxt](https://github.com/mtuoc/MTUOC-SDLTM2tabtxt). 

## Limpieza de corpus

El script de limpieza se encuentra aquí: [https://github.com/mtuoc/MTUOC-clean-parallel-corpus](https://github.com/mtuoc/MTUOC-clean-parallel-corpus)

En el siguiente tutorial se explica cómo utilizarlo: [https://github.com/mtuoc/tutorials/wiki/Tutorial:-Limpieza-de-corpus-paralelos](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Limpieza-de-corpus-paralelos)

## Entrenamiento de motores de traducción automática neuronal

[Tutorial: entrenamiento de motores de traducción automática neuronal con Marian](https://github.com/mtuoc/tutorials/wiki/Tutorial:-entrenamiento-de-motores-de-traducci%C3%B3n-autom%C3%A1tica-neuronal-con-Marian)

Hay que tener en cuenta que Marian no es el único _toolkit_ para el entrenamiento de motores de traducción automática neuronal. Hasta hace poco [OpenNMT](https://github.com/OpenNMT/OpenNMT-py) también era muy popular y se utilizaba mucho. PERO este _toolkit_ está descontinuado y, aunque se pueda utilizar, no van a haber más actualizaciones. De OpenNMT ha surgido el proyecto [Eole](https://eole-nlp.github.io/eole/), que también iremos explorando. Por ahora sigue el Get Started instala Eole en un entorno virtual de Python y haz la "receta" [wmt17](https://github.com/eole-nlp/eole/tree/main/recipes/wmt17)

Si no se entrena con _guided alignment_ y queremos tener un motor que sea capaz de recuperar etiquetas XLM/HTML, será necesario entrenar un modelo de alineación externo. Esto se puede hacer con fast_align, como se explica en el siguiente tutorial:

[Tutorial: entrenamiento de modelos de alineación con fast_align para utilizarlos con MTUOC‐server](https://github.com/mtuoc/tutorials/wiki/Tutorial:-entrenamiento-de-modelos-de-alineaci%C3%B3n-con-fast_align-para-utilizarlos-con-MTUOC%E2%80%90server)




