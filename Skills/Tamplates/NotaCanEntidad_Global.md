## PLANTILLA: NOTA_CANONICA_ENTIDAD_GLOBAL

---
tags:
  - AnalisisEstructural
  - {{TipoEntidad}}
  - {{Tecnologia}}
  - {{Nombre}}
id: {{IdEstable}}
tipo: {{TipoEntidad}}
archivo: {{NombreArchivo}}
ruta_origen: {{RutaOrigen}}
estado: {{Activa|Inexistente|Pendiente}}
---

# {{Nombre}}

## Proposito
{{Describir la responsabilidad observable de la entidad. Basarse solo en evidencia del archivo o de referencias COPY/CALL. Si no existe informacion suficiente, omitir el dato no comprobable.}}

## Regla de Omision
Si una seccion, campo, item, relacion o tag opcional no aplica para la entidad analizada, no debe generarse.
No escribir placeholders como "No identificado" salvo que la tarea exija completar una seccion obligatoria y sea necesario dejar constancia explicita de ausencia de evidencia.
No crear tags con valores vacios, genericos o no aplicables.

## Clasificacion
- **Tipo de entidad:** {{Programa|Copybook|Libreria DEF|Screen|XFD|Archivo binario|Entidad pendiente}}
- **Tecnologia/Dialecto:** {{COBOL|ACUCOBOL-GT|AcuBench}}
- **Rol estructural:** {{Programa principal|Definicion de datos|Definicion visual|Descriptor de tabla|Libreria runtime|Soporte externo}}
- **Estado:** {{Activa|Inexistente|Pendiente}}

## Evidencia
- **Archivo origen:** {{RutaOrigen}}
- **Declaraciones clave:** {{PROGRAM-ID, FD, 01, COPY, CALL, XFD, SCREEN SECTION, etc.}}
- **Fecha/version observada:** {{Si existe en encabezado o metadata}}
- **Generado automaticamente:** {{Si|No}}

## Estructura General
{{Describir divisiones, secciones, estructuras, controles, constantes, claves, tablas o bloques principales.}}

## Elementos Detectados

### Programas
{{Lista de PROGRAM-ID o programas llamados. Omitir esta subseccion si no aplica.}}

### Copybooks
{{Lista de COPY observados. Usar wikilink solo si la relacion estructural COPY existe.}}

### Archivos / Tablas
{{Lista de FD, SELECT, XFD, tabla logica o archivo fisico asociado. Usar wikilink solo si corresponde a una relacion estructural definida por la regla del proyecto.}}

### Controles / Pantallas
{{Entry-fields, labels, push-buttons, check-boxes, ventanas, frames u otros controles. Omitir esta subseccion si no aplica.}}

### Constantes / Codigos
{{Codigos de operacion, constantes 78, errores, estilos, colores, teclas, valores especiales. Omitir esta subseccion si no aplica.}}

### Campos / Registros
{{Registros 01/02/03, campos relevantes, claves, redefine, estructuras XFD. Omitir esta subseccion si no aplica.}}

## Comportamiento Observado
{{Describir flujo, operaciones de archivo, inicializacion, validaciones, llamadas externas o eventos observables. No inferir comportamiento no visible.}}

## Reglas de Negocio
{{Reglas observables en codigo. Omitir esta seccion si no hay evidencia.}}

## Relaciones

### Llama a
{{Crear wikilinks solo para CALL observados. Ejemplo: - [[Atlas/Pendientes/MSG.md|MSG]]. Omitir esta subseccion si no aplica.}}

### Es llamado por
{{Wikilinks solo cuando haya evidencia estructural directa. Omitir esta subseccion si no aplica.}}

### Usa por COPY
{{Crear wikilinks solo para COPY observados. Ejemplo: - [[Atlas/Copylib/acugui.def.md|acugui.def]]. Omitir esta subseccion si no aplica.}}

### Archivos que la usan
{{Para copybooks/librerias, indicar los archivos que los incorporan. Usar wikilinks cuando la relacion proviene de COPY.}}

### Archivos complementarios
{{Relacion contextual sin wikilink cuando no proviene de COPY/CALL; usar texto en negrita.}}

### Dependencias externas
{{Runtime, sistema operativo, recursos bitmap, librerias, programas ausentes, variables externas. Omitir esta subseccion si no aplica.}}

## Riesgos / Observaciones
- {{Dependencias faltantes, codigo generado, acoplamiento a runtime, variables externas, archivos no encontrados, comportamiento desconocido. Omitir esta subseccion si no aplica.}}

## Preguntas Abiertas
- {{Preguntas tecnicas necesarias para completar la entidad. Omitir esta seccion si no hay preguntas abiertas.}}

{{Usar solo una etiqueta final aplicable: #EntidadActiva, #EntidadInexistente o #IndiceEntidad. No generar etiquetas finales que no apliquen.}}
