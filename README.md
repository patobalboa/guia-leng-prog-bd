# 📘 Guía de Aprendizaje — Lenguaje de Programación de Bases de Datos
## T-SQL · SQL Server 2022

---

## 📑 Índice

- [🚀 Cómo usar los ejercicios interactivos](#-cómo-usar-los-ejercicios-interactivos)
- [📄 Archivos de este material](#-archivos-de-este-material)
- [🗂️ Estructura de la Base de Datos](#️-estructura-de-la-base-de-datos)
- **Nivel 1 — Variables y Conversiones**
  - [Tema 1 — DECLARE y SET](#-tema-1--declare-y-set)
  - [Tema 2 — CONVERT y CAST](#-tema-2--convert-y-cast)
  - [🎯 Examen recuperativo — Nivel 1](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-1)
- **Nivel 2 — Decisiones**
  - [Tema 3 — IF ELSE](#-tema-3--if-else)
  - [Tema 4 — CASE](#-tema-4--case)
  - [🎯 Examen recuperativo — Nivel 2](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-2)
- **Nivel 3 — Repetición**
  - [Tema 5 — WHILE](#-tema-5--while)
  - [🎯 Examen recuperativo — Nivel 3](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-3)
- **Nivel 4 — Variables en consultas SQL**
  - [Tema 6 — Variables en SELECT](#-tema-6--variables-dentro-de-select)
  - [Tema 7 — Variables en INSERT](#-tema-7--variables-dentro-de-insert)
  - [Tema 8 — Variables en UPDATE](#-tema-8--variables-dentro-de-update)
  - [🎯 Examen recuperativo — Nivel 4](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-4)
- **Nivel 5 — Manejo de Errores**
  - [Tema 9 — TRY / CATCH](#-tema-9--try--catch)
  - [Tema 10 — TRANSACTION](#-tema-10--transaction)
  - [🎯 Examen recuperativo — Nivel 5](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-5)
- **Nivel 6 — Funciones**
  - [Tema 11 — FUNCTION](#-tema-11--function-función-escalar)
  - [🎯 Examen recuperativo — Nivel 6](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-6)
- **Nivel 7 — Procedimientos Almacenados**
  - [Tema 12 — Procedimiento básico](#-tema-12--procedimiento-almacenado-básico)
  - [Tema 13 — Parámetros de entrada](#-tema-13--parámetros-de-entrada)
  - [Tema 14 — Parámetros OUTPUT](#-tema-14--parámetros-output)
  - [🎯 Examen recuperativo — Nivel 7](#-lo-que-podría-aparecer-en-el-examen-recuperativo--nivel-7)
- [📋 Resumen General](#-resumen-general--todo-lo-que-necesitas-para-el-recuperativo)

---

## 🚀 Cómo usar los ejercicios interactivos

> El archivo `ejercicios_interactivos.html` incluye **23 ejercicios prácticos** con editor de código, verificador automático y pistas. Úsalo junto a esta guía para preparar tu examen recuperativo.

### Pasos para abrirlo

1. Localiza el archivo `ejercicios_interactivos.html` en esta misma carpeta.
2. Haz **doble clic** sobre el archivo — se abrirá en tu navegador web (Chrome, Edge o Firefox).
3. No necesitas instalar nada ni tener conexión a internet una vez descargado.

### Cómo funciona

| Elemento | Descripción |
|---|---|
| **Panel izquierdo** | Muestra el enunciado del ejercicio, la analogía y las pistas |
| **Panel derecho** | Editor de código con resaltado de sintaxis SQL |
| **▶ Verificar** | Comprueba si tu código contiene los elementos requeridos |
| **💡 Pista** | Revela una pista adicional (hasta 4 por ejercicio) |
| **👁 Ver solución** | Muestra la solución de referencia cuando ya lo intentaste |
| **Barra lateral** | Navega entre los 23 ejercicios organizados por nivel |

### Atajos de teclado

| Tecla | Acción |
|---|---|
| `Ctrl + Enter` | Verificar el código (sin usar el mouse) |
| `Alt + →` | Ir al ejercicio siguiente |
| `Alt + ←` | Ir al ejercicio anterior |

### Tu progreso se guarda automáticamente

- Los ejercicios completados quedan **marcados con ✅** en la barra lateral.
- Tu código escrito se conserva aunque cierres el navegador.
- Si quieres empezar de cero, usa el enlace **↺ Reiniciar progreso** en la parte inferior del menú.

> **Recomendación:** Intenta resolver cada ejercicio sin ver la solución. Usa las pistas de a una cuando te trancas. Solo revisa la solución después de tu propio intento.
> Este página es una simulación de práctica, **PERO NO ES UN ENTORNO DE EJECUCIÓN REAL**. No puedes ejecutar código SQL aquí, solo escribirlo y verificar su estructura.

---

## 📄 Archivos de este material

| Archivo | Contenido |
|---|---|
| `README.md` | Esta guía completa de aprendizaje |
| `ejercicios_interactivos.html` | Plataforma interactiva de ejercicios |

---

## 🗂️ Estructura de la Base de Datos

> Todos los ejemplos de esta guía usan las siguientes tablas. Léelas con calma, las necesitarás para entender cada ejercicio.

```sql
-- Tabla de alumnos
CREATE TABLE Alumno (
    AlumnoID   INT PRIMARY KEY,
    Nombre     VARCHAR(100),
    FechaNac   DATE,
    Email      VARCHAR(100)
);

-- Tabla de asignaturas
CREATE TABLE Asignatura (
    AsignaturaID   INT PRIMARY KEY,
    Nombre         VARCHAR(100),
    Creditos       INT
);

-- Tabla de matrículas (qué alumno está inscrito en qué asignatura)
CREATE TABLE Matricula (
    MatriculaID    INT PRIMARY KEY,
    AlumnoID       INT,
    AsignaturaID   INT,
    FechaMatricula DATE,
    Asistencia     INT   -- porcentaje de asistencia (0 a 100)
);

-- Tabla de evaluaciones (notas de cada alumno por asignatura)
CREATE TABLE Evaluacion (
    EvaluacionID   INT PRIMARY KEY,
    MatriculaID    INT,
    TipoEval       VARCHAR(50),  -- 'Prueba 1', 'Prueba 2', 'Final', etc.
    Nota           DECIMAL(4,1)  -- nota entre 1.0 y 7.0
);
```

---

---

# NIVEL 1 — Variables y Conversiones

> **¿Qué aprenderás aquí?**
> A guardar datos temporalmente en la memoria del programa y a convertir datos de un tipo a otro.

---

## 📌 Tema 1 — DECLARE y SET

### 🟢 Explicación simple

Una **variable** es un espacio en la memoria donde guardas un dato temporalmente mientras tu código se ejecuta. Cuando el código termina, esa variable desaparece.

Para crear una variable en T-SQL usas `DECLARE` y para asignarle un valor usas `SET`.

### 🏠 Analogía

Imagina que tienes una **caja de cartón** con una etiqueta.  
- `DECLARE` = poner la etiqueta en la caja (crear la caja).  
- `SET` = meter algo dentro de la caja.

Si dices `DECLARE @nota INT`, estás diciendo: *"quiero una caja que se llama nota y solo guarda números enteros"*.  
Si dices `SET @nota = 55`, estás metiendo el número 55 dentro de esa caja.

### 📋 Sintaxis

```sql
-- Declarar una variable
DECLARE @NombreVariable TipoDeDato;

-- Asignar un valor
SET @NombreVariable = valor;

-- Mostrar el valor
SELECT @NombreVariable AS NombreColumna;
```

> **Tipos de datos más usados:**
> | Tipo | Para qué sirve | Ejemplo |
> |------|----------------|---------|
> | `INT` | Números enteros | 1, 55, 100 |
> | `DECIMAL(p,s)` | Números con decimales | 5.5, 6.75 |
> | `VARCHAR(n)` | Texto | 'María', 'Aprobado' |
> | `DATE` | Fechas | '2024-03-15' |
> | `BIT` | Verdadero/Falso | 1 (verdadero), 0 (falso) |

### 💻 Ejemplo comentado línea por línea

```sql
-- Línea 1: Creo una caja llamada @nombreAlumno que guarda texto de hasta 100 caracteres
DECLARE @nombreAlumno VARCHAR(100);

-- Línea 2: Creo una caja llamada @nota que guarda números decimales
DECLARE @nota DECIMAL(4,1);

-- Línea 3: Creo una caja llamada @estado que guarda texto
DECLARE @estado VARCHAR(20);

-- Línea 4: Meto el texto 'Ana Torres' en la caja @nombreAlumno
SET @nombreAlumno = 'Ana Torres';

-- Línea 5: Meto el número 5.5 en la caja @nota
SET @nota = 5.5;

-- Línea 6: Meto el texto 'Aprobado' en la caja @estado
SET @estado = 'Aprobado';

-- Línea 7: Muestro los tres valores en pantalla
SELECT 
    @nombreAlumno AS Alumno,   -- columna 1: nombre
    @nota         AS Nota,     -- columna 2: nota
    @estado       AS Estado;   -- columna 3: estado
```

### ✅ Resultado esperado

| Alumno | Nota | Estado |
|--------|------|--------|
| Ana Torres | 5.5 | Aprobado |

### ❌ Errores típicos

```sql
-- ERROR: Olvidar el símbolo @ antes del nombre
DECLARE nota INT;           -- ❌ Falta el @
SET nota = 55;              -- ❌ Falta el @

-- CORRECTO:
DECLARE @nota INT;          -- ✅
SET @nota = 55;             -- ✅
```

```sql
-- ERROR: Guardar texto en una variable de número
DECLARE @nota INT;
SET @nota = 'cinco y medio';  -- ❌ No puedes guardar texto en INT

-- CORRECTO: Usa el tipo adecuado
DECLARE @nota DECIMAL(4,1);
SET @nota = 5.5;              -- ✅
```

### 🧩 Ejercicio guiado

**Enunciado:** Declara variables para guardar el nombre de un alumno, su porcentaje de asistencia y si está habilitado para rendir examen. Luego muéstralas en pantalla.

```sql
-- Paso 1: Declarar las tres variables
DECLARE @nombre      VARCHAR(100);
DECLARE @asistencia  INT;
DECLARE @habilitado  VARCHAR(10);

-- Paso 2: Asignar valores
SET @nombre     = 'Carlos Reyes';
SET @asistencia = 82;
SET @habilitado = 'Sí';

-- Paso 3: Mostrar resultado
SELECT 
    @nombre     AS NombreAlumno,
    @asistencia AS PorcentajeAsistencia,
    @habilitado AS HabilitadoExamen;
```

**Resultado:**

| NombreAlumno | PorcentajeAsistencia | HabilitadoExamen |
|---|---|---|
| Carlos Reyes | 82 | Sí |

### 📝 Ejercicio para resolver

> Declara variables para guardar el nombre de una asignatura, la cantidad de créditos (valor: 6) y el nombre del docente (valor: 'Prof. Vásquez'). Muéstralas en una consulta SELECT con nombres de columna descriptivos.

---

## 📌 Tema 2 — CONVERT y CAST

### 🟢 Explicación simple

A veces tienes un dato de un tipo (por ejemplo, un número) y lo necesitas usar como si fuera otro tipo (por ejemplo, texto). Las funciones `CONVERT` y `CAST` te permiten hacer esa transformación.

### 🏠 Analogía

Imagina que tienes un **número escrito en una pizarra** (dato numérico) y necesitas **copiarlo en una carta** (dato de texto). No puedes pegar la pizarra dentro del sobre, así que debes escribirlo en papel primero. `CAST` y `CONVERT` son la acción de "escribirlo en papel".

### 📋 Sintaxis

```sql
-- CAST: convierte de un tipo a otro
CAST(expresión AS tipo_destino)

-- CONVERT: similar a CAST, pero con más opciones (especialmente para fechas)
CONVERT(tipo_destino, expresión)
CONVERT(tipo_destino, expresión, formato)  -- el formato es opcional, muy útil con fechas
```

### 💻 Ejemplo comentado línea por línea

```sql
-- Caso 1: Convertir número a texto para concatenar con un mensaje
DECLARE @nota     DECIMAL(4,1);
DECLARE @mensaje  VARCHAR(200);

SET @nota = 6.2;

-- Línea clave: convierto el número 6.2 a texto para poder unirlo con otro texto
SET @mensaje = 'La nota del alumno es: ' + CAST(@nota AS VARCHAR(10));

-- Muestro el mensaje completo
SELECT @mensaje AS Mensaje;

-- Resultado: 'La nota del alumno es: 6.2'
```

```sql
-- Caso 2: Convertir fecha a texto con formato legible en español
DECLARE @fecha     DATE;
DECLARE @fechaTexto VARCHAR(50);

SET @fecha = '2024-08-15';

-- CONVERT con código 103 = formato DD/MM/AAAA (muy común en Chile)
SET @fechaTexto = CONVERT(VARCHAR(20), @fecha, 103);

SELECT @fechaTexto AS FechaFormateada;
-- Resultado: '15/08/2024'
```

```sql
-- Caso 3: Convertir texto a número para hacer cálculos
DECLARE @notaTexto  VARCHAR(10);
DECLARE @notaNum    DECIMAL(4,1);

SET @notaTexto = '5.5';

-- Convierto el texto '5.5' al número 5.5
SET @notaNum = CAST(@notaTexto AS DECIMAL(4,1));

SELECT @notaNum + 1.0 AS NotaMasUno;
-- Resultado: 6.5
```

### ✅ Resultado esperado (Caso 1)

| Mensaje |
|---------|
| La nota del alumno es: 6.2 |

### ❌ Errores típicos

```sql
-- ERROR: Intentar concatenar texto con número directamente
DECLARE @nota DECIMAL(4,1);
SET @nota = 5.5;

SELECT 'La nota es: ' + @nota;  -- ❌ Error: no se puede sumar texto con número

-- CORRECTO: Convertir primero el número a texto
SELECT 'La nota es: ' + CAST(@nota AS VARCHAR(10));  -- ✅
```

### 🧩 Ejercicio guiado

**Enunciado:** Tienes la nota de un alumno como número. Construye un mensaje que diga: *"El alumno Juan Pérez obtuvo nota: 4.8 en la evaluación"*.

```sql
DECLARE @nombre     VARCHAR(100);
DECLARE @nota       DECIMAL(4,1);
DECLARE @mensaje    VARCHAR(300);

SET @nombre  = 'Juan Pérez';
SET @nota    = 4.8;

-- Armo el mensaje convirtiendo la nota a texto con CAST
SET @mensaje = 'El alumno ' + @nombre + 
               ' obtuvo nota: ' + CAST(@nota AS VARCHAR(10)) + 
               ' en la evaluación';

SELECT @mensaje AS Mensaje;
```

### 📝 Ejercicio para resolver

> Declara una variable de fecha con el valor `'2024-11-30'` y otra de texto. Convierte la fecha al formato `DD/MM/AAAA` usando `CONVERT` y construye el mensaje: *"Fecha de examen: 30/11/2024"*. Muéstralo con un SELECT.

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 1

> Practica respondiendo estas preguntas como si fuera el examen:

1. **¿Cuál es la diferencia entre `DECLARE` y `SET`?** ¿Cuándo se usa cada uno?
2. Escribe el código T-SQL para declarar una variable que guarde el nombre de una asignatura y otra que guarde el número de créditos. Asígnales valores y muéstralos.
3. Dado el siguiente código, **¿qué error tiene?** Corrígelo:
   ```sql
   DECLARE nombre VARCHAR(50)
   SET @nombre = 100
   ```
4. Escribe una consulta que muestre el mensaje: *"El alumno tiene 75% de asistencia"*, donde el porcentaje está guardado en una variable `INT`. Usa `CAST` o `CONVERT`.
5. ¿Para qué sirve el código `103` en `CONVERT(VARCHAR, fecha, 103)`?

---
---

# NIVEL 2 — Decisiones: IF ELSE y CASE

> **¿Qué aprenderás aquí?**
> A hacer que tu código tome decisiones, igual que tú decides qué hacer según la situación.

---

## 📌 Tema 3 — IF ELSE

### 🟢 Explicación simple

`IF` te permite ejecutar un bloque de código **solo si se cumple una condición**. Si la condición NO se cumple, puedes usar `ELSE` para ejecutar otro bloque alternativo.

### 🏠 Analogía

Es exactamente como en la vida real:
> *"SI la nota es mayor o igual a 4.0, ENTONCES el alumno está aprobado. DE LO CONTRARIO, está reprobado."*

### 📋 Sintaxis

```sql
IF condición
BEGIN
    -- código que se ejecuta si la condición ES verdadera
END
ELSE
BEGIN
    -- código que se ejecuta si la condición NO es verdadera
END
```

> **Nota:** `BEGIN` y `END` son como las llaves `{}` en otros lenguajes. Delimitan el bloque de código. Si solo tienes una línea dentro del IF, puedes omitirlos, pero es buena práctica usarlos siempre.

### 💻 Ejemplo comentado línea por línea

```sql
-- Declaro la variable que guardará la nota
DECLARE @nota DECIMAL(4,1);

-- Asigno la nota del alumno
SET @nota = 3.8;

-- Pregunto: ¿la nota es mayor o igual a 4.0?
IF @nota >= 4.0
BEGIN
    -- Si la condición ES verdadera, llego aquí
    SELECT 'APROBADO' AS Estado, @nota AS Nota;
END
ELSE
BEGIN
    -- Si la condición NO es verdadera, llego aquí
    SELECT 'REPROBADO' AS Estado, @nota AS Nota;
END
```

### ✅ Resultado esperado

Como `@nota = 3.8` y `3.8 < 4.0`, la condición NO es verdadera, así que se ejecuta el ELSE:

| Estado | Nota |
|--------|------|
| REPROBADO | 3.8 |

### ❌ Errores típicos

```sql
-- ERROR 1: Olvidar BEGIN...END cuando hay más de una instrucción
IF @nota >= 4.0
    SELECT 'Aprobado';
    SELECT 'Bien hecho';  -- ❌ Esta línea SIEMPRE se ejecuta, no forma parte del IF

-- CORRECTO:
IF @nota >= 4.0
BEGIN
    SELECT 'Aprobado';
    SELECT 'Bien hecho';  -- ✅ Ahora sí está dentro del IF
END
```

```sql
-- ERROR 2: Poner punto y coma después del END del IF cuando viene ELSE
IF @nota >= 4.0
BEGIN
    SELECT 'Aprobado';
END;           -- ❌ El punto y coma antes del ELSE da error
ELSE
BEGIN
    SELECT 'Reprobado';
END

-- CORRECTO: Sin punto y coma antes del ELSE
IF @nota >= 4.0
BEGIN
    SELECT 'Aprobado';
END            -- ✅ Sin punto y coma
ELSE
BEGIN
    SELECT 'Reprobado';
END
```

### 🧩 Ejercicio guiado

**Enunciado:** Verifica si un alumno está habilitado para rendir el examen final. La regla es: asistencia >= 75%. Si está habilitado, mostrar *"Puede rendir examen"*, de lo contrario *"No puede rendir examen"*.

```sql
DECLARE @alumno     VARCHAR(100);
DECLARE @asistencia INT;

SET @alumno     = 'Valentina Cruz';
SET @asistencia = 70;  -- Tiene solo 70% de asistencia

-- Evalúo si cumple el mínimo de asistencia requerido
IF @asistencia >= 75
BEGIN
    SELECT @alumno AS Alumno, 'Puede rendir examen' AS Estado;
END
ELSE
BEGIN
    SELECT @alumno AS Alumno, 'No puede rendir examen' AS Estado;
END
```

**Resultado:** (70 < 75, entra al ELSE)

| Alumno | Estado |
|--------|--------|
| Valentina Cruz | No puede rendir examen |

### 📝 Ejercicio para resolver

> Un alumno tiene nota promedio `6.1`. Si su promedio es mayor o igual a `5.5`, muestra el mensaje *"Excelente rendimiento"*. Si está entre `4.0` y `5.4`, muestra *"Rendimiento normal"*. Si es menor a `4.0`, muestra *"Requiere apoyo"*.
>
> **Pista:** Puedes usar `IF ... ELSE IF ... ELSE`.

---

## 📌 Tema 4 — CASE

### 🟢 Explicación simple

`CASE` es como un `IF ELSE` más ordenado cuando tienes **múltiples condiciones**. En lugar de escribir muchos `IF ELSE IF ELSE IF`, usas `CASE` para evaluar un valor y asignar un resultado según cada caso.

### 🏠 Analogía

Imagina que eres un semáforo:  
- Si la luz es **roja** → *detente*.  
- Si la luz es **amarilla** → *precaución*.  
- Si la luz es **verde** → *avanza*.  

Eso es exactamente un `CASE`: evalúas algo y según el valor, tienes una respuesta diferente.

### 📋 Sintaxis

```sql
-- Forma 1: CASE con valor exacto
CASE columna_o_variable
    WHEN valor1 THEN resultado1
    WHEN valor2 THEN resultado2
    ELSE resultado_por_defecto
END

-- Forma 2: CASE con condiciones (más flexible)
CASE
    WHEN condición1 THEN resultado1
    WHEN condición2 THEN resultado2
    ELSE resultado_por_defecto
END
```

### 💻 Ejemplo comentado línea por línea

```sql
-- Quiero mostrar el estado de aprobación según la nota del alumno
SELECT 
    e.EvaluacionID,
    e.Nota,
    -- El CASE evalúa el valor de la nota y asigna un texto descriptivo
    CASE 
        WHEN e.Nota >= 6.0 THEN 'Sobresaliente'   -- nota muy alta
        WHEN e.Nota >= 5.0 THEN 'Bueno'            -- nota buena
        WHEN e.Nota >= 4.0 THEN 'Suficiente'       -- nota mínima para aprobar
        WHEN e.Nota >= 3.0 THEN 'Reprobado'        -- nota insuficiente
        ELSE                     'Muy deficiente'  -- nota muy baja o nula
    END AS EstadoNota   -- nombre de la columna calculada
FROM Evaluacion e;
```

### ✅ Resultado esperado (ejemplo con datos)

| EvaluacionID | Nota | EstadoNota |
|---|---|---|
| 1 | 6.5 | Sobresaliente |
| 2 | 4.8 | Suficiente |
| 3 | 3.2 | Reprobado |
| 4 | 5.1 | Bueno |

### ❌ Errores típicos

```sql
-- ERROR: Olvidar el END al cerrar el CASE
SELECT 
    Nota,
    CASE 
        WHEN Nota >= 4.0 THEN 'Aprobado'
        ELSE 'Reprobado'
    -- ❌ Falta el END aquí
AS Estado
FROM Evaluacion;

-- CORRECTO:
SELECT 
    Nota,
    CASE 
        WHEN Nota >= 4.0 THEN 'Aprobado'
        ELSE 'Reprobado'
    END AS Estado   -- ✅ END es obligatorio
FROM Evaluacion;
```

### 🧩 Ejercicio guiado

**Enunciado:** Muestra todos los alumnos matriculados con su porcentaje de asistencia y una columna que diga *"Habilitado"* si la asistencia es >= 75, o *"No habilitado"* si es menor.

```sql
SELECT 
    a.Nombre                     AS NombreAlumno,
    m.Asistencia                 AS PorcentajeAsistencia,
    -- CASE evalúa el porcentaje y asigna la etiqueta correspondiente
    CASE
        WHEN m.Asistencia >= 75 THEN 'Habilitado'
        ELSE                         'No habilitado'
    END AS EstadoAsistencia
FROM Matricula m
-- Uno la tabla Matricula con Alumno para obtener el nombre
INNER JOIN Alumno a ON a.AlumnoID = m.AlumnoID;
```

### 📝 Ejercicio para resolver

> Escribe una consulta sobre la tabla `Evaluacion` que muestre la nota de cada evaluación y una columna `ConceptoNota` que muestre:
> - `'Excelente'` si la nota es mayor o igual a 6.5
> - `'Bueno'` si está entre 5.0 y 6.4
> - `'Aprobado'` si está entre 4.0 y 4.9
> - `'Reprobado'` si es menor a 4.0

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 2

1. Escribe un bloque IF ELSE que determine si un alumno cuya nota está en una variable `@nota DECIMAL(4,1)` está aprobado o reprobado (nota mínima: 4.0).
2. ¿Cuál es la diferencia entre `IF ELSE` y `CASE`? ¿Cuándo usarías cada uno?
3. Dado el siguiente código, **¿qué produce?**
   ```sql
   DECLARE @asistencia INT;
   SET @asistencia = 80;
   IF @asistencia >= 75
   BEGIN
       SELECT 'Aprobado por asistencia';
   END
   ELSE
   BEGIN
       SELECT 'Reprobado por asistencia';
   END
   ```
4. Escribe una consulta SELECT sobre la tabla `Evaluacion` que use `CASE` para mostrar una columna `NivelNota` con los valores: `'Alto'` (nota >= 5.0), `'Medio'` (entre 4.0 y 4.9), `'Bajo'` (menor a 4.0).
5. ¿Qué pasa si ninguna condición del CASE se cumple y no pusiste `ELSE`? El resultado será `NULL`.

---
---

# NIVEL 3 — Repetición: WHILE

> **¿Qué aprenderás aquí?**
> A repetir un bloque de código mientras se cumpla una condición, como un bucle.

---

## 📌 Tema 5 — WHILE

### 🟢 Explicación simple

`WHILE` repite un bloque de instrucciones **mientras una condición sea verdadera**. Cuando la condición deja de ser verdadera, el ciclo se detiene.

### 🏠 Analogía

Imagina que debes **revisar exámenes uno por uno**:
> *"MIENTRAS queden exámenes en la pila, toma uno, califícalo y ponlo en la otra pila."*

Cuando ya no quedan exámenes (condición falsa), dejas de repetir.

### 📋 Sintaxis

```sql
WHILE condición
BEGIN
    -- instrucciones que se repiten
    
    -- ⚠️ MUY IMPORTANTE: dentro del WHILE debes modificar
    -- la variable de la condición, o el ciclo nunca terminará (bucle infinito)
END
```

### 💻 Ejemplo comentado línea por línea

```sql
-- Simulo la entrega de notas: voy del alumno 1 al 5
DECLARE @contador INT;

-- Inicializo el contador en 1 (empiezo desde el primer alumno)
SET @contador = 1;

-- Mientras el contador sea menor o igual a 5, repito el bloque
WHILE @contador <= 5
BEGIN
    -- Muestro el número de alumno actual
    SELECT 'Procesando alumno número: ' + CAST(@contador AS VARCHAR(5)) AS Mensaje;
    
    -- Aumento el contador en 1 para avanzar al siguiente alumno
    -- SIN ESTA LÍNEA, el ciclo sería infinito ⚠️
    SET @contador = @contador + 1;
END

-- Cuando @contador llega a 6, la condición 6 <= 5 es falsa y el ciclo se detiene
SELECT 'Proceso completado' AS Mensaje;
```

### ✅ Resultado esperado

| Mensaje |
|---------|
| Procesando alumno número: 1 |
| Procesando alumno número: 2 |
| Procesando alumno número: 3 |
| Procesando alumno número: 4 |
| Procesando alumno número: 5 |
| Proceso completado |

### ❌ Errores típicos

```sql
-- ERROR: Bucle infinito (olvidar incrementar el contador)
DECLARE @i INT;
SET @i = 1;

WHILE @i <= 5
BEGIN
    SELECT 'Alumno: ' + CAST(@i AS VARCHAR(5));
    -- ❌ Nunca cambia @i, el ciclo se repite para siempre
END

-- CORRECTO: Siempre incrementa (o modifica) la variable de control
WHILE @i <= 5
BEGIN
    SELECT 'Alumno: ' + CAST(@i AS VARCHAR(5));
    SET @i = @i + 1;  -- ✅ Avanza el contador
END
```

### 🧩 Ejercicio guiado

**Enunciado:** Usa un `WHILE` para simular la acumulación de notas de 3 evaluaciones y calcular el promedio.

```sql
DECLARE @suma      DECIMAL(6,2);
DECLARE @contador  INT;
DECLARE @nota      DECIMAL(4,1);
DECLARE @promedio  DECIMAL(4,2);

-- Inicializo la suma en 0 y el contador en 1
SET @suma     = 0;
SET @contador = 1;

-- Notas del alumno (en la realidad vendrían de una tabla)
-- Simulo con un CASE según el contador
WHILE @contador <= 3
BEGIN
    -- Asigno nota según la iteración actual
    SET @nota = CASE @contador
                    WHEN 1 THEN 5.5
                    WHEN 2 THEN 4.0
                    WHEN 3 THEN 6.0
                END;
    
    -- Acumulo la nota en la suma
    SET @suma = @suma + @nota;
    
    -- Muestro el progreso
    SELECT 'Evaluación ' + CAST(@contador AS VARCHAR(5)) + 
           ': Nota = ' + CAST(@nota AS VARCHAR(10)) AS Progreso;
    
    -- Avanzo al siguiente
    SET @contador = @contador + 1;
END

-- Calculo el promedio dividiendo la suma entre 3
SET @promedio = @suma / 3;

SELECT @promedio AS PromedioFinal;
```

**Resultado:**
| PromedioFinal |
|---|
| 5.17 |

### 📝 Ejercicio para resolver

> Escribe un bloque `WHILE` que muestre los números del 10 al 1 en orden **descendente** (de mayor a menor). Debe mostrar cada número en una columna llamada `Conteo`.
>
> **Pista:** En lugar de sumar 1 al contador, réstale 1.

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 3

1. ¿Qué es un bucle infinito y cómo se evita en un `WHILE`?
2. Escribe un `WHILE` que sume los números del 1 al 10 y muestre el resultado final.
3. Dado el código:
   ```sql
   DECLARE @n INT;
   SET @n = 5;
   WHILE @n > 0
   BEGIN
       SELECT @n AS Valor;
       SET @n = @n - 1;
   END
   ```
   ¿Cuántas filas produce? ¿Cuáles son los valores?
4. ¿Qué diferencia hay entre `WHILE` e `IF`?
5. ¿Para qué sirve `BREAK` dentro de un `WHILE`? (Salir del ciclo antes de que la condición sea falsa).

---
---

# NIVEL 4 — Variables en consultas SQL

> **¿Qué aprenderás aquí?**
> A usar variables dentro de instrucciones `SELECT`, `INSERT` y `UPDATE`. Esto combina lo que sabes de variables con las consultas que ya conoces.

---

## 📌 Tema 6 — Variables dentro de SELECT

### 🟢 Explicación simple

Puedes usar una variable en el `WHERE` de un `SELECT` para filtrar datos dinámicamente. También puedes **guardar el resultado de una consulta dentro de una variable**.

### 💻 Ejemplo 1 — Usar variable como filtro

```sql
-- Quiero ver las evaluaciones de una asignatura específica
DECLARE @asignaturaID INT;

-- Guardo el ID de la asignatura que me interesa
SET @asignaturaID = 3;

-- Uso la variable en el WHERE en lugar de un valor fijo
SELECT 
    e.EvaluacionID,
    e.TipoEval,
    e.Nota
FROM Evaluacion e
INNER JOIN Matricula m ON m.MatriculaID = e.MatriculaID
WHERE m.AsignaturaID = @asignaturaID;   -- filtra solo la asignatura 3
```

### 💻 Ejemplo 2 — Guardar resultado de SELECT en variable

```sql
-- Quiero saber cuántos alumnos hay en total
DECLARE @totalAlumnos INT;

-- SELECT INTO variable: el resultado de COUNT se guarda en @totalAlumnos
SELECT @totalAlumnos = COUNT(*) 
FROM Alumno;

-- Muestro el resultado
SELECT @totalAlumnos AS TotalAlumnos;
```

### 💻 Ejemplo 3 — Calcular promedio y guardar en variable

```sql
-- Calculo el promedio de notas de la asignatura 2
DECLARE @asignaturaID INT;
DECLARE @promedio     DECIMAL(4,2);

SET @asignaturaID = 2;

-- Guardo el promedio en la variable
SELECT @promedio = AVG(e.Nota)
FROM Evaluacion e
INNER JOIN Matricula m ON m.MatriculaID = e.MatriculaID
WHERE m.AsignaturaID = @asignaturaID;

-- Genero un mensaje con el resultado
SELECT 'Promedio de la asignatura ' + 
       CAST(@asignaturaID AS VARCHAR(5)) + 
       ': ' + CAST(@promedio AS VARCHAR(10)) AS Informe;
```

### ❌ Errores típicos

```sql
-- ERROR: Esperar que SELECT guarde múltiples filas en una variable
DECLARE @nombre VARCHAR(100);

SELECT @nombre = Nombre FROM Alumno;  -- ❌ Si hay más de 1 alumno,
                                       -- solo guarda el ÚLTIMO valor

-- CORRECTO: Si quieres un solo valor, usa condiciones para filtrar a 1 fila
SELECT @nombre = Nombre FROM Alumno WHERE AlumnoID = 5;  -- ✅ 1 sola fila
```

### 🧩 Ejercicio guiado

**Enunciado:** Guarda en variables el nombre del alumno con ID 1 y la cantidad de evaluaciones que tiene. Luego muestra un mensaje descriptivo.

```sql
DECLARE @nombreAlumno    VARCHAR(100);
DECLARE @cantEvaluaciones INT;

-- Obtengo el nombre del alumno con ID 1
SELECT @nombreAlumno = Nombre 
FROM Alumno 
WHERE AlumnoID = 1;

-- Cuento las evaluaciones que tiene ese alumno
SELECT @cantEvaluaciones = COUNT(*)
FROM Evaluacion e
INNER JOIN Matricula m ON m.MatriculaID = e.MatriculaID
WHERE m.AlumnoID = 1;

-- Muestro el resultado
SELECT 
    @nombreAlumno    AS Alumno,
    @cantEvaluaciones AS CantidadEvaluaciones;
```

### 📝 Ejercicio para resolver

> Guarda en una variable el promedio general de notas de todos los alumnos (tabla `Evaluacion`, columna `Nota`). Luego muestra un mensaje que diga: *"El promedio general de la institución es: X.XX"*.

---

## 📌 Tema 7 — Variables dentro de INSERT

### 🟢 Explicación simple

Puedes usar variables para construir dinámicamente los valores que insertas en una tabla. Esto es útil cuando los datos vienen de una entrada o de cálculos previos.

### 💻 Ejemplo comentado

```sql
-- Registro una nueva matrícula usando variables
DECLARE @alumnoID       INT;
DECLARE @asignaturaID   INT;
DECLARE @fecha          DATE;
DECLARE @asistencia     INT;

-- Asigno los datos del nuevo registro
SET @alumnoID       = 10;
SET @asignaturaID   = 2;
SET @fecha          = GETDATE();   -- GETDATE() obtiene la fecha y hora actual
SET @asistencia     = 100;          -- alumno nuevo, empieza con 100%

-- Inserto usando las variables en lugar de valores fijos
INSERT INTO Matricula (AlumnoID, AsignaturaID, FechaMatricula, Asistencia)
VALUES (@alumnoID, @asignaturaID, @fecha, @asistencia);

-- Confirmo la inserción
SELECT 'Matrícula registrada correctamente' AS Resultado;
```

### 📝 Ejercicio para resolver

> Declara variables para insertar una nueva evaluación: `MatriculaID = 5`, `TipoEval = 'Prueba Final'`, `Nota = 5.5`. Escribe el `INSERT` usando esas variables.

---

## 📌 Tema 8 — Variables dentro de UPDATE

### 🟢 Explicación simple

De la misma forma, puedes usar variables en el `SET` y en el `WHERE` de un `UPDATE`.

### 💻 Ejemplo comentado

```sql
-- Actualizo la nota de una evaluación específica
DECLARE @evaluacionID   INT;
DECLARE @nuevaNota      DECIMAL(4,1);

SET @evaluacionID = 7;    -- ID de la evaluación a modificar
SET @nuevaNota    = 6.0;  -- nueva nota corregida

-- Actualizo usando variables en SET y WHERE
UPDATE Evaluacion
SET    Nota = @nuevaNota           -- uso la variable en el SET
WHERE  EvaluacionID = @evaluacionID;  -- uso la variable en el WHERE

-- Verifico el cambio
SELECT EvaluacionID, Nota 
FROM Evaluacion 
WHERE EvaluacionID = @evaluacionID;
```

### 📝 Ejercicio para resolver

> Escribe un UPDATE que actualice la asistencia de un alumno en la tabla `Matricula`. Guarda en variables el `MatriculaID` (valor: 3) y el nuevo porcentaje de asistencia (valor: 88). Realiza el update y luego verifica el resultado con un SELECT.

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 4

1. Escribe una consulta que guarde en una variable el promedio de notas del alumno con ID 2 y luego lo muestre.
2. ¿Qué pasa si un `SELECT @var = columna FROM tabla` retorna más de una fila?
3. Escribe un bloque que inserte un nuevo alumno en la tabla `Alumno` usando variables para todos los campos.
4. Escribe un `UPDATE` que cambie el `TipoEval` de `'Prueba 1'` a `'Control 1'` en la tabla `Evaluacion` para un `EvaluacionID` guardado en una variable.
5. ¿Cuál es la ventaja de usar variables en un `INSERT` o `UPDATE` en lugar de valores fijos?

---
---

# NIVEL 5 — Manejo de Errores: TRY/CATCH y TRANSACTION

> **¿Qué aprenderás aquí?**
> A proteger tu código de errores inesperados y a garantizar que las operaciones críticas se realicen completas o no se realicen en absoluto.

---

## 📌 Tema 9 — TRY / CATCH

### 🟢 Explicación simple

`TRY/CATCH` es un mecanismo para **capturar errores** que ocurren durante la ejecución. En el bloque `TRY` pones el código que podría fallar. Si algo sale mal, en lugar de mostrar un error feo al usuario, el control salta al bloque `CATCH` donde tú decides qué mensaje mostrar o qué hacer.

### 🏠 Analogía

Imagina que estás **cocinando por primera vez**:
- `TRY` = intentas seguir la receta.
- `CATCH` = si se quema algo, en lugar de tirar todo a la basura, lees el manual de emergencia y actúas.

Sin TRY/CATCH, un error detiene todo el programa. Con TRY/CATCH, puedes manejarlo con elegancia.

### 📋 Sintaxis

```sql
BEGIN TRY
    -- Código que intentas ejecutar (puede fallar)
END TRY
BEGIN CATCH
    -- Código que se ejecuta si ocurrió un error
    -- Funciones útiles dentro del CATCH:
    --   ERROR_NUMBER()  → número del error
    --   ERROR_MESSAGE() → descripción del error
    --   ERROR_LINE()    → línea donde ocurrió el error
END CATCH
```

### 💻 Ejemplo comentado línea por línea

```sql
-- Intento actualizar la nota de una evaluación
-- Si el EvaluacionID no existe o hay un problema, el CATCH lo captura

DECLARE @evaluacionID INT;
DECLARE @nuevaNota    DECIMAL(4,1);

SET @evaluacionID = 999;   -- ID que probablemente no existe
SET @nuevaNota    = 6.5;

BEGIN TRY
    -- Intento hacer el UPDATE
    UPDATE Evaluacion
    SET    Nota = @nuevaNota
    WHERE  EvaluacionID = @evaluacionID;
    
    -- Si llegué aquí, no hubo error
    SELECT 'Nota actualizada correctamente' AS Resultado;
    
END TRY
BEGIN CATCH
    -- Si hubo un error, capturo la información y la muestro
    SELECT 
        'Ocurrió un error' AS Resultado,
        ERROR_NUMBER()     AS NumeroError,
        ERROR_MESSAGE()    AS DescripcionError,
        ERROR_LINE()       AS LineaDelError;
END CATCH
```

### ✅ Resultado esperado (si el ID no existe)

> En este caso el UPDATE no falla (simplemente no actualiza ninguna fila), pero si hubiera una violación de clave foránea u otro error, el CATCH lo capturaría. Para demostrar el CATCH en acción:

```sql
BEGIN TRY
    -- Esto fallará: intentar dividir por cero
    SELECT 1 / 0 AS Resultado;
END TRY
BEGIN CATCH
    SELECT 
        'Error capturado' AS Estado,
        ERROR_MESSAGE()   AS Detalle;
END CATCH
```

| Estado | Detalle |
|--------|---------|
| Error capturado | Divide by zero error encountered. |

### ❌ Errores típicos

```sql
-- ERROR: Creer que TRY/CATCH captura TODOS los errores en cualquier contexto
-- Algunos errores de compilación (como sintaxis incorrecta) NO los captura.
-- TRY/CATCH captura errores de EJECUCIÓN, no de compilación.

-- ERROR: Olvidar BEGIN/END
BEGIN TRY
    SELECT 1/0;
END TRY    -- ❌ Falta BEGIN CATCH
    SELECT 'Error';
END CATCH

-- CORRECTO:
BEGIN TRY
    SELECT 1/0;
END TRY
BEGIN CATCH          -- ✅ BEGIN CATCH es obligatorio
    SELECT 'Error: ' + ERROR_MESSAGE();
END CATCH
```

### 🧩 Ejercicio guiado

**Enunciado:** Intenta insertar una nueva evaluación. Si ocurre algún error (por ejemplo, MatriculaID que no existe), muestra el mensaje de error.

```sql
BEGIN TRY
    -- Intento insertar una evaluación con un MatriculaID inválido
    INSERT INTO Evaluacion (MatriculaID, TipoEval, Nota)
    VALUES (9999, 'Prueba Final', 6.0);
    -- Si hay FK constraint, esto fallará
    
    SELECT 'Evaluación insertada correctamente' AS Resultado;
END TRY
BEGIN CATCH
    SELECT 
        'No se pudo insertar la evaluación' AS Resultado,
        ERROR_MESSAGE()                      AS Detalle;
END CATCH
```

### 📝 Ejercicio para resolver

> Escribe un bloque TRY/CATCH que intente actualizar la nota del `EvaluacionID = 1` a un valor de `10.0` (que viola el rango normal). Dentro del CATCH, muestra el número de error y el mensaje de error.

---

## 📌 Tema 10 — TRANSACTION

### 🟢 Explicación simple

Una **transacción** agrupa varias instrucciones SQL para que se ejecuten **todas juntas o ninguna**. Si algo falla a mitad del proceso, se puede "deshacer" todo lo que ya se hizo (`ROLLBACK`). Si todo sale bien, se confirma todo definitivamente (`COMMIT`).

### 🏠 Analogía

Imagina una **transferencia bancaria**:
1. Se descuenta dinero de la cuenta de origen.
2. Se agrega dinero a la cuenta de destino.

Si el paso 1 ocurre pero el paso 2 falla (por ejemplo, la cuenta destino no existe), sería un desastre. La transacción garantiza que **si el paso 2 falla, el paso 1 también se deshace**. O se hace todo, o no se hace nada.

### 📋 Sintaxis

```sql
BEGIN TRANSACTION;  -- Inicio de la transacción

    -- Instrucciones SQL

    IF (todo salió bien)
        COMMIT TRANSACTION;    -- Confirmo: los cambios son definitivos
    ELSE
        ROLLBACK TRANSACTION;  -- Deshago: los cambios se revierten
```

### 💻 Ejemplo comentado línea por línea

```sql
-- Registro una matrícula y su primera evaluación.
-- Las dos operaciones deben ocurrir juntas o ninguna.

DECLARE @alumnoID     INT;
DECLARE @asignaturaID INT;
DECLARE @matriculaID  INT;
DECLARE @error        INT;

SET @alumnoID     = 5;
SET @asignaturaID = 3;

BEGIN TRY
    BEGIN TRANSACTION;  -- Inicio la transacción
    
        -- Paso 1: Inserto la matrícula
        INSERT INTO Matricula (AlumnoID, AsignaturaID, FechaMatricula, Asistencia)
        VALUES (@alumnoID, @asignaturaID, GETDATE(), 100);
        
        -- Paso 2: Obtengo el ID de la matrícula recién insertada
        SET @matriculaID = SCOPE_IDENTITY();
        -- SCOPE_IDENTITY() devuelve el último ID autogenerado en esta sesión
        
        -- Paso 3: Inserto la primera evaluación para esa matrícula
        INSERT INTO Evaluacion (MatriculaID, TipoEval, Nota)
        VALUES (@matriculaID, 'Prueba 1', 5.0);
        
    COMMIT TRANSACTION;  -- Todo salió bien → confirmo los cambios
    SELECT 'Matrícula y evaluación registradas correctamente' AS Resultado;
    
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;  -- Algo falló → deshago todo
    SELECT 
        'Error: se revirtieron todos los cambios' AS Resultado,
        ERROR_MESSAGE() AS Detalle;
END CATCH
```

### ✅ Resultado esperado (sin errores)

| Resultado |
|-----------|
| Matrícula y evaluación registradas correctamente |

### ✅ Resultado esperado (con error en paso 3)

| Resultado | Detalle |
|-----------|---------|
| Error: se revirtieron todos los cambios | [mensaje del error] |

> **Importante:** Si ocurre un error en el paso 3, el INSERT del paso 1 también se revierte. La base de datos queda exactamente como estaba antes.

### ❌ Errores típicos

```sql
-- ERROR: Olvidar el ROLLBACK en el CATCH
BEGIN TRY
    BEGIN TRANSACTION;
    INSERT INTO Alumno ... ;
    INSERT INTO Matricula ... ;  -- Falla aquí
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    -- ❌ Sin ROLLBACK, la transacción queda "colgada" (pendiente)
    SELECT ERROR_MESSAGE();
END CATCH

-- CORRECTO: Siempre incluir ROLLBACK en el CATCH
BEGIN CATCH
    ROLLBACK TRANSACTION;  -- ✅
    SELECT ERROR_MESSAGE();
END CATCH
```

### 🧩 Ejercicio guiado

**Enunciado:** Actualiza la nota de dos evaluaciones diferentes dentro de una transacción. Si alguna actualización falla, revierta ambas.

```sql
DECLARE @eval1 INT;
DECLARE @eval2 INT;

SET @eval1 = 1;
SET @eval2 = 2;

BEGIN TRY
    BEGIN TRANSACTION;
    
        -- Actualizo la primera evaluación
        UPDATE Evaluacion SET Nota = 5.5 WHERE EvaluacionID = @eval1;
        
        -- Actualizo la segunda evaluación
        UPDATE Evaluacion SET Nota = 6.0 WHERE EvaluacionID = @eval2;
        
    COMMIT TRANSACTION;
    SELECT 'Ambas notas actualizadas correctamente' AS Resultado;
    
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;
    SELECT 
        'Error al actualizar notas. Se revirtieron los cambios' AS Resultado,
        ERROR_MESSAGE() AS Detalle;
END CATCH
```

### 📝 Ejercicio para resolver

> Escribe una transacción que:
> 1. Inserte un nuevo alumno en la tabla `Alumno`.
> 2. Inserte una matrícula para ese alumno en `Matricula`.
>
> Si cualquiera de los dos `INSERT` falla, se deben revertir ambos. Usa `TRY/CATCH` y `TRANSACTION`.

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 5

1. ¿Qué diferencia hay entre `COMMIT` y `ROLLBACK`?
2. ¿Para qué sirve `BEGIN TRY / BEGIN CATCH`? ¿Qué hace el `CATCH` exactamente?
3. ¿Qué función usarías para obtener el mensaje del error dentro de un `CATCH`?
4. Dado este código, ¿qué pasará si el segundo INSERT falla?
   ```sql
   BEGIN TRANSACTION;
   INSERT INTO Alumno VALUES (100, 'Pedro', '2000-01-01', 'pedro@mail.com');
   INSERT INTO Matricula VALUES (200, 100, 1, GETDATE(), 100);
   COMMIT TRANSACTION;
   ```
5. ¿Por qué es importante usar transacciones cuando se hacen múltiples cambios relacionados en la base de datos?

---
---

# NIVEL 6 — Funciones

> **¿Qué aprenderás aquí?**
> A crear tus propias funciones: pequeñas "máquinas" que reciben datos, hacen un cálculo y devuelven un resultado.

---

## 📌 Tema 11 — FUNCTION (Función escalar)

### 🟢 Explicación simple

Una **función** es un bloque de código reutilizable que:
1. Recibe uno o más datos de entrada (parámetros).
2. Realiza una operación.
3. **Devuelve un único resultado**.

Una vez creada, puedes llamarla desde cualquier consulta, igual que usas funciones nativas como `LEN()`, `UPPER()` o `AVG()`.

### 🏠 Analogía

Una función es como una **calculadora de bolsillo**:
- Le das los valores (notas).
- Presionas el botón (llamas la función).
- Te devuelve el resultado (promedio).

No necesitas saber cómo funciona por dentro. Solo necesitas darle los datos y recoger el resultado.

### 📋 Sintaxis

```sql
-- CREAR la función
CREATE FUNCTION esquema.NombreFuncion
(
    @parametro1 TipoDato,
    @parametro2 TipoDato
)
RETURNS TipoDatoDeRetorno
AS
BEGIN
    DECLARE @resultado TipoDatoDeRetorno;
    
    -- Lógica de la función
    
    RETURN @resultado;  -- Devuelve el resultado
END;
GO

-- USAR la función
SELECT dbo.NombreFuncion(valor1, valor2);
```

> **Nota:** En SQL Server siempre usamos `dbo.` como prefijo del esquema para las funciones y procedimientos propios.

### 💻 Ejemplo 1 — Función para obtener el estado de un alumno según su nota

```sql
-- CREACIÓN de la función
CREATE FUNCTION dbo.fn_EstadoNota
(
    @nota DECIMAL(4,1)   -- parámetro de entrada: la nota del alumno
)
RETURNS VARCHAR(20)      -- tipo de dato que devuelve la función
AS
BEGIN
    DECLARE @estado VARCHAR(20);  -- variable local para el resultado
    
    -- Determino el estado según la nota
    SET @estado = CASE
                      WHEN @nota >= 4.0 THEN 'Aprobado'
                      ELSE                   'Reprobado'
                  END;
    
    RETURN @estado;  -- devuelvo el resultado
END;
GO
```

```sql
-- USO de la función en una consulta
SELECT 
    e.EvaluacionID,
    e.Nota,
    dbo.fn_EstadoNota(e.Nota) AS Estado   -- llamo la función por cada fila
FROM Evaluacion e;
```

### ✅ Resultado esperado

| EvaluacionID | Nota | Estado |
|---|---|---|
| 1 | 6.5 | Aprobado |
| 2 | 3.8 | Reprobado |
| 3 | 5.0 | Aprobado |

### 💻 Ejemplo 2 — Función para calcular la edad de un alumno

```sql
-- Función que calcula la edad a partir de la fecha de nacimiento
CREATE FUNCTION dbo.fn_CalcularEdad
(
    @fechaNac DATE   -- recibo la fecha de nacimiento
)
RETURNS INT          -- devuelvo la edad como número entero
AS
BEGIN
    DECLARE @edad INT;
    
    -- DATEDIFF calcula la diferencia entre dos fechas en años
    SET @edad = DATEDIFF(YEAR, @fechaNac, GETDATE());
    
    RETURN @edad;
END;
GO
```

```sql
-- Uso de la función: muestro el nombre y la edad de cada alumno
SELECT 
    Nombre,
    FechaNac,
    dbo.fn_CalcularEdad(FechaNac) AS EdadActual
FROM Alumno;
```

### ❌ Errores típicos

```sql
-- ERROR 1: Olvidar GO después de crear la función
CREATE FUNCTION dbo.fn_EstadoNota(...)
...
END
-- ❌ Sin GO, si intentas usar la función inmediatamente, puede fallar

-- CORRECTO:
END;
GO  -- ✅ GO separa los lotes de ejecución

-- ERROR 2: Intentar modificar datos dentro de una función escalar
CREATE FUNCTION dbo.fn_Prueba(@id INT)
RETURNS INT
AS
BEGIN
    INSERT INTO Alumno VALUES ...;  -- ❌ Las funciones escalares NO pueden modificar tablas
    RETURN 1;
END;
GO
```

### 🧩 Ejercicio guiado

**Enunciado:** Crea una función que reciba un porcentaje de asistencia y devuelva `'Habilitado'` si es >= 75, o `'No habilitado'` si es menor.

```sql
CREATE FUNCTION dbo.fn_EstadoAsistencia
(
    @asistencia INT   -- porcentaje de asistencia como parámetro
)
RETURNS VARCHAR(20)
AS
BEGIN
    DECLARE @estado VARCHAR(20);
    
    -- Evalúo el porcentaje y asigno el estado
    IF @asistencia >= 75
        SET @estado = 'Habilitado';
    ELSE
        SET @estado = 'No habilitado';
    
    RETURN @estado;
END;
GO
```

```sql
-- Uso: muestro todos los alumnos con su estado de asistencia
SELECT 
    a.Nombre,
    m.Asistencia,
    dbo.fn_EstadoAsistencia(m.Asistencia) AS EstadoAsistencia
FROM Matricula m
INNER JOIN Alumno a ON a.AlumnoID = m.AlumnoID;
```

### 📝 Ejercicio para resolver

> Crea una función llamada `dbo.fn_PromedioAlumno` que reciba un `@alumnoID INT` y devuelva el promedio de notas de ese alumno (tipo `DECIMAL(4,2)`). La función debe consultar la tabla `Evaluacion` haciendo `JOIN` con `Matricula`.

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 6

1. ¿Qué devuelve una función escalar? ¿Cuántos valores puede devolver?
2. ¿Con qué instrucción se devuelve el valor en una función?
3. Escribe una función que reciba una nota y devuelva `1` si el alumno está aprobado (nota >= 4.0) o `0` si está reprobado.
4. ¿Por qué se escribe `dbo.` antes del nombre de la función al usarla?
5. ¿Cuál es la diferencia entre una función y un procedimiento almacenado?

---
---

# NIVEL 7 — Procedimientos Almacenados

> **¿Qué aprenderás aquí?**
> A crear procedimientos almacenados: bloques de código que ejecutan múltiples acciones, reciben parámetros y pueden devolver resultados.

---

## 📌 Tema 12 — Procedimiento almacenado básico

### 🟢 Explicación simple

Un **procedimiento almacenado** (Stored Procedure o SP) es como una **función más poderosa**: puede ejecutar múltiples instrucciones SQL (SELECT, INSERT, UPDATE, DELETE), contener lógica, y puede o no devolver resultados. Se guarda en la base de datos y se puede reutilizar.

### 🏠 Analogía

Un procedimiento almacenado es como una **receta de cocina guardada en el libro de recetas**:
- Tiene un nombre (para encontrarla).
- Puede recibir ingredientes (parámetros).
- Sigue una serie de pasos (instrucciones SQL).
- Produce un resultado (consulta, mensaje, etc.).

La diferencia con una función es que la receta puede hacer muchas cosas (freír, hornear, mezclar), mientras que una función solo tiene una tarea específica y devuelve un único valor.

### 📋 Sintaxis

```sql
-- CREAR el procedimiento
CREATE PROCEDURE dbo.NombreProcedimiento
    @parametro1 TipoDato,
    @parametro2 TipoDato
AS
BEGIN
    -- instrucciones SQL
    SET NOCOUNT ON;  -- buena práctica: evita mensajes "x filas afectadas"
    
    -- código aquí
END;
GO

-- EJECUTAR el procedimiento
EXEC dbo.NombreProcedimiento valor1, valor2;
-- o también:
EXECUTE dbo.NombreProcedimiento @parametro1 = valor1, @parametro2 = valor2;
```

---

## 📌 Tema 13 — Parámetros de entrada

### 🟢 Explicación simple

Los **parámetros de entrada** son los datos que le pasas al procedimiento cuando lo llamas. Es como darle los ingredientes a la receta: el procedimiento los usa para hacer su trabajo.

### 💻 Ejemplo comentado — SP para ver notas de un alumno

```sql
-- CREACIÓN: procedimiento que recibe el ID de un alumno y muestra sus notas
CREATE PROCEDURE dbo.sp_VerNotasAlumno
    @alumnoID INT   -- parámetro de entrada
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Consulto las notas del alumno recibido como parámetro
    SELECT 
        a.Nombre           AS NombreAlumno,
        asig.Nombre        AS Asignatura,
        e.TipoEval         AS TipoEvaluacion,
        e.Nota             AS Nota,
        dbo.fn_EstadoNota(e.Nota) AS Estado
    FROM Alumno a
    INNER JOIN Matricula  m    ON m.AlumnoID     = a.AlumnoID
    INNER JOIN Asignatura asig ON asig.AsignaturaID = m.AsignaturaID
    INNER JOIN Evaluacion e    ON e.MatriculaID  = m.MatriculaID
    WHERE a.AlumnoID = @alumnoID;   -- filtro por el parámetro recibido
END;
GO
```

```sql
-- EJECUCIÓN: llamo al procedimiento pasándole el ID del alumno que quiero ver
EXEC dbo.sp_VerNotasAlumno @alumnoID = 3;
```

### ✅ Resultado esperado

| NombreAlumno | Asignatura | TipoEvaluacion | Nota | Estado |
|---|---|---|---|---|
| María López | Matemáticas | Prueba 1 | 5.5 | Aprobado |
| María López | Matemáticas | Prueba 2 | 4.0 | Aprobado |

### 💻 Ejemplo comentado — SP para registrar una evaluación

```sql
-- CREACIÓN: procedimiento para registrar una nueva evaluación
CREATE PROCEDURE dbo.sp_RegistrarEvaluacion
    @matriculaID INT,
    @tipoEval    VARCHAR(50),
    @nota        DECIMAL(4,1)
AS
BEGIN
    SET NOCOUNT ON;
    
    BEGIN TRY
        -- Validación: la nota debe estar entre 1.0 y 7.0
        IF @nota < 1.0 OR @nota > 7.0
        BEGIN
            SELECT 'Error: La nota debe estar entre 1.0 y 7.0' AS Resultado;
            RETURN;  -- Termina el procedimiento sin insertar
        END
        
        -- Inserto la evaluación
        INSERT INTO Evaluacion (MatriculaID, TipoEval, Nota)
        VALUES (@matriculaID, @tipoEval, @nota);
        
        SELECT 'Evaluación registrada correctamente' AS Resultado;
    END TRY
    BEGIN CATCH
        SELECT 
            'Error al registrar evaluación' AS Resultado,
            ERROR_MESSAGE()                 AS Detalle;
    END CATCH
END;
GO
```

```sql
-- EJECUCIÓN: registro la evaluación 'Final' del alumno en matrícula 1
EXEC dbo.sp_RegistrarEvaluacion 
    @matriculaID = 1, 
    @tipoEval    = 'Examen Final', 
    @nota        = 5.5;
```

---

## 📌 Tema 14 — Parámetros OUTPUT

### 🟢 Explicación simple

Los **parámetros OUTPUT** son una forma de que el procedimiento te "devuelva" uno o más valores al código que lo llamó. Es diferente a un `SELECT` dentro del SP, porque el valor queda guardado en una variable que puedes usar después.

### 🏠 Analogía

Imagina que envías a alguien al supermercado (llamas el procedimiento) con dinero (parámetro de entrada). Esa persona trae el producto **Y te devuelve el vuelto** (parámetro OUTPUT). El vuelto es información que regresa al que hizo el pedido.

### 📋 Sintaxis

```sql
-- Definición del parámetro OUTPUT en el SP
CREATE PROCEDURE dbo.NombreSP
    @entrada   INT,
    @resultado INT OUTPUT   -- parámetro de salida (OUTPUT)
AS
BEGIN
    SET @resultado = ...;   -- se le asigna un valor dentro del SP
END;
GO
```

```sql
-- Llamada al SP con OUTPUT
DECLARE @miResultado INT;   -- variable donde recibiré el valor de salida

EXEC dbo.NombreSP 
    @entrada   = 10,
    @resultado = @miResultado OUTPUT;   -- importante: poner OUTPUT aquí también

SELECT @miResultado AS ValorRecibido;
```

### 💻 Ejemplo completo y comentado

```sql
-- SP que calcula el promedio de notas de un alumno y lo devuelve por OUTPUT
CREATE PROCEDURE dbo.sp_PromedioAlumno
    @alumnoID  INT,               -- parámetro de entrada: ID del alumno
    @promedio  DECIMAL(4,2) OUTPUT -- parámetro de salida: el promedio calculado
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Calculo el promedio y lo guardo en el parámetro OUTPUT
    SELECT @promedio = AVG(e.Nota)
    FROM Evaluacion e
    INNER JOIN Matricula m ON m.MatriculaID = e.MatriculaID
    WHERE m.AlumnoID = @alumnoID;
    
    -- Si no hay notas, devuelvo 0
    IF @promedio IS NULL
        SET @promedio = 0;
END;
GO
```

```sql
-- Llamada al SP y uso del parámetro OUTPUT
DECLARE @promedioCalculado DECIMAL(4,2);   -- variable para recibir el resultado

-- Ejecuto el SP pasando el alumnoID y la variable donde recibiré el promedio
EXEC dbo.sp_PromedioAlumno 
    @alumnoID = 2, 
    @promedio = @promedioCalculado OUTPUT;

-- Ahora @promedioCalculado tiene el valor calculado dentro del SP
-- Puedo usarlo en una consulta posterior
IF @promedioCalculado >= 4.0
    SELECT @promedioCalculado AS Promedio, 'Alumno aprobado' AS Estado;
ELSE
    SELECT @promedioCalculado AS Promedio, 'Alumno reprobado' AS Estado;
```

### ✅ Resultado esperado (si promedio = 5.2)

| Promedio | Estado |
|---|---|
| 5.20 | Alumno aprobado |

### ❌ Errores típicos

```sql
-- ERROR 1: Olvidar la palabra OUTPUT al llamar el procedimiento
DECLARE @prom DECIMAL(4,2);

EXEC dbo.sp_PromedioAlumno 
    @alumnoID = 2, 
    @promedio = @prom;   -- ❌ Falta OUTPUT al final

-- CORRECTO:
EXEC dbo.sp_PromedioAlumno 
    @alumnoID = 2, 
    @promedio = @prom OUTPUT;  -- ✅

-- ERROR 2: No declarar la variable antes de la llamada
EXEC dbo.sp_PromedioAlumno 
    @alumnoID = 2, 
    @promedio = @prom OUTPUT;  -- ❌ @prom no fue declarada previamente

-- CORRECTO:
DECLARE @prom DECIMAL(4,2);   -- ✅ Primero declarar
EXEC dbo.sp_PromedioAlumno 
    @alumnoID = 2, 
    @promedio = @prom OUTPUT;  -- ✅
```

### 🧩 Ejercicio guiado completo

**Enunciado:** Crea un SP que reciba el ID de una asignatura y devuelva por OUTPUT la cantidad de alumnos aprobados y la cantidad de reprobados.

```sql
CREATE PROCEDURE dbo.sp_EstadisticasAsignatura
    @asignaturaID INT,               -- entrada: ID de la asignatura
    @aprobados    INT OUTPUT,        -- salida: cantidad de aprobados
    @reprobados   INT OUTPUT         -- salida: cantidad de reprobados
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Cuento los alumnos con nota >= 4.0 (aprobados)
    SELECT @aprobados = COUNT(DISTINCT m.AlumnoID)
    FROM Evaluacion e
    INNER JOIN Matricula m ON m.MatriculaID = e.MatriculaID
    WHERE m.AsignaturaID = @asignaturaID
      AND e.Nota >= 4.0;
    
    -- Cuento los alumnos con nota < 4.0 (reprobados)
    SELECT @reprobados = COUNT(DISTINCT m.AlumnoID)
    FROM Evaluacion e
    INNER JOIN Matricula m ON m.MatriculaID = e.MatriculaID
    WHERE m.AsignaturaID = @asignaturaID
      AND e.Nota < 4.0;
    
    -- Protejo contra NULL
    IF @aprobados IS NULL SET @aprobados = 0;
    IF @reprobados IS NULL SET @reprobados = 0;
END;
GO
```

```sql
-- Llamada al SP
DECLARE @cantAprobados  INT;
DECLARE @cantReprobados INT;

EXEC dbo.sp_EstadisticasAsignatura
    @asignaturaID = 1,
    @aprobados    = @cantAprobados  OUTPUT,
    @reprobados   = @cantReprobados OUTPUT;

-- Muestro el resumen
SELECT 
    @cantAprobados  AS TotalAprobados,
    @cantReprobados AS TotalReprobados,
    @cantAprobados + @cantReprobados AS TotalAlumnos;
```

### 📝 Ejercicio para resolver

> Crea un procedimiento almacenado llamado `dbo.sp_ActualizarAsistencia` que reciba dos parámetros de entrada:
> - `@matriculaID INT`
> - `@nuevaAsistencia INT`
>
> El SP debe:
> 1. Validar que `@nuevaAsistencia` esté entre 0 y 100. Si no lo está, mostrar un mensaje de error y salir.
> 2. Si es válida, actualizar la asistencia en la tabla `Matricula` para ese `MatriculaID`.
> 3. Mostrar un mensaje de éxito.
>
> Envuelve todo en `TRY/CATCH`.

---

### 🎯 Lo que podría aparecer en el examen recuperativo — Nivel 7

1. ¿Cuál es la diferencia entre una función (`FUNCTION`) y un procedimiento almacenado (`PROCEDURE`)?
2. ¿Qué hace `SET NOCOUNT ON` dentro de un procedimiento almacenado?
3. ¿Cómo se ejecuta un procedimiento almacenado? ¿Qué instrucción se usa?
4. ¿Qué es un parámetro `OUTPUT` y en qué se diferencia de un parámetro de entrada normal?
5. Escribe un procedimiento almacenado que reciba el ID de un alumno por parámetro y devuelva en un `SELECT` su nombre, su promedio de notas y su estado (Aprobado/Reprobado).
6. Dado el siguiente SP, corrígelo:
   ```sql
   CREATE PROCEDURE sp_Prueba
   @id INT,
   @resultado VARCHAR(50) OUTPUT
   AS
   BEGIN
       SELECT @resultado = Nombre FROM Alumno WHERE AlumnoID = @id
   END
   ```
   Y escribe cómo lo llamarías correctamente.

---
---

# 📋 Resumen General — Todo lo que necesitas para el recuperativo

| Nivel | Tema | Clave para recordar |
|-------|------|---------------------|
| 1 | DECLARE / SET | `DECLARE @var tipo;` → `SET @var = valor;` |
| 1 | CONVERT / CAST | Convertir tipos. Para mensajes: `CAST(@num AS VARCHAR)` |
| 2 | IF ELSE | Usa `BEGIN...END` siempre. Sin `;` antes del ELSE |
| 2 | CASE | Siempre cierra con `END`. Usado dentro de SELECT |
| 3 | WHILE | Siempre modifica la variable del ciclo para evitar bucle infinito |
| 4 | Variables en SQL | `SELECT @var = columna FROM tabla WHERE ...` (una sola fila) |
| 5 | TRY/CATCH | `BEGIN TRY ... END TRY BEGIN CATCH ... END CATCH` |
| 5 | TRANSACTION | `BEGIN TRANSACTION` → `COMMIT` (éxito) o `ROLLBACK` (error) |
| 6 | FUNCTION | Recibe parámetros, **devuelve un valor** con `RETURN`. Prefijo `dbo.` |
| 7 | PROCEDURE | Ejecuta acciones. Se llama con `EXEC`. Puede usar `OUTPUT` |

---

## 🚀 Consejos finales para el examen

1. **Lee el enunciado completo** antes de escribir una sola línea de código.
2. **Identifica qué tipo de solución necesitas**: ¿variable simple? ¿IF? ¿SP con OUTPUT?
3. **Siempre declara las variables** antes de usarlas.
4. **El símbolo `@` es obligatorio** en todas las variables T-SQL.
5. **Usa `BEGIN...END`** en IF y WHILE aunque sea una sola línea (evita errores tontos).
6. En procedimientos, **no olvides la palabra `OUTPUT`** tanto en la definición como en la llamada.
7. **Prueba mentalmente tu código**: ¿qué pasa si la condición es verdadera? ¿Y si es falsa?
8. **Escribe comentarios**: ayudan al docente a ver que entiendes lo que haces y pueden darte puntos extra.

---

> **¡Ánimo!** Si llegaste hasta aquí, ya tienes las herramientas para enfrentar el examen recuperativo. Practica cada ejercicio, no te saltes ninguno, y recuerda: los errores son parte del aprendizaje. ¡Tú puedes! 💪

---

*Guía elaborada para examen recuperativo — Lenguaje de Programación de Bases de Datos — T-SQL SQL Server 2022*
