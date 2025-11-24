# 📊 Performance and Size Limits for In-Browser SQLite

Este documento detalla las limitaciones prácticas y teóricas de la base de datos que se ejecuta en el navegador (utilizando `sql.js` y persistencia vía IndexedDB). Es crucial entender estos límites para garantizar que la aplicación funcione de manera fluida.

## 1. ⚠️ El Límite Real: Rendimiento y Memoria RAM

El principal cuello de botella de esta implementación no es el espacio de almacenamiento disponible, sino el **rendimiento y la memoria RAM** del dispositivo.

### Proceso Crítico: Carga y Guardado

- **Carga en Memoria:** Cuando se inicia la aplicación, el navegador debe cargar todo el archivo binario de la base de datos (recuperado de IndexedDB) directamente en la RAM.

- **Guardado Lineal:** Después de cada modificación (`INSERT`, `UPDATE`), el proceso de exportación (`db.export()`) y guardado del archivo binario es lineal. Un archivo el doble de grande tarda el doble en guardarse.

| Tamaño de la DB | Rendimiento Esperado | Riesgo Operacional |
|-----------------|----------------------|--------------------|
| **< 100 MB** | Óptimo. Carga y guardado instantáneos (menos de 1 segundo). | Mínimo |
| **100 MB – 200 MB** | Aceptable. Se notarán congelamientos (1-5 segundos) al iniciar o guardar. | El límite para dispositivos de gama media. |
| **> 200 MB** | Rendimiento Degradado. Alto riesgo de congelamiento prolongado o fallos por memoria insuficiente (especialmente en móviles). | Alto. Se desaconseja superar este umbral. |

> **Recomendación:** Para una experiencia de usuario fluida y sin interrupciones, mantenga la base de datos por debajo de los **100 MB**.

## 2. 🗄️ El Límite Teórico: Capacidad de Almacenamiento

El límite de almacenamiento físico (donde reside IndexedDB) es mucho mayor que el límite de rendimiento.

| Navegador | Límite de Almacenamiento |
|-----------|-------------------------|
| **Chrome / Edge** | Dinámico, puede alcanzar hasta el **80%** del espacio libre en disco del usuario. |
| **Firefox / Safari** | Suele ser más conservador, aplicando límites o pidiendo permiso al usuario para almacenar grandes volúmenes. |

**Conclusión:** Aunque teóricamente se podrían almacenar Gigabytes de datos en IndexedDB, la limitación de la RAM para procesar el archivo hace que la aplicación sea inusable mucho antes de agotar el espacio físico.

## 3. 🔢 Estimación de Registros en 100 MB

Considerando una estructura de **5 tablas**, cada una con **5 campos**, la cantidad de registros que se pueden almacenar en 100 MB depende directamente de la longitud de los datos de texto (cadenas).

### Fórmula Básica

Se estima un tamaño de **≈ 170 bytes por fila**, incluyendo los datos y la sobrecarga de metadatos de SQLite.

$$\text{Registros en } 100 \text{ MB} = \frac{104,857,600 \text{ bytes}}{170 \text{ bytes/fila}} \approx \mathbf{610,000 \text{ registros}}$$

| Longitud del Texto | Tamaño Promedio/Fila | Registros en 100 MB |
|-------------------|----------------------|---------------------|
| **Corto** (Ej: IDs y Nombres) | 100 bytes | ≈ 1,000,000 |
| **Medio** (Ej: Resúmenes) | 170 bytes | ≈ 610,000 |
| **Largo** (Ej: Párrafos) | 250 bytes | ≈ 419,000 |

---

## 📝 Resumen

En la práctica, se pueden almacenar entre **400,000 y 650,000 registros** antes de que el límite de rendimiento de 100 MB empiece a ser un problema notable.