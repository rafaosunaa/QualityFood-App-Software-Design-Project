# QualityFood · modelado de una aplicación de nutrición

![UML · Visual Paradigm · Análisis de requisitos](docs/images/tecnologias.svg)

El equipo modela cómo pasar de escanear un producto a consultar información, buscar recetas y registrar calorías. La entrega permite seguir la evolución de los requisitos a través de tres versiones de los modelos.

## Guía de los documentos

| Documento | Qué conviene observar |
|:---|:---|
| [Práctica 2 · requisitos](prac2G404.pdf) | Las historias relacionan actor, objetivo y valor. Los diagramas por carriles y las descripciones textuales distribuyen las acciones entre participantes y recogen alternativas. |
| [Práctica 3 · interacción](prac3G404.pdf) | Las secuencias ordenan los mensajes necesarios para escanear, consultar recetas y contabilizar calorías. Permiten buscar qué respuesta necesita cada paso del usuario. |
| [Práctica 4 · comportamiento](prac4G404.pdf) | La entrega incorpora diagramas de actividad y secuencia para contrastar caminos alternativos con el intercambio de mensajes. Incluye la publicación y recepción de recetas. |
| [Modelo editable](prac4G404.vpp) | Cada PDF tiene un proyecto de Visual Paradigm del mismo nombre. Los archivos `.vpp` permiten continuar el diseño con la herramienta compatible. |

**Material complementario** · [prac2G404.vpp](prac2G404.vpp) · [prac3G404.vpp](prac3G404.vpp)

## Del flujo de usuario a los mensajes

<p align="center">
<img src="docs/images/uml7.png" width="48%" alt="Actividad de escaneo y entrada manual"> <img src="docs/images/uml8.png" width="48%" alt="Secuencia de reconocimiento y guardado de un producto">
</p>

_Páginas 7 y 8 de la cuarta entrega, renderizadas directamente desde el PDF. Las etiquetas conservan los problemas de codificación del original._

La actividad separa las acciones del usuario de las que realiza QualityFood. Si el producto carece de código, el usuario puede introducirlo manualmente. La secuencia detalla el reconocimiento, la consulta del valor nutricional y la alternativa entre guardar el producto en la despensa o continuar sin guardarlo.

## Evolución de los modelos editables

| Registro en el proyecto | Práctica 2 | Práctica 3 | Práctica 4 |
|---|---:|---:|---:|
| Casos de uso | 6 | 6 | 6 |
| Actividad | 5 | 5 | 5 |
| Interacción | 0 | 5 | 5 |
| Clases | 0 | 0 | 6 |
| Comunicación | 0 | 0 | 5 |
| Total de registros en `DIAGRAM` | 22 | 27 | 38 |

El total incluye además vistas de análisis textual, estados y documentación. Las cifras proceden de una consulta de solo lectura sobre cada archivo `.vpp`. Son recuentos de registros del proyecto, no de pantallas implementadas.

## Recorrido de lectura

```mermaid
sequenceDiagram
    actor U as Usuario
    participant Q as QualityFood
    participant P as Catálogo
    U->>Q: Escanear código
    Q->>P: Consultar producto
    alt Producto identificado
        P-->>Q: Ficha del alimento
        Q-->>U: Mostrar información
    else Sin coincidencia
        Q-->>U: Solicitar entrada manual
    end
```

Esquema de lectura propuesto para el caso de escaneo. Los mensajes resumen el requisito y no representan una API implementada.

## Cómo explorar la entrega

Para revisar el trabajo, abre los PDF 2, 3 y 4 en orden. Para explorar relaciones editables usa copias de los modelos en Visual Paradigm. El repositorio documenta una propuesta de aplicación móvil y no contiene un paquete instalable.

### Caso de análisis

Elige el caso «Escanear código de barras». Localiza qué espera obtener la persona, sigue la interacción descrita y comprueba qué sucede si se necesita introducir el dato por otra vía. Repite el recorrido para compartir una receta y distingue quién publica y quién recibe.

## Casos de aceptación propuestos

La siguiente matriz traduce los diagramas a pruebas para una implementación futura. La despensa se observa antes y después de cada operación para distinguir una consulta de una modificación persistente.

| Condición de entrada | Acción | Resultado que se debería verificar |
|:---|:---|:---|
| Código reconocido | Consultar la información y guardar | La despensa incorpora el producto una sola vez. |
| Producto reconocido | Consultar y descartar | La composición de la despensa se conserva. |
| Producto sin código | Introducir los datos manualmente y confirmar | La ficha conserva los valores introducidos y permite decidir si se guarda. |
| Búsqueda sin coincidencia | Volver al flujo de entrada | Ninguna ficha incompleta se añade automáticamente. |

Para cerrar la revisión de diseño habría que vincular cada fila con un camino de la actividad y con los mensajes correspondientes en la secuencia.

## Verificación y límites

Los tres PDF tienen 25, 22 y 28 páginas. Los tres VPP superaron la comprobación de integridad de SQLite en modo de solo lectura. Se identificaron 22, 27 y 38 registros de diagramas.

**Próximo paso.** Comprobar la edición en Visual Paradigm y validar el flujo de entrada manual cuando el producto carece de código.

---

Grupo 404 · proyecto académico de modelado de software · [Licencia](LICENSE)
