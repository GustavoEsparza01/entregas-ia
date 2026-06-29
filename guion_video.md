# Guion — Video Exposición: Sistemas Expertos

> **Nota:** [Gustavo Adolfo Morales Esparza ]
>
> **Liga al video:** [https://youtu.be/z3_JptP28qc]

---




---

## Guion completo

---

### APERTURA — Frente a cámara, cuerpo entero

*(Párate frente a la cámara con ropa formal. Fondo limpio o neutro.)*

---

**[0:00 – 0:10]**

Buenos días / tardes. Mi nombre es Gustavo Adolfo Morales Esparza , estudiante de la carrera de Ingeniería en Sistemas Computacionales.

---

**[0:10 – 0:35]**

En esta presentación voy a exponer el tema de **Sistemas Expertos**, una de las primeras y más importantes aplicaciones de la Inteligencia Artificial. A lo largo de los siguientes minutos vamos a revisar qué es el conocimiento, cómo se estructura en un Sistema Experto, cómo razona, su historia y los principales tipos que existen.

---

**[0:35 – 1:00]**

Comencemos.

*(Transición a pantalla con las diapositivas.)*

---

### DIAPOSITIVA 1 — Portada

*(Se muestra en pantalla.)*

El tema de hoy: **Sistemas Expertos**, dentro de la unidad de Inteligencia Artificial del curso de Programación Avanzada.

---

### DIAPOSITIVA 2 — Contenido

Vamos a cubrir cinco temas: el concepto de conocimiento, la base de conocimiento, el motor de inferencia, la línea de tiempo de los Sistemas Expertos y los principales tipos que existen.

---

### DIAPOSITIVA 3 — ¿Qué es el Conocimiento?

Antes de entrar al tema principal, hay que entender qué es el conocimiento, porque es la materia prima de un Sistema Experto.

Podemos verlo como una jerarquía de tres niveles.

Primero están los **datos**: hechos crudos sin contexto. Por ejemplo: "37.5", "fiebre", "paciente".

Esos datos, cuando los organizamos y les damos significado, se convierten en **información**: "La temperatura del paciente es 37.5 grados Celsius".

Finalmente, cuando combinamos información con experiencia y razonamiento, obtenemos **conocimiento**: la capacidad de tomar una decisión, como recomendar un tratamiento.

Es justamente este nivel de conocimiento el que un Sistema Experto intenta capturar y reproducir.

---

### DIAPOSITIVA 4 — Base de Conocimiento

La **base de conocimiento** es el componente que almacena todo ese conocimiento de forma estructurada.

Contiene cuatro tipos de elementos principales:

- **Hechos**: verdades conocidas del dominio. Por ejemplo: "la amoxicilina trata infecciones bacterianas".
- **Reglas**: condicionales del tipo SI... ENTONCES. Veamos el ejemplo en pantalla: SI la temperatura es mayor a 38 grados Y hay dolor de garganta, ENTONCES el diagnóstico es faringitis, con un 85% de confianza.
- **Heurísticas**: reglas derivadas de la experiencia práctica del experto, no siempre formalizadas en libros.
- **Casos**: experiencias documentadas de situaciones anteriores resueltas.

Esta base de conocimiento es construida mediante un proceso llamado **ingeniería del conocimiento**, donde un especialista llamado "ingeniero del conocimiento" entrevista a expertos y captura su saber.

---

### DIAPOSITIVA 5 — Motor de Inferencia

Si la base de conocimiento es la memoria del sistema, el **motor de inferencia** es su cerebro.

Como vemos en el diagrama, el flujo es: el usuario proporciona hechos al sistema, el motor de inferencia los procesa aplicando las reglas de la base de conocimiento, y genera una conclusión o recomendación.

Existen dos estrategias principales de razonamiento:

El **encadenamiento hacia adelante** parte de los hechos conocidos y aplica reglas hasta llegar a una conclusión. Se usa cuando ya tenemos todos los datos y queremos saber qué se puede concluir de ellos.

El **encadenamiento hacia atrás** hace lo contrario: parte de una hipótesis y busca evidencias que la confirmen. Es el razonamiento que usa un médico cuando sospecha de una enfermedad y ordena estudios para confirmarla.

---

### DIAPOSITIVA 6 — Línea de Tiempo

Los Sistemas Expertos tienen una historia de más de 60 años.

En los **años 50**, con el nacimiento de la IA, surgieron los primeros programas capaces de razonar, como el Logic Theorist de Simon y Newell.

En **1965**, Edward Feigenbaum desarrolló **DENDRAL** en Stanford, el primer Sistema Experto propiamente dicho, capaz de identificar moléculas químicas. Fue un hito histórico.

En **1972** llegó **MYCIN**, quizás el SE más famoso: diagnosticaba infecciones bacterianas y recomendaba antibióticos con una efectividad superior al 65%, comparable a la de médicos especialistas.

En los **años 80** hubo un auge comercial enorme. Sistemas como XCON de Digital Equipment Corporation le ahorró millones de dólares a la empresa configurando pedidos de computadoras.

En los **años 90**, el auge de las redes neuronales y el llamado "invierno de la IA" redujo el interés en los SE clásicos.

Y desde el **año 2000** hasta hoy, los Sistemas Expertos viven en forma de sistemas híbridos que combinan reglas con aprendizaje automático, presentes en áreas como finanzas, medicina y diagnóstico industrial.

---

### DIAPOSITIVA 7 — Tipos de Sistemas Expertos

Existen varios tipos de Sistemas Expertos, según cómo representan y procesan el conocimiento.

Los más comunes son:

**Basados en reglas**: usan reglas SI-ENTONCES. Son los más utilizados en diagnóstico médico, sistemas tributarios y soporte técnico.

**Basados en casos** (CBR): resuelven problemas nuevos buscando similitudes con casos anteriores resueltos. Se usan mucho en derecho y medicina.

**Basados en marcos** (*frames*): organizan el conocimiento en estructuras jerárquicas, como una base de datos orientada a objetos.

**Difusos** (*fuzzy*): manejan incertidumbre y valores no binarios. Son muy usados en control industrial, por ejemplo para regular la temperatura de un horno.

**Híbridos**: combinan reglas, redes neuronales y lógica difusa. Son los más potentes y los que predominan actualmente.

**Multiagente**: varios sistemas expertos colaboran en paralelo para resolver problemas distribuidos o muy complejos.

---

### DIAPOSITIVA 8 — Conclusiones

*(Esta parte la retomamos frente a cámara, cuerpo entero.)*

---

### CIERRE — Frente a cámara, cuerpo entero

*(Regresa frente a la cámara. Ropa formal, misma posición que la apertura.)*

---

**[9:30 – 10:20]**

Para cerrar, los **Sistemas Expertos** son una de las contribuciones más importantes de la Inteligencia Artificial. Nos enseñaron que el conocimiento puede ser capturado, estructurado y reproducido por una máquina.

Sus dos componentes clave —la base de conocimiento y el motor de inferencia— siguen siendo el corazón de muchos sistemas modernos, aunque hoy conviven con redes neuronales y técnicas de aprendizaje profundo.

---

**[10:20 – 10:50]**

Después de más de 60 años, los Sistemas Expertos siguen vigentes porque resuelven un problema real: escalar el conocimiento de un especialista para que esté disponible en cualquier momento, lugar y sin las limitaciones cognitivas de un ser humano.

---

**[10:50 – 11:00]**

Gracias por su atención. Quedo a sus órdenes.


