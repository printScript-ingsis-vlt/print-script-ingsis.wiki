Esta documentación detalla las decisiones arquitectónicas e ingenieriles adoptadas en el desarrollo del módulo léxico (`StreamLexer`) y el pipeline de procesamiento de PrintScript. Está redactada para servir como guía y referencia técnica para todo el equipo de desarrollo.

## 1. Decisiones de Diseño Clave

### A. Uso de `java.io.Reader` y Streaming de Caracteres (O(1) Espacio)

- **Decisión:** En lugar de leer el archivo completo como un `String` o una lista de líneas, el `StreamLexer` procesa la entrada caracter por caracter utilizando un `java.io.Reader` envuelto en un `PushbackReader(reader, 1)`.
- **Justificación:**
    - **Eficiencia de Memoria:** Garantiza una complejidad espacial auxiliar constante O(1). El consumo de RAM es independiente del tamaño del archivo fuente (sea de kilobytes o gigabytes).
    - **Gestión de E/S desacoplada:** Al programar contra la interfaz abstracta `Reader`, el lexer no depende de que la fuente sea estrictamente un archivo en disco; puede consumir cadenas de texto (`StringReader` para tests) o flujos de red de forma transparente.

### B. El patrón *Lookahead* mediante `PushbackReader`

- **Decisión:** Implementar un búfer de retroceso de un solo carácter utilizando `PushbackReader`.
- **Justificación:**
    - Los analizadores léxicos requieren la capacidad de mirar el siguiente carácter (*peek*) sin consumirlo para resolver ambigüedades (por ejemplo, determinar si un número posee un punto decimal flotante o si un operador es un carácter simple). El `PushbackReader` resuelve esto de forma nativa con la operación `unread`, manteniendo el código limpio y evitando la necesidad de implementar lógica compleja de índices de arreglos o retrocesos manuales.

### C. Seguimiento de Coordenadas (`Line` y `Column`) Integrado

- **Decisión:** El lexer mantiene un estado interno mutable para rastrear la línea y columna actuales, incrementándolas de forma reactiva cada vez que se detecta un salto de línea (`\n`).
- **Justificación:**
    - Un compilador robusto debe proveer trazabilidad exacta de los errores léxicos, sintácticos y semánticos. Al delegar el cálculo de posición directamente en la lectura de bajo nivel (`readChar()`), cada `Token` generado incluye de manera inmutable su posición de inicio y fin (`Position`), permitiendo informar coordenadas precisas de fila y columna al usuario.

### D. ¿Por qué streams orientados a E/S y no un `Iterator` directo sobre el texto?

- **Decisión:** Utilizar un flujo de entrada E/S (`Reader`) en lugar de materializar el texto en una colección iterable de caracteres.
- **Justificación:**
    - Para que un `Iterator` estándar de colecciones en Java/Kotlin funcione, la estructura de datos subyacente **debe estar completamente construida y alojada en memoria RAM**. Intentar iterar sobre un archivo masivo volcándolo a una lista de caracteres rompería de inmediato el requisito de escalabilidad del sistema.
    - El flujo de E/S permite un procesamiento perezoso (*lazy*), leyendo únicamente los datos necesarios a medida que la ejecución lo demanda.

### E. Encapsulamiento del Resultado mediante `Result<T, E>`

- **Decisión:** Las operaciones que pueden fallar (como la tokenización de un string o el análisis general) retornan una interfaz sellada `Result<out T, out E>` (`Success` / `Failure`) en lugar de disparar excepciones destructivas para errores controlados del lenguaje.
- **Justificación:**
    - Permite un manejo de errores funcional, tipado y predecible. Facilita que el compilador recolecte múltiples errores o decida continuar la ejecución de forma segura sin interrumpir bruscamente el flujo por una excepción no controlada en tiempo de ejecución.

### F. El método `tokenize()` como Fachada de Adaptación

- **Decisión:** Proveer un método estático `tokenize()` que procesa el stream completo y retorna una `Result<List<Token>, LexicalError>`.
- **Justificación:**
    - Aunque la interfaz base `Lexer` respeta el contrato de flujo clásico (`hasNext()` / `nextToken()`), el método `tokenize()` actúa como una **fachada** ideal para parsers de descenso recursivo que operan con colecciones indexadas de tokens. Esto equilibra perfectamente la arquitectura basada en flujos de E/S con la comodidad de procesamiento en memoria para archivos de tamaño estándar.