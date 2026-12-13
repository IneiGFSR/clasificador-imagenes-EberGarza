# Clasificador de Imágenes con Transfer Learning (MobileNetV2)

Proyecto del 3er Parcial — Clasificador de objetos de electrónica entrenado en Google Colab con TensorFlow/Keras.

## Clases y conjunto de datos
- **Clases (3):** Arduino, Caja componentes y Protoboard.
- **Total de fotografías:** 90 imágenes (**30 fotos por clase**), tomadas en distintos ángulos, fondos e iluminación.
- **División del dataset:** 80 % entrenamiento (72 imágenes) y 20 % validación (18 imágenes), redimensionadas a `224 × 224` píxeles.
- **Prueba adicional:** 5 fotografías nuevas no incluidas en el entrenamiento.

## Modelo y resultados
- **Arquitectura:** MobileNetV2 (aprendizaje por transferencia con pesos de ImageNet y capas base congeladas).
- **Entrenamiento:** 8 épocas, optimizador Adam y función de pérdida `sparse_categorical_crossentropy`.
- **Exactitud final en entrenamiento:** **100 %** (alcanzada desde la época 5).
- **Exactitud final en validación:** **94.4 %** (17 de 18 imágenes clasificadas correctamente).

## Matriz de confusión y análisis de errores
<img width="698" height="891" alt="image" src="https://github.com/user-attachments/assets/a9caff69-63c9-4a0a-b197-11ec940715ed" />

- **Protoboard:** 6/6 aciertos (100 %).
- **Caja componentes:** 2/2 aciertos (100 %).
- **Arduino:** 9/10 aciertos (90 %). El único error del modelo fue clasificar **1 imagen de Arduino como Caja componentes**, lo cual puede atribuirse a la similitud visual entre los componentes electrónicos pequeños presentes en la placa y los de la caja, así como a variaciones de ángulo o iluminación.

<img width="416" height="815" alt="image" src="https://github.com/user-attachments/assets/1cfbaf34-8fc7-4385-b485-277e2af5ef9a" />

<img width="395" height="409" alt="image" src="https://github.com/user-attachments/assets/7be021f0-9fee-4df8-b450-f50a98c79a95" />

5 Imágenes extra usadas.

<img width="3000" height="4000" alt="20261210_000111" src="https://github.com/user-attachments/assets/176faaeb-33e9-483b-a0bd-89fc9109124c" />

<img width="3000" height="4000" alt="20261210_000107" src="https://github.com/user-attachments/assets/24997fae-8252-4697-88a8-af27cc96e0c7" />

<img width="3000" height="4000" alt="20261210_000058" src="https://github.com/user-attachments/assets/7ecd21cf-01f5-4fcd-bde6-149358fbf826" />

<img width="3000" height="4000" alt="20261210_000053" src="https://github.com/user-attachments/assets/8b152928-e4de-4cda-a153-afb254afe30e" />

<img width="3000" height="4000" alt="20261210_000049" src="https://github.com/user-attachments/assets/644a64cb-b5bf-4693-895b-d7fe134c2fd9" />

## Archivos del repositorio
- Cuaderno de Google Colab (`.ipynb`) con el código de entrenamiento, evaluación y pruebas.
- 5 fotografías nuevas utilizadas para la prueba final del modelo.

---
**Autor:** Eber Omar Garza Fuentes - 6E - 24110207
