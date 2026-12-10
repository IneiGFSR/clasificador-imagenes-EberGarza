# Clasificador de Imágenes con Transfer Learning (MobileNetV2)

Proyecto del 3er Parcial — Clasificador de objetos de electrónica entrenado en Google Colab con TensorFlow/Keras.

## Clases y conjunto de datos
- **Clases (3):** Arduino, Protoboard y Caja de Componentes.
- **Total de fotografías:** 90 imágenes (**30 fotos por clase**), tomadas en distintos ángulos, fondos e iluminación.
- **División del dataset:** 80 % entrenamiento (72 imágenes) y 20 % validación (18 imágenes), redimensionadas a `224 × 224` píxeles.
- **Prueba adicional:** 5 fotografías nuevas no incluidas en el entrenamiento.

## Modelo y resultados
- **Arquitectura:** MobileNetV2 (aprendizaje por transferencia con pesos de ImageNet y capas base congeladas).
- **Entrenamiento:** 8 épocas, optimizador Adam y función de pérdida `sparse_categorical_crossentropy`.

## Matriz de confusión
[matriz_confusion.png]

## Archivos del repositorio
- Cuaderno de Google Colab (`.ipynb`) con el código de entrenamiento, evaluación y pruebas.
- 5 fotografías nuevas utilizadas para la prueba final del modelo.

---
**Autor:** Eber Omar Garza Fuentes
