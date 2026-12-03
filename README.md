# Normalización de Bases de Datos 14

## Descripción

Este documento detalla el proceso de normalización de bases de datos para una plataforma de recetas culinarias, pasos de preparación, ingredientes y reseñas, recorriendo desde la forma no normalizada o inicial (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN).

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_Miembro`, `Miembro_datos / cuenta`, `id_codigo_receta`, `Receta_datos / prep`, `id_paso`, `Paso_datos / media`, `id_codigo_ingrediente`, `Ingrediente_datos / cat`, `Receta_ingredientes_cant`, `Reseñas_datos`



### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `id_Miembro`, `Miembro_nombre`, `tipo_perfil`, `id_codigo_receta`, `titulo`, `porciones`, `tiempo_preparación`, `dificultad`, `id_paso`, `numero_paso`, `tiempo_estimado`, `id_codigo_ingrediente`, `Ingrediente_nombre`, `unidad_medida`, `cantidad`, `puntuación`, `fecha_publicación`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Miembros_2FN

* **PK (Clave Primaria):** `id_Miembro`
* **Atributos:**
* `nombre`
* `correo_electronico`
* `tipo_perfil`
* `fecha_registro`





### 2. Tabla Recetas_2FN

* **PK (Clave Primaria):** `id_codigo_receta`
* **FK (Claves Foráneas):** `id_Miembro` (asociado a Miembros)
* **Atributos:**
* `titulo`
* `descripción`
* `tiempo_preparación`
* `porciones`
* `dificultad`





### 3. Pasos_2FN

* **PK (Clave Primaria):** `id_paso`
* **FK (Claves Foráneas):** `id_codigo_receta` (asociado a Recetas)
* **Atributos:**
* `numero_paso`
* `descripción_detallada`
* `imagen`
* `tiempo_estimado`





### 4. Tabla Ingredientes_2FN

* **PK (Clave Primaria):** `id_codigo_ingrediente`
* **Atributos:**
* `nombre`
* `unidad_medida`
* `descripción`
* `categoria`





### 5. Receta_Ingredientes_2FN

* **FK (Claves Foráneas):**
* `id_codigo_receta` (asociado a Recetas)
* `id_codigo_ingrediente` (asociado a Ingredientes)


* **Atributos:**
* `cantidad`





### 6. Reseñas_2FN

* **FK (Claves Foráneas):**
* `id_Miembro` (asociado a Miembros)
* `id_codigo_receta` (asociado a Recetas)


* **Atributos:**
* `puntuación`
* `comentario`
* `fecha_publicación`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Miembros_3FN

* **PK (Clave Primaria):** `id_Miembro`
* **Atributos:**
* `nombre`
* `correo_electronico`
* `tipo_perfil`
* `fecha_registro`





### 2. Recetas_3FN

* **PK (Clave Primaria):** `id_codigo_receta`
* **FK (Claves Foráneas):** `id_Miembro` (asociado a Miembros)
* **Atributos:**
* `titulo`
* `descripción`
* `tiempo_preparación`
* `porciones`
* `dificultad`





### 3. Pasos_3FN

* **PK (Clave Primaria):** `id_paso`
* **FK (Claves Foráneas):** `id_codigo_receta` (asociado a Recetas)
* **Atributos:**
* `numero_paso`
* `descripción_detallada`
* `imagen`
* `tiempo_estimado`





### 4. Ingredientes_3FN

* **PK (Clave Primaria):** `id_codigo_ingrediente`
* **Atributos:**
* `nombre`
* `unidad_medida`
* `descripción`
* `categoria`





### 5. Receta_ingredientes_3FN

* **PK / FK (Claves Primarias y Foráneas Compuestas):**
* `id_codigo_receta` (asociado a Recetas)
* `id_codigo_ingrediente` (asociado a Ingredientes)


* **Atributos:**
* `cantidad`





### 6. Reseñas_3FN

* **PK / FK (Claves Primarias y Foráneas Compuestas):**
* `id_Miembro` (asociado a Miembros)
* `id_codigo_receta` (asociado a Recetas)


* **Atributos:**
* `puntuación`
* `comentario`
* `fecha_publicación`





---

## Relaciones Principales

* **Miembros y Recetas:** Cada receta es publicada por un miembro identificado mediante `id_Miembro`.
* **Recetas y Pasos:** Las etapas de preparación de una receta se vinculan mediante `id_codigo_receta`.
* **Recetas e Ingredientes (`Receta_ingredientes`):** Los ingredientes requeridos por cada receta y su cantidad se modelan vinculando `id_codigo_receta` e `id_codigo_ingrediente`.
* **Miembros y Recetas (`Reseñas`):** Las valoraciones y comentarios de los miembros sobre las recetas se registran vinculando `id_Miembro` e `id_codigo_receta`.














<img width="2061" height="1622" alt="Normalizacion 14 drawio" src="https://github.com/user-attachments/assets/58baac65-c70f-40ed-a5f7-ca1534038cab" />
