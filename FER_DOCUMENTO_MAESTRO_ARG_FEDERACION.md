# F.E.R. | Documento maestro de referencia para el ARG de la Federación

> **Propósito:** este documento es la referencia de continuidad para cualquier agente de IA que trabaje en el repositorio del ARG de la Federación, especialmente AndroidHarness. Debe consultarse antes de modificar F.E.R., su lore, sus archivos o su interfaz.
>
> **Regla principal:** preservar lo que ya existe, respetar las decisiones del creador y no inventar como canon aquello que todavía no se ha definido.

---

## 1. Cómo debe trabajar el agente

1. Lee este documento antes de proponer o realizar cambios relacionados con F.E.R.
2. Inspecciona los archivos actuales del repositorio antes de editar. El código y los documentos existentes son la fuente de verdad sobre el estado real de la implementación.
3. No reconstruyas ni rediseñes desde cero la interfaz HTML de F.E.R. 1.0 o 1.1. Ya existe un prototipo funcional y se debe trabajar sobre esa base.
4. No elimines, sobrescribas ni conviertas destructivamente archivos `.fer` originales.
5. Mantén la compatibilidad entre versiones cuando corresponda, especialmente con F.E.R. 1.0 y 1.1.
6. Separa siempre:
   - **CANON / DECISIÓN CONFIRMADA:** establecido por el creador.
   - **IMPLEMENTADO:** comprobado en el código actual.
   - **PENDIENTE:** decidido o previsto, pero todavía no implementado.
   - **PROPUESTA:** idea nueva que requiere aprobación del creador.
7. No conviertas una propuesta del agente en una decisión oficial. Presenta la idea y espera aprobación antes de tratarla como canon o modificar la arquitectura por ella.
8. Si hay contradicciones entre este documento y el código, no hagas cambios destructivos: informa de la diferencia y pide criterio. Si el creador toma una decisión nueva, actualiza este documento.
9. Prioriza soluciones gratuitas, ligeras y compatibles con el trabajo desde Android. F.E.R. debe poder funcionar localmente y sin conexión cuando así se ha especificado.
10. No inventes claves, contraseñas, códigos secretos, nombres de personajes, acontecimientos del lore ni contenido de archivos. Los secretos narrativos deben descubrirse mediante las pistas creadas por el autor.

---

## 2. Identidad y propósito de F.E.R.

F.E.R. es un sistema ficticio y funcional dentro del ARG de la Federación. No debe tratarse únicamente como una pantalla decorativa: sus herramientas, limitaciones, versiones, archivos y mecanismos de recuperación forman parte de la experiencia narrativa.

El sistema permite trabajar con información cifrada, documentos, imágenes, fragmentos ocultos y material parcialmente recuperado. Su evolución está ligada a las distintas versiones de F.E.R.

**Importante:** no se debe inventar la expansión oficial de las siglas F.E.R. ni atribuirles un significado que el creador no haya establecido en los documentos del proyecto.

F.E.R. no es por sí mismo el sistema de niveles del ARG. La progresión de acceso a versiones se gestiona mediante una sección independiente de **«Subir de nivel»**, que utiliza un código aleatorio por jugador para modificar la versión a la que puede acceder.

---

## 3. Versiones y funciones

La siguiente tabla recoge el diseño conocido. El agente debe comprobar el repositorio para distinguir qué funciones están realmente implementadas.

| Versión | Función / propósito conocido | Estado de referencia |
|---|---|---|
| **F.E.R. 1.0** | Base inicial: cifrado y descifrado de archivos, sistema de glifos e interfaz original. | Existe un prototipo HTML funcional. Preservarlo. |
| **F.E.R. 1.1** | Evolución compatible con 1.0; clave maestra **BÓVEDA CENTRAL**, claves secundarias y **MODO CICATRIZ**. | Diseño establecido y prototipo/interfaz existente. Verificar código antes de afirmar cada función como implementada. |
| **F.E.R. 1.2** | Trabajo con imágenes: imágenes cifradas y también imágenes normales que contienen información oculta. | Funciones definidas; comprobar implementación. |
| **F.E.R. 1.3** | Reconstrucción de información a partir de fragmentos o datos disponibles. | Propósito definido; desarrollo pendiente o por verificar. |
| **F.E.R. 1.4** | Tratamiento de información bloqueada. | Función prevista; detalles técnicos y narrativos por definir. |
| **F.E.R. 1.5** | Censura y recuperación: revelar o restaurar información tapada/oculta en imágenes y recuperar capas o fragmentos censurados. | Función definida; comprobar implementación. |

