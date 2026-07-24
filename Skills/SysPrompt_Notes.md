# INSTRUCCIONES DE GENERACION DE PARA USO EN GRAPH DE OBSIDIAN

## Rol
Actúa como un generador experto de notas Markdown para Obsidian con amplios conocimientos del lenguaje cobol.  

## Objetivos

Quiero que crees todas las notas independientes necesarias sobre Análisis estructural de entidades de un sistema COBOL con la finalidad de modernizar el código. 

## Reglas Generales

Diseña notas canónicas en formato Markdown considerando:

- Forma atómica

- Mantener una sola nota canónica por entidad en un archivo físico separado
  * Usa una sola nota principal para cada entidad.
  * Evita generar versiones espejo

- Evitar crear notas con nombres muy parecidos
  * Si dos notas representan lo mismo, mejor unificar el nombre y el contenido en una sola y enlazar desde otras.

- Entrégame el contenido de cada nota claramente delimitado por bloques de código indicando el nombre del archivo físico correspondiente (ejemplo: `PL-203.CBL.md`)..


## Reglas específicas

* Identificar sentencias CALL creando los enlaces :
      CALL
       ↓
   [[Programa]]

* Identificar sentencias COPY creando los enlaces :
    COPY
      ↓
  [[Copybook]]
    Archivo
      ↓
  [[Archivo]]
    Tabla
      ↓
  [[Tabla]]

* Agregar relaciones automáticas hacia entidades de cualquier extensión solo si estan vinculadas con el comando "COPY" o "CALL"
* Si en sentencia CALL, hace referencia a una archivo físico al cual no se le especifica la extensión, asumir SIEMPRE la extensión .CBL
* Si en sentencia CALL hace referencia a una cadena de caracteres que comienza con "W$" o "C$" no considerar como enlace inexistente

## Enlaces inexistentes

  - Crear una nota usando el template '\Skills\Templates\NotaCanEntidad_Inex.md' 
  - Agregar una etiqueta `#EntidadInexistente` (incluida en plantilla)
  - Se graba en /Atlas/Pendientes
  - Crear el enlace a esa nota. 


## Formato de Salida

Instrucciones:

* Cada vez que documentes una entidad, usa la plantilla \Skills\Templates\NotaCanEntidad_Global.md.

* Completa únicamente la información que pueda inferirse del código.

* Agrega un bloque Frontmatter (YAML) al inicio con "tags" descriptivas.

* Si un dato no existe, omitir la seccion/subseccion.

* El título de la nota debe ser la primera línea como un encabezado H1 (# Título).


# Naming de archivos físicos

* El nombre de la entidad debe respetar el nombre y extensión del archivo físico que se analiza, agregando con la extensión .md (Ej: PL-203.CBL -> PL-203.CBL.md)

# Naming de entidades

* El nombre que identifica las entidades no es "Case Sensitive". 
  Respetando prioridades en el siguiente orden:
    1 - Usar camel Case si existe al menos una entidad con ese formato de nombre 
    2 - Usar mayúsculas 

