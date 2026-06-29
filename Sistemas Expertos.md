# Resumen: Sistemas Expertos e Ingeniería del Conocimiento

---

## PDF 1 — Sistemas Basados en Reglas
*Luis Valencia Cabrera · Universidad de Sevilla · 2010/2011*

---

### 1. Introducción

Los sistemas basados en reglas son una herramienta eficiente para tratar situaciones complejas que se rigen por reglas deterministas (control de tráfico, transacciones bancarias, sistemas de seguridad, etc.). Constituyen la forma más sencilla de sistema experto y se componen de dos elementos principales:

- **Base de conocimiento** → contiene el conjunto de reglas que define el problema.
- **Motor de inferencia** → saca conclusiones aplicando lógica clásica a esas reglas.

---

### 2. Base de Conocimiento: Hechos y Reglas

| Elemento | Características |
|----------|----------------|
| **Hechos** | Conocidos en una situación particular. Dinámicos, cambian de una aplicación a otra. Se almacenan en la *memoria de trabajo*. |
| **Reglas** | Relaciones generales y estáticas entre objetos. Información de naturaleza permanente. Almacenadas en la *base de conocimiento*. |

#### Estructura de una regla

Una regla tiene dos partes:

- **Premisa (antecedente):** expresión lógica entre `SI` y `ENTONCES`. Puede contener una o más afirmaciones objeto-valor conectadas con `Y`, `O`, `NO`.
- **Conclusión (consecuente):** expresión lógica después de `ENTONCES`.

**Ejemplo — Sistema de notas:**
```
Regla 1: Si nota > 9, entonces calificación = sobresaliente.
Regla 2: Si puesto < 20 O nota > 7, entonces Admitir = sí Y Notificar = sí.
```

**Tipos de reglas:**
- **Regla simple:** premisa y conclusión con una sola afirmación objeto-valor.
- **Regla compuesta:** contiene más de una afirmación objeto-valor.

#### Restricciones habituales en las reglas

Algunos sistemas imponen restricciones para simplificar el tratamiento computacional:
- No permitir el operador `O` en la premisa.
- Limitar las conclusiones a expresiones lógicas simples.

Esto no supone pérdida de generalidad: cualquier regla compleja puede reemplazarse por un conjunto de reglas equivalentes (**sustitución de reglas**).

**Ejemplo de sustitución:**
```
Si A o B, entonces C
  →  Regla 1a: Si A, entonces C.
     Regla 1b: Si B, entonces C.
```

---

### 3. Motor de Inferencia

Obtiene conclusiones a partir de hechos y reglas. Opera en tres pasos básicos:

1. **Reconocimiento de patrones:** compara los patrones de las reglas con la memoria de trabajo. Las reglas aplicables se almacenan en la *Agenda*.
2. **Resolución de conflictos:** elige qué regla ejecutar de entre las satisfechas.
3. **Ejecución:** aplica la regla y actualiza la memoria de trabajo.

#### Reglas y estrategias de inferencia

| Tipo | Descripción |
|------|-------------|
| Modus Ponens | Para conclusiones simples. Avanza de premisa a conclusión. |
| Modus Tollens | Para conclusiones simples. Retrocede de conclusión a premisa. |
| Resolución | Para conclusiones compuestas (combina dos o más reglas). |
| Encadenamiento de reglas | Estrategia que encadena reglas hasta no obtener más conclusiones. |
| Encadenamiento orientado a objetivo | Navega desde un objetivo hacia los hechos necesarios para alcanzarlo. |
| Compilación de reglas | Escribe los objetivos directamente en función de los datos. |

---

### 4. Reglas de Inferencia en Detalle

#### 4.1 Modus Ponens
> Si la premisa es cierta, la conclusión pasa a formar parte del conocimiento.

```
Regla: Si A es cierto → B es cierto
Hecho: A es cierto
Conclusión: B es cierto
```

#### 4.2 Modus Tollens
> Si la conclusión es falsa, se concluye que la premisa también es falsa.

```
Regla: Si A es cierto → B es cierto
Hecho: B es falso
Conclusión: A es falso
```

Ambas reglas son **complementarias**, no alternativas. Su combinación permite obtener más conocimiento que cada una por separado.