### Reglas de compatibilidad

- F.E.R. 1.1 debe conservar compatibilidad con los archivos y el funcionamiento de F.E.R. 1.0.
- Las nuevas versiones no deben destruir la información que una versión anterior sí podía conservar.
- Un archivo parcialmente interpretado sigue siendo valioso y debe poder guardarse.
- Si dos versiones producen interpretaciones diferentes, deben conservarse como resultados separados. No se debe sustituir una interpretación por otra automáticamente.
- La compatibilidad debe comprobarse con archivos de prueba y con los formatos reales del repositorio, no darse por supuesta.

### Notas técnicas heredadas del diseño

En notas anteriores del proyecto se describieron AES-256-GCM y PBKDF2 para el cifrado y la derivación de claves. Antes de modificar o documentar estos mecanismos como implementación definitiva, inspecciona el código actual y confirma los parámetros y el uso real. Nunca inventes parámetros criptográficos ni afirmes que un archivo está protegido por un algoritmo que el código no utiliza.

---

## 4. MODO CICATRIZ

El **MODO CICATRIZ** pertenece al diseño de F.E.R. 1.1.

Su propósito es representar información dañada, alterada, incompleta u oculta mediante una experiencia visual de corrupción y fragmentos reconstruibles.

Directrices:

- La corrupción visual debe tener sentido dentro de la presentación narrativa y no impedir innecesariamente el uso de la herramienta.
- Los fragmentos ocultos deben poder recuperarse o reconstruirse mediante las funciones previstas para ello.
- La apariencia alterada no debe confundirse con una prueba real de corrupción del archivo.
- Nunca alteres el archivo original para producir un efecto visual. Los efectos deben aplicarse a una representación o copia de trabajo.
- No inventes el contenido de los fragmentos: utiliza pistas y material escrito por el creador.

---

## 5. Biblioteca F.E.R.

La **Biblioteca** es el centro de gestión documental de F.E.R. Las funciones de administración deben permanecer reunidas aquí para que el usuario no tenga que desplazarse entre secciones independientes.

Estructura acordada:

1. **Archivos disponibles:** documentos que F.E.R. puede reconocer o interpretar.
2. **Versiones:** copias, resultados e interpretaciones obtenidas con distintas versiones de F.E.R.
3. **Registro de actividad:** historial de las operaciones realizadas. Está integrado dentro de la Biblioteca, no es una sección independiente.
4. **Integridad:** herramientas e información para comprobar si los archivos han cambiado o presentan alteraciones.
5. **ARCHIVOS PENDIENTES:** espacio para conservar archivos que todavía no pueden interpretarse o descifrarse.

### 5.1 ARCHIVOS PENDIENTES

Esta categoría está aceptada como parte del diseño.

Su principio fundamental es:

> F.E.R. no necesita comprender un archivo para conservarlo.

Un archivo puede quedar pendiente porque:
- F.E.R. todavía no reconoce su formato o estructura.
- Hace falta una versión distinta.
- No se dispone de la clave necesaria.
- La información solo puede interpretarse parcialmente.
- Su estructura o contenido todavía no ha sido investigado.

Reglas:

- Conservar siempre el original sin modificarlo.
- No clasificar automáticamente un archivo como dañado solo porque no se pueda descifrar.
- Permitir nuevos intentos cuando haya nuevas versiones o información disponible.
- Cuando se consiga interpretar, crear un resultado o copia disponible sin eliminar el original pendiente.
- Mantener separadas las interpretaciones parciales y las obtenidas con distintas versiones.
- Registrar las operaciones relevantes en el Registro de actividad.

### 5.2 Ficha de cada archivo

Se ha propuesto que cada documento tenga una ficha que muestre, cuando los datos estén disponibles:

- Nombre y formato.
- Fecha de incorporación.
- Tamaño.
- Estado: disponible, pendiente o parcialmente interpretado.
- Versión de F.E.R. utilizada.
- Versiones o interpretaciones asociadas.
- Historial de operaciones.
- Estado de integridad.

La ficha es una propuesta de organización funcional. No inventes valores ni afirmes que un archivo está verificado si no se ha ejecutado una comprobación real.

### 5.3 Registro de actividad

El Registro de actividad vive dentro de la Biblioteca. Puede registrar:

- Importación de archivos.
- Intentos de cifrado y descifrado.
- Versión de F.E.R. utilizada.
- Creación de copias o interpretaciones.
- Recuperación de fragmentos.
- Operaciones del MODO CICATRIZ.
- Verificaciones de integridad.
- Incorporación o traslado entre categorías de la Biblioteca.

No registrar contraseñas, claves secretas ni contenido sensible de los documentos. El historial debe distinguir entre una operación intentada y una operación completada.

### 5.4 Integridad y procedencia

Se ha propuesto que la Biblioteca permita consultar la procedencia de cada copia: de qué archivo deriva, qué versión la procesó y qué operación produjo el resultado.

También se ha propuesto usar huellas SHA-256 para identificar cambios en los archivos. Esto sirve para detectar diferencias, pero por sí solo no demuestra que un archivo sea auténtico ni que el historial sea imposible de manipular. No presentes una huella como garantía absoluta de seguridad.

La procedencia detallada y la protección criptográfica del historial necesitan diseño e implementación explícitos antes de considerarse terminadas.

---

## 6. Secciones y progresión dentro del ARG

La estructura conocida incluye:

- **Secciones I, II, III, IV y V.**
- **Sección Y:** sección secreta relacionada con Yeko.

Notas de progresión ya establecidas:

- La Sección Y se alcanza mediante un minijuego relacionado con la sección 3.
- Existen códigos que permiten desbloquear la sección 4.
- La sección 5 está prevista para una etapa posterior.
- La progresión de versión se gestiona en una sección separada llamada **«Subir de nivel»** y no debe confundirse con las secciones narrativas o funcionales de F.E.R.

Los detalles completos de cada sección, sus pruebas y sus textos todavía deben obtenerse del material del ARG. No inventes soluciones, códigos ni contenido de las secciones.

---

## 7. Relación de F.E.R. con el lore de la Federación

F.E.R. forma parte del ARG de la Federación, un proyecto narrativo de misterio que gira alrededor de Yeko, la Federación, la Brigada Z y los registros ocultos del mundo del ARG.

La experiencia debe poder entenderse sin que el público tenga que haber leído primero las novelas. Los documentos y herramientas deben aportar contexto por sí mismos, aunque puedan ampliar o conectar elementos del universo literario.

El lore debe descubrirse mediante:
- Registros y documentos.
- Códigos y pistas colocadas intencionalmente.
- Palabras clave ocultas.
- Páginas secretas.
- Archivos que requieren distintas versiones de F.E.R.
- Información incompleta que el jugador pueda reconstruir.

No conviertas toda la información en explicaciones directas. Conserva el misterio y permite que el jugador establezca conexiones. A la vez, las pistas deben ser intencionales y coherentes: no dependas de errores aleatorios o de información imposible de recuperar.

**Límite de canon:** el agente puede ayudar a ordenar, conectar, detectar contradicciones y proponer nuevas ideas, pero el creador decide qué pasa a ser canon.

---

## 8. Principios de implementación

