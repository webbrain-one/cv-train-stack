

# CV Training Stack

<p align="center">
  <img src="media/demo.gif" width="360" alt="CV training demo">
</p>

> **Instalación rápida:** Indícale a Claude Code: *"Add the skill from https://github.com/andlyu/cv-train-stack"*

Una habilidad de Claude Code para el entrenamiento de modelos de visión por computador. Agrégala a cualquier proyecto y obtén un flujo de trabajo de entrenamiento estructurado con verificaciones de mejores prácticas integradas.

## Qué hace

Cuando digas "entrena un modelo" o `/cv-training`, Claude realizará lo siguiente:

1. **Auditar tu conjunto de datos** — balance de clases, tamaño, filtración (leak) entre entrenamiento/validación, consistencia de formato
2. **Verificar la consistencia del preprocesamiento** — encuentra cada lugar donde se define el preprocesamiento y marca incompatibilidades entre entrenamiento e inferencia
3. **Revisar la aumentación** — compara tu pipeline de aumentación con los rangos recomendados
4. **Revisar la configuración de entrenamiento** — optimizador, tasa de aprendizaje (LR), tamaño de lote (batch size), parada temprana (early stopping), etc.
5. **Validar después del entrenamiento** — equivalencia numérica entre PyTorch/ONNX/TRT, pruebas de precisión, sensibilidad al lote

## Instalación

Copia la habilidad en el directorio `.claude/skills/` de tu proyecto:

```bash
# From your project root
mkdir -p .claude/skills/cv-training
cp /path/to/cv-training-stack/skill/SKILL.md .claude/skills/cv-training/SKILL.md
```

O clona y crea un enlace simbólico:

```bash
git clone https://github.com/andlyu/cv-training-stack.git
ln -s $(pwd)/cv-training-stack/skill .claude/skills/cv-training
```

## Configuración

No se necesita archivo de configuración. La habilidad detecta automáticamente la configuración de tu proyecto escaneando scripts de entrenamiento, archivos de modelos y directorios de conjuntos de datos.

## Uso

```
/cv-training              # Flujo completo de entrenamiento (revisión + ejecución)
/cv-training review       # Auditoría de datos, revisión de configuración, detección de GPU
/cv-training validate     # Validación del modelo post-entrenamiento
/cv-training audit        # Auditoría del pipeline por consistencia
```

## Qué se verifica

### Auditoría del Conjunto de Datos
- Imágenes por clase (umbrales mínimos según el tipo de modelo)
- Balance de clases (ninguna clase >3x otra)
- Filtración de datos entre entrenamiento/validación (superposición cero)
- Consistencia de formato (resolución, tipos de archivo)
- Diversidad del entorno

### Consistencia del Preprocesamiento
La principal causa de pérdida silenciosa de precisión en ML de producción. La habilidad encuentra cada archivo que preprocesa imágenes y verifica que todos coincidan en:
- Tamaño de entrada
- Método de redimensionamiento
- Valores de normalización
- Orden de canales (RGB vs BGR)
- Rango de valores

### Revisión de Aumentación
Compara con los rangos recomendados para entrenamiento de CV:
- Estrategia de redimensionamiento y recorte
- Perturbación de color, desenfoque, ruido
- Transformaciones geométricas (rotación, volteo, afín)
- Artefactos de compresión JPEG (crítico para imágenes guardadas por el pipeline)
- Borrado aleatorio (Random erasing)

### Configuración de Entrenamiento
- Optimizador y plan de tasa de aprendizaje (LR)
- Tamaño de lote y su efecto en la normalización por lote (batch norm)
- Configuración de parada temprana (early stopping)
- Pesos preentrenados y estrategia de aprendizaje por transferencia
- Reproducibilidad (semillas, registro de eventos)

### Validación Post-Entrenamiento
- Equivalencia numérica entre PyTorch vs ONNX vs TensorRT
- Suite de pruebas de precisión
- Sensibilidad al tamaño de lote (batch=1 vs batch=4)
- Prueba de regresión con fixture golden

## Referencias

- [Google Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Google ML Test Score](https://research.google/pubs/pub46555/)
- [Ultralytics Training Tips](https://docs.ultralytics.com/yolov5/tutorials/tips_for_best_training_results/)
- [MIT Foundations of CV](https://visionbook.mit.edu/)

## Desarrollado por BluPe

Esta habilidad fue creada por [BluPe](https://blupe.com). Automatizamos tareas manuales repetitivas con robótica, con la misión de hacerlo sin perjudicar a los trabajadores. Si eso resuena contigo, contáctanos.

## Licencia

MIT