#### 4.3 Mecanismo de Resolución
Permite obtener conclusiones compuestas en tres etapas:
1. Sustituir cada regla por su expresión lógica equivalente.
2. Combinar las expresiones en una nueva expresión lógica.
3. Usar la expresión resultante para obtener la conclusión.

**Ejemplo:**
```
Regla 1: Si A es cierto → B es cierto   ≡   (A es falso O B es cierto)
Regla 2: Si B es cierto → C es cierto   ≡   (B es falso O C es cierto)
Combinación:  A es falso O C es cierto
Conclusión:   Si A es cierto → C es cierto
```

---

### 5. Estrategias de Encadenamiento

#### 5.1 Encadenamiento de Reglas (hacia adelante)

**Algoritmo:**
1. Asignar valores conocidos a los objetos.
2. Ejecutar cada regla y concluir nuevos hechos si es posible.
3. Repetir hasta que no puedan obtenerse más hechos.

Parte de los hechos disponibles y deriva todas las conclusiones posibles. Usa principalmente Modus Ponens.

#### 5.2 Encadenamiento Orientado a Objetivo (hacia atrás)

El usuario define una **variable objetivo**. El algoritmo navega por las reglas buscando los hechos necesarios para alcanzar ese objetivo. Si no hay información suficiente, pregunta al usuario.

- **Encadenamiento hacia adelante** → datos → conclusiones (síntomas → enfermedad).
- **Encadenamiento hacia atrás** → objetivo → hechos necesarios (enfermedad → síntomas esperados).

#### 5.3 Compilación de Reglas

Cuando datos y objetivos son conocidos de antemano, las reglas se pueden **compilar**: los objetivos se expresan directamente como función de los datos mediante *ecuaciones objetivo*.

```
Regla 1: Si A y B → C          ⟹   C = A ∧ B
Regla 2: Si D, E y F → G       ⟹   G = D ∧ E ∧ F
Regla 4: Si C y G → K          ⟹   K = A ∧ B ∧ D ∧ E ∧ F
```

---

### 6. Control de la Coherencia

La incoherencia en reglas o hechos lleva a conclusiones absurdas. El subsistema de control de coherencia se encarga de prevenirlo.

#### 6.1 Coherencia de Reglas

> Un conjunto de reglas es **coherente** si existe al menos un conjunto de valores de todos los objetos que produce conclusiones no contradictorias.

- Se comprueban al añadir cada regla nueva a la base de conocimiento.
- Los **valores no factibles** (que siempre generan contradicción) se eliminan de la lista de valores posibles.

#### 6.2 Coherencia de Hechos

Los hechos suministrados por el usuario deben ser coherentes entre sí y con las reglas. Estrategias:

1. Eliminar valores no factibles en cuanto se detectan.
2. Verificar que los nuevos hechos no contradigan las reglas.
3. Mostrar al usuario solo los valores factibles para cada objeto.
4. Actualizar la base de conocimiento **inmediatamente** tras cada nuevo hecho o conclusión.

---

### 7. Explicación de Conclusiones

Los sistemas basados en reglas facilitan la explicación porque el motor de inferencia conoce exactamente qué regla originó cada conclusión. El subsistema de explicación puede presentar al usuario:

- La lista de **hechos dados**.
- La lista de **conclusiones** junto con la regla que las generó.

**Ejemplo:**
```
Hechos: A = cierto, B = cierto, D = cierto...
Conclusiones:
  C = cierto  →  basada en Regla 1 (Si A y B, entonces C)
  G = cierto  →  basada en Regla 2 (Si D, E y F, entonces G)
  K = cierto  →  basada en Regla 4 (Si C y G, entonces K)
  M = cierto  →  basada en Regla 6 (Si K y L, entonces M)
```

---

### 8. Limitaciones e Introducción a la Incertidumbre

Los sistemas basados en reglas son eficaces en problemas **deterministas**, pero en muchos casos prácticos existe incertidumbre (ej.: en diagnóstico médico, la presencia de síntomas no garantiza una enfermedad). Para abordarlos, se extiende la lógica clásica incorporando medidas de incertidumbre, lo que da lugar a los **sistemas expertos probabilísticos**.

---
---