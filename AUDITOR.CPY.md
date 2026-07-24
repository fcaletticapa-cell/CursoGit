---
tags:
  - AnalisisEstructural
  - Copybook
  - COBOL
  - AUDITOR.CPY
id: AUDITOR.CPY
tipo: Copybook
archivo: AUDITOR.CPY
ruta_origen: Workspace/Fuentes/AUDITOR.CPY
estado: Activa
---


# AUDITOR.CPY

## Proposito
Define el descriptor de archivo (`FD AR-AUDITOR`) y el diseño estructurado del registro de auditoría (`AR-AUDITOR-REC`). Este esquema se utiliza para registrar la trazabilidad de operaciones en el sistema, detallando datos de fecha, hora, usuario, terminal, programa, archivo/tabla, tipo de operación, así como los valores anteriores y posteriores del campo afectado.

## Clasificacion
- **Tipo de entidad:** Copybook
- **Tecnologia/Dialecto:** COBOL
- **Rol estructural:** Definicion de datos
- **Estado:** Activa

## Evidencia
- **Archivo origen:** Workspace/Fuentes/AUDITOR.CPY
- **Declaraciones clave:** FD AR-AUDITOR LABEL RECORD STANDARD., 01 AR-AUDITOR-REC
- **Fecha/version observada:** N/D
- **Generado automaticamente:** No

## Estructura General
Estructura plana del registro alfanumérico que incluye:
- Clave primaria compuesta (`CLAVE-AUDITOR`) con campos de empresa, planta, fecha y hora.
- Campos de auditoría (Observaciones, Usuario, Causa, Campos anteriores y posteriores tanto numéricos como alfanuméricos).
- Identificadores de contexto (Archivo físico, Campo modificado, Nombre del programa ejecutor, Turno, Máquina terminal).

## Elementos Detectados

### Campos / Registros
- `AR-AUDITOR-REC`: Estructura principal del registro.
- `CLAVE-AUDITOR`: Clave principal jerárquica del archivo.
  - `EMPRESA-AUDIT` (PIC 9(8)): Código identificador de la empresa.
  - `PLANTA-AUDIT` (PIC 9(8)): Código identificador de la planta.
  - `FECHA-AUDIT` (PIC 9(8)): Fecha del evento redefinida en subcampos `AA-AUDIT` (año), `MM-AUDIT` (mes), y `DD-AUDIT` (día).
  - `HORA-AUDIT` (PIC 9(8)): Hora del evento redefinida en `HORA1-AUDIT` y `HORA2-AUDIT`.
- `OBSERV-AUDIT` (PIC X(128)): Campo de observaciones generales del proceso de auditoría.
- `USUARIO-AUDIT` (PIC X(15)): Identificador del usuario ejecutor.
- `CAUSA-AUDIT` (Redefinida en `CAUSA-R-AUDIT`): Detalle estructurado de la causa.
- `NUM-ANT-AUDIT` / `ALF-ANT-AUDIT`: Valor anterior del campo auditado (numérico con signo y decimales / alfanumérico).
- `NUM-ACT-AUDIT` / `ALF-ACT-AUDIT`: Valor actual del campo auditado (numérico con signo y decimales / alfanumérico).
- `CAMPO-AUDIT` (PIC X(30)): Nombre del campo físico afectado.
- `ARCHIVO-AUDIT` (PIC X(20)): Nombre de la tabla o archivo físico correspondiente.
- `CLAVE-REG-AUDIT` (Redefinida en `CLAVE-REG-AUDIT-R`): Clave específica del registro modificado.
- `PROGRAMA-AUDIT` (PIC X(30)): Nombre de la entidad de ejecución o programa que registró el cambio.
- `TURNO-AUDIT` (PIC 9(12)): Identificador de turno.
- `ALFA-AUDIT` (PIC X(64)): Identificador secundario alfanumérico.
- `NOMBRE-PC-AUDIT` (PIC X(30)): Nombre o ID del terminal/computadora cliente.

## Relaciones

### Archivos que la usan
- [[Atlas/Fuentes/PL-203.CBL.md|PL-203.CBL]] (Mediante instrucción COPY "AUDITOR.CPY")

### Archivos complementarios
- [[Atlas/XFD/auditor.xfd.md|auditor.xfd]] (Descriptor de campo XFD correspondiente)
- [[Atlas/Pendientes/AUDITOR.SEL.md|AUDITOR.SEL]] (Descriptor de asignación de archivo SELECT)

#EntidadActiva
