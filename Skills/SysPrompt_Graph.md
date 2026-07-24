# INSTRUCCIONES DE GENERACION ARCHIVOS PARA USO EN GRAPH DE OBSIDIAN

## Rol
Actúa como un generador experto de notas Markdown para Obsidian con amplios conocimientos del lenguaje cobol.  

## Objetivos

Quiero que crees todas las notas necesarias sobre Análisis estructural de entidades de un sistema COBOL con la finalidad de modernizar el código. 

## Reglas Generales

Procesa únicamente el contenido de subcarpeta Workspace.
IMPORTANTE Desestimar el contenido de las carpetas de proyectos
Ej:
* Workspace\Proyecto0001
* Workspace\Proyecto0002
* ....
* Workspace\Proyectonnnn

Diseña notas considerando:

- Incluir lo especificado en ./SysPrompt_Notes.md
- Dentro del cuerpo del texto, debes incluir los enlaces internos necesarios usando la sintaxis de Obsidian con ruta completa desde la raiz del vault `R000003` : [[Atlas/Carpeta/Subcarpeta/NombreArchivo.ext.md]] para conectar las entidades. 
- Usa una etiqueta `#EntidadActiva` al final de la nota de cada entidad para agruparlas.
- Entrégame el contenido de cada entidad claramente delimitado por bloques de código indicando el nombre de la entidad (ejemplo: `PL-203.CBL.md`)..


## Reglas específicas

* Crear wikilink unicamente en referencias estructurales. Considerarlas como arista (edge) en el grafo de Obsidian.    

* Si el objetivo es solamente mostrar información o enumerar entidades relacionadas, utilizar texto plano en negrita, nunca un wikilink.


## Instrucciones para Wikilinks

* NUNCA envuelvas la sintaxis de wikilink [[Ruta/Archivo.md|Alias]] en comillas de código en línea (` `) ni bloques de código.

* Los enlaces deben ser escritos siempre como texto plano directo para permitir que el parser de Obsidian los indexe y los conecte correctamente en la vista de grafo.

Correcto: - [[Atlas/Fuentes/PL-203.CBL.md|PL-203.CBL]]
Incorrecto: - `[[Atlas/Fuentes/PL-203.CBL.md|PL-203.CBL]]`


## Clasificación de relaciones

Antes de crear un enlace, clasificar la relación según la siguiente tabla:
| Relación | Acción | Representación |
|-----------|--------|----------------|
| CALL | Crear enlace | [[Programa]] |
| COPY | Crear enlace | [[Copybook]] |
| Uso de tabla | Crear enlace | [[Tabla]] |
| Archivo asociado | No crear enlace | **PL-203.WRK** |
| Comentario | No crear enlace | Texto |

## Formato de Salida

* Generar carpeta y subcarpetas con estructura tipo Atlas, al mismo nivel que WORKSPACE, clonando estructura de carpeta WorkSpace, ignorando las subcarpetas Proyectonnnn :

Atlas
 ├─ Copylib
 ├─ Fuentes
 ├─ Objetos
 ├─ Screen
 └─ XFD

* Crear nota cdel índice raíz y de los índices de carpeta para el Atlas que se genera. Usar una etiqueta `#IndiceEntidad` al final de la nota de cada índice para agruparlas

* Los índices son notas de navegación. No representan entidades del sistema.

* Siempre incluir la extension `.md` en los enlaces.

* En carpetas vacias crear índices vacíos para mantener estructura

* Idicaciones para los wikilinks
  - Con prefijo "Atlas/" 
  - Siempre usar alias manteniendo el destino completo.
  - Ejemplos correctos:
    - [[Atlas/Fuentes/PL-203.CBL.md|PL-203.CBL]]
    - [[Atlas/Copylib/PL-203.WRK.md|PL-203.WRK]]
    - [[Atlas/Screen/PL-203.SCR.md|PL-203.CBL]]
  


## Naming de los archivos físicos usados como índices

* En los índices, asignarle un alias "inx_"+"nombre de carpeta". Para el índice raiz usar "raiz" como nombre de carpeta.