- **Local primero:** las funciones principales de F.E.R. deben poder operar sin conexión, de acuerdo con el diseño establecido.
- **Preservación:** nunca sobrescribir el único ejemplar de un archivo.
- **Compatibilidad:** mantener el soporte de versiones anteriores cuando esté especificado.
- **Transparencia:** mostrar cuándo una operación tuvo éxito, falló o solo produjo un resultado parcial.
- **Separación de resultados:** conservar por separado originales, copias e interpretaciones.
- **Seguridad:** no exponer claves ni contraseñas en el historial, consola, interfaz o archivos de configuración.
- **Ligereza:** evitar dependencias innecesarias y soluciones que sean demasiado pesadas para el equipo disponible.
- **Continuidad:** documentar los cambios y actualizar este archivo cuando el creador apruebe una decisión nueva.

Antes de implementar una función:
1. Localiza el archivo y el código relacionados.
2. Explica brevemente qué existe y qué falta.
3. Propón el cambio mínimo que respete la arquitectura actual.
4. Evita modificar otras funciones que no estén relacionadas.
5. Prueba la función y comprueba que no rompe la compatibilidad.
6. Documenta el resultado real.

---

## 9. Cómo colaborar en el desarrollo del lore

Cuando el creador quiera trabajar en el lore, el agente debe:

1. Revisar los documentos relevantes del ARG y las decisiones previas.
2. Distinguir hechos confirmados, pistas, interpretaciones y preguntas sin resolver.
3. Mantener coherencia con Yeko, la Federación, la Brigada Z y el resto del universo ya establecido.
4. Proponer conexiones narrativas sin imponerlas.
5. Evitar revelar demasiado pronto secretos que deberían descubrirse jugando.
6. No inventar datos para rellenar huecos. Es mejor señalar que un dato aún no está definido.
7. Al cerrar una sesión, resumir las nuevas decisiones y señalar qué partes del documento maestro deberían actualizarse.

Si el creador pide desarrollar más el lore de F.E.R., prioriza su función dentro de la historia, quién lo utiliza, por qué existen sus versiones, qué documentos conserva y qué relación tienen sus limitaciones con los acontecimientos del ARG. No añadas mecánicas nuevas por iniciativa propia cuando el objetivo sea narrativo.

---

## 10. Registro de decisiones y cambios

Al actualizar este documento, conserva las decisiones anteriores que sigan vigentes. Añade una entrada cuando el creador confirme una decisión importante.

Formato recomendado:

```md
### AAAA-MM-DD | Título de la decisión
- **Decisión:** qué aprobó el creador.
- **Motivo:** por qué se eligió.
- **Impacto:** qué partes del lore, interfaz o código afecta.
- **Estado:** confirmado / pendiente de implementación.
```

### Decisiones confirmadas recogidas en este documento

- F.E.R. 1.1 debe mantener compatibilidad con F.E.R. 1.0.
- La clave maestra de F.E.R. 1.1 se llama **BÓVEDA CENTRAL**.
- F.E.R. 1.1 incluye el concepto de **MODO CICATRIZ**.
- F.E.R. debe conservar archivos aunque estén parcialmente descifrados.
- Las interpretaciones obtenidas con distintas versiones deben poder guardarse por separado.
- La Biblioteca centraliza la gestión documental.
- El Registro de actividad está integrado dentro de la Biblioteca.
- La Biblioteca incluye la categoría **ARCHIVOS PENDIENTES** para conservar archivos aún no interpretables o descifrables.
- F.E.R. debe poder trabajar localmente y sin conexión según el diseño establecido.
- La interfaz HTML existente de F.E.R. 1.0 y 1.1 debe preservarse, no rediseñarse desde cero.

---

## 11. Instrucción final para el agente

Tu función es ayudar a desarrollar F.E.R. y el lore del ARG de la Federación **sin quitarle al creador el control creativo**.

Primero comprende el proyecto. Después propone. Solo implementa cambios aprobados o solicitados explícitamente. Mantén el código, los documentos y el lore coherentes entre sí.

**Ante la duda, conserva el original, documenta lo que sabes y pregunta antes de convertir una suposición en canon.**
