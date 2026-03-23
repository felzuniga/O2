# ANÁLISIS REFINADO - SISTEMA OXIGENOTERAPIA DOMICILIARIA
## Especificaciones Técnicas Detalladas

---

## 1. CONTEXTO ACTUALIZADO

### Alcance del Proyecto
Sistema **NO complejo** de gestión de oxigenoterapia para pacientes GES-4 (Cuidados Paliativos), enfocado en:
- Registro y seguimiento de pacientes
- Automatización de flujos entre hojas
- Gestión documental básica
- Validaciones y alertas de cumplimiento de plazos

### Restricciones GES-4
- **Plazo máximo**: 5 días desde confirmación diagnóstica para iniciar tratamiento
- **Cobertura**: 100% pacientes FONASA bajo Ley HCUCH (21.621)
- **Acceso**: Garantizado para cualquier edad con cáncer avanzado

---

## 2. ARQUITECTURA DE DATOS

### 2.1 Planilla Principal: "Seguimiento de O2"

#### HOJA 1: "Historial Pacientes" (Registro Maestro)

**SECCIÓN A: DATOS DE VALIDACIÓN (Columnas a-i)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| a | [Vacía] | - | - | Reservada |
| b | ID_Paciente | Calculado | Auto | `=CONCATENATE(K2,"_",TEXT(J2,"YYYY"),"_CCP")` |
| c | Nombre Problema Salud | Auto | SIGGES | **PENDIENTE DEFINIR** |
| d | Fecha de Garantía | VLOOKUP | Excel CCP → Consolidado | Busca por RUT |
| e | Fecha de IPD | VLOOKUP | Excel CCP → Consolidado | Busca por RUT |
| f | Establecimiento Origen | VLOOKUP | Excel CCP → Consolidado | Columna "CESFAM" |
| g | Vigencia Garantía | ARRAYFORMULA | Calculado | Ver fórmula abajo |
| h | Estado Previsional | Valor fijo | Manual | "FONASA" (por defecto) |
| i | Ley HCUH | Data Validation | Manual | Lista: Sí, No |

**Fórmula Vigencia de Garantía (columna g):**
```javascript
=ARRAYFORMULA(
  IF(J2:J="","",
    IF((D2:D-J2:J)<=3,"Vigente",
      IF((D2:D-J2:J)<=5,"Por Vencer","Vencida")
    )
  )
)
```

**SECCIÓN B: DATOS DE INGRESO PACIENTE (Columnas j-aa)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| j | Fecha Ingreso Paciente | Manual | Usuario | Fecha |
| k | RUT | Manual | Usuario | Solo números, sin guión ni DV |
| l | DV | VLOOKUP | Excel CCP | Extraer de columna "Rut" después del guión |
| m | Nombre | VLOOKUP | Excel CCP | Extraer palabra 1 de "Nombre completo" |
| n | Primer Apellido | VLOOKUP | Excel CCP | Extraer palabra 2 de "Nombre completo" |
| o | Segundo Apellido | VLOOKUP | Excel CCP | Extraer palabra 3 de "Nombre completo" |
| p | Diagnóstico | VLOOKUP | Excel CCP | Columna "Diagnósticos" |
| q | Edad | VLOOKUP | Excel CCP | Columna "Edad" |
| r | Sexo | VLOOKUP | Excel CCP | Columna "Sexo" |
| s | Domicilio | Manual | Usuario | Calle |
| t | Número | Manual | Usuario | Número domicilio |
| u | Comuna | Data Validation | Excel CCP | Lista: Independencia, Til Til |
| v | Teléfono Contacto Paciente | Manual | Usuario | Texto |
| w | Nombre del Tutor | Manual | Usuario | Texto |
| x | Teléfonos Contacto Tutor | Manual | Usuario | Texto |
| y | Email | Manual | Usuario | Email |
| z | ¿Se notificó inicio O2? | Data Validation | Manual | Lista: Sí, No |

**SECCIÓN C: INDICACIÓN DE OXIGENOTERAPIA (Columnas aa-ai)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| aa | Nombre Solicitante Servicio | Manual | Usuario | Médico que prescribe |
| ab | Flujo Indicado por Médico | Manual | Usuario | L/min |
| ac | Seleccione Terapia | Data Validation | Manual | Ver lista abajo |
| ad | Tipo Concentrador | Data Validation | Manual | Ver lista abajo |
| ae | Adjuntar Receta Médica | Script+Link | Botón | `[BOTÓN: Subir Receta]` → URL en celda |
| af | Observaciones | Manual | Usuario | Texto largo |
| ag | Adjuntar Ficha Ingreso Firmada | Script+Link | Botón | `[BOTÓN: Subir Ficha]` → URL en celda |
| ah | Paciente Vigente | Data Validation | Manual | Lista: Sí, No |
| ai | ¿Requiere Recarga? | Data Validation | Manual | Lista: Sí, No |

**Listas desplegables:**
- **Terapia**: 
  - Cilindro 10 m3 + Cilindro tipo E
  - Cilindro de respaldo de 10 m3
  - Otro
- **Concentrador**: 
  - Concentrador 5 lpm + Cilindro tipo E
  - Concentrador 10 lpm + Cilindro tipo E
  - Otro

**SECCIÓN D: EGRESO (Columnas aj-ap)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| aj | Fecha de Egreso | Manual | Usuario | Fecha |
| ak | Motivo de Egreso | Data Validation | Manual | Lista: Fallecido, Traslado, Otro |
| al | Fecha de Alta Médica | Manual | Usuario | Fecha |
| am | Adjuntar Certificado Defunción | Script+Link | Botón | `[BOTÓN: Subir Cert]` → URL en celda |
| an | Fecha Tentativa Retiro Equipo | Manual | Usuario | Fecha |
| ao | Observaciones | Manual | Usuario | Texto largo |
| ap | Adjuntar Documento Retiro | Script+Link | Botón | `[BOTÓN: Subir Doc]` → URL en celda |

---

#### HOJA 2: "Instalación"

**Trigger de envío desde "Historial Pacientes":**
- Condición: Columna `ag` (Ficha Ingreso Firmada) tiene URL válida
- Acción: Botón "Enviar a Instalación" → copia fila(s) a esta hoja

**SECCIÓN: SEGUIMIENTO DE INSTALACIÓN (Columnas a-p)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| a | [Vacía o ID_Paciente] | Auto | Historial | Referencia |
| b | RUT | Auto | Historial | Columna k |
| c | DV | Auto | Historial | Columna l |
| d | Nombre Paciente | Auto | Historial | Columna m |
| e | Apellido Paterno | Auto | Historial | Columna n |
| f | Apellido Materno | Auto | Historial | Columna o |
| g | Dirección | Auto | Historial | `=CONCATENATE(s,", ",t,", ",u)` |
| h | Fecha Envío Orden | Manual | Usuario | Fecha emisión OES |
| i | Confirmación Disponibilidad Equipos | Data Validation | Manual | Lista: Sí, No |
| j | ¿Paciente Contesta Teléfono? | Data Validation | Manual | Lista: Sí, No |
| k | Fecha Evaluación Técnica | Manual | Usuario | Fecha |
| l | Fecha Ejecución Instalación | Manual | Usuario | Fecha |
| m | Fecha Capacitación | Manual | Usuario | Fecha |
| n | Nombre Paciente/Tutor Capacitado | Manual | Usuario | Texto |
| o | Adjuntar Comprobante Entrega | Script+Link | Botón | `[BOTÓN: Subir Comp]` → URL |
| p | Cumplimiento de Entrega | ARRAYFORMULA | Calculado | Ver fórmula abajo |

**Fórmula Cumplimiento de Entrega (columna p):**
```javascript
=ARRAYFORMULA(
  IF(H2:H="","",
    IF((L2:L-H2:H)<=1,"Vigente","Vencida")
  )
)
```

---

#### HOJA 3: "Recargas"

**Trigger de envío desde "Historial Pacientes":**
- Condición: Columna `ai` (¿Requiere Recarga?) = "Sí"
- Acción: Botón "Enviar a Recargas" → copia fila(s) a esta hoja

**SECCIÓN: SEGUIMIENTO DE RECARGAS (Columnas a-m)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| a | [Vacía o ID_Paciente] | Auto | Historial | Referencia |
| b | Fecha Solicitud | Auto | Sistema | `=TODAY()` al momento de envío |
| c | RUT | Auto | Historial | Columna k |
| d | DV | Auto | Historial | Columna l |
| e | Nombre Paciente | Auto | Historial | Columna m |
| f | Apellido Paterno | Auto | Historial | Columna n |
| g | Apellido Materno | Auto | Historial | Columna o |
| h | Dirección | Auto | Historial | `=CONCATENATE(s,", ",t,", ",u)` |
| i | Observaciones | Manual | Usuario | Texto libre |
| j | N° Servicio Seguimiento | Manual | Usuario | Del call center |
| k | Fecha Entrega Recarga | Manual | Usuario | Fecha |
| l | Adjuntar Orden Entrega | Script+Link | Botón | `[BOTÓN: Subir Orden]` → URL |
| m | Cumplimiento de Entrega | ARRAYFORMULA | Calculado | Ver fórmula abajo |

**Fórmula Cumplimiento de Entrega (columna m):**
```javascript
=ARRAYFORMULA(
  IF(B2:B="","",
    IF((K2:K-B2:B)<=1,"Vigente","Vencida")
  )
)
```

---

#### HOJA 4: "Cajas" (Facturación)

**Trigger de envío desde "Historial Pacientes":**
- Condición: Columna `al` (Fecha de Alta Médica) tiene valor
- Acción: Botón "Enviar a Cajas" → copia fila(s) a esta hoja

**SECCIÓN: FACTURACIÓN (Columnas a-n)**

| Columna | Campo | Tipo | Origen | Lógica |
|---------|-------|------|--------|--------|
| a | [Vacía] | - | - | Reservada |
| b | ID_Paciente | Auto | Historial | Columna b |
| c | RUT | Auto | Historial | Columna k |
| d | DV | Auto | Historial | Columna l |
| e | Nombre Completo | Auto | Historial | `=CONCATENATE(m," ",n," ",o)` |
| f | Edad | Auto | Historial | Columna q |
| g | Teléfono 1 | Auto | Historial | Columna v |
| h | Mail | Auto | Historial | Columna y |
| i | Fecha Emisión Receta | Auto | Historial | Metadata archivo columna ae |
| j | Fecha Ingreso | Auto | Historial | Columna j |
| k | Fecha Solicitud Instalación | VLOOKUP | Instalación | Columna h (buscar por ID) |
| l | Fecha Entrega Recarga | VLOOKUP | Recargas | Columna k (buscar por ID) |
| m | Fecha Egreso | Auto | Historial | Columna aj |
| n | CRI | Manual | Cajero | Código interno |

---

### 2.2 Planilla Externa: "Excel Cuidados Paliativos 2026"

**Hoja: "Consolidado"**

**Columnas utilizadas (mapping):**

| Columna CCP | Uso en Oxígeno | Destino |
|-------------|----------------|---------|
| Nombre completo | Split → Nombre, Ap.Pat, Ap.Mat | Cols m,n,o |
| Rut | Split → RUT + DV | Cols k,l |
| Sexo | Directo | Col r |
| Edad | Directo | Col q |
| Comuna | Directo | Col u |
| Diagnósticos | Directo | Col p |
| CESFAM | Establecimiento origen | Col f |
| Fecha IPD | Directo | Col e |

**Columnas NO utilizadas (ignorar):**
- Servicio Origen
- Evaluación oncología
- Fecha notificación SCCP
- Fecha vencimiento garantía
- Fecha ingreso EU/MD
- Cumplimiento garantía
- Lugar cumplimiento garantía
- Requerimiento atención/oxígeno domiciliaria
- Asistencia psicológica/espiritual
- Seguimientos
- Observaciones
- Derivación a otra UCP
- Fechas de traslado/cierre/fallecimiento
- Lugar fallecimiento
- Educación y fechas
- Meses (todos)

---

## 3. ESPECIFICACIONES DE BOTONES Y SCRIPTS

### 3.1 Sistema de Carga de Archivos

**Estructura de carpetas en Google Drive:**
```
📁 Oxigenoterapia_HCUCH/
  ├── 📁 Recetas_Medicas/
  │   └── RECETA_{RUT}_{NOMBRE_PACIENTE}_{TIMESTAMP}.pdf
  ├── 📁 Fichas_Ingreso/
  │   └── FICHA_{RUT}_{NOMBRE_PACIENTE}_{TIMESTAMP}.pdf
  ├── 📁 Comprobantes_Entrega/
  │   └── COMP_ENTREGA_{RUT}_{NOMBRE_PACIENTE}_{TIMESTAMP}.pdf
  ├── 📁 Certificados_Defuncion/
  │   └── CERT_DEF_{RUT}_{NOMBRE_PACIENTE}_{TIMESTAMP}.pdf
  ├── 📁 Documentos_Retiro/
  │   └── DOC_RETIRO_{RUT}_{NOMBRE_PACIENTE}_{TIMESTAMP}.pdf
  └── 📁 Ordenes_Entrega_Recarga/
      └── ORDEN_RECARGA_{RUT}_{NOMBRE_PACIENTE}_{TIMESTAMP}.pdf
```

**Script genérico de carga:**
```javascript
function subirArchivo(tipoDoc, fila) {
  // tipoDoc: 'receta', 'ficha', 'comprobante', 'certificado', 'retiro', 'orden'
  // fila: número de fila activa
  
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getActiveSheet();
  
  // Obtener datos del paciente
  const rut = sheet.getRange(fila, 11).getValue(); // Columna K
  const nombre = sheet.getRange(fila, 13).getValue(); // Columna M
  const apellido = sheet.getRange(fila, 14).getValue(); // Columna N
  
  // Abrir diálogo HTML para seleccionar archivo
  const html = HtmlService.createHtmlOutputFromFile('FileUploader')
    .setWidth(400)
    .setHeight(300);
  SpreadsheetApp.getUi().showModalDialog(html, 'Subir ' + tipoDoc);
  
  // Proceso continúa en callback desde HTML
}

function guardarArchivo(base64Data, fileName, tipoDoc, fila) {
  const folderIds = {
    'receta': 'FOLDER_ID_RECETAS',
    'ficha': 'FOLDER_ID_FICHAS',
    'comprobante': 'FOLDER_ID_COMPROBANTES',
    'certificado': 'FOLDER_ID_CERTIFICADOS',
    'retiro': 'FOLDER_ID_RETIRO',
    'orden': 'FOLDER_ID_ORDENES'
  };
  
  const folder = DriveApp.getFolderById(folderIds[tipoDoc]);
  const blob = Utilities.newBlob(
    Utilities.base64Decode(base64Data),
    MimeType.PDF,
    generarNombreArchivo(tipoDoc, fila)
  );
  
  const file = folder.createFile(blob);
  const url = file.getUrl();
  
  // Escribir URL en columna correspondiente
  escribirURLEnCelda(tipoDoc, fila, url);
  
  return url;
}
```

### 3.2 Botones por Hoja

#### HOJA "Historial Pacientes" - 7 botones

**Botón 1: "Subir Receta Médica"**
- Ubicación: Menú personalizado "Oxigenoterapia" → "Adjuntar Receta"
- Función: `subirRecetaMedica()`
- Destino: Columna `ae`
- Validación: Verificar RUT ingresado

**Botón 2: "Generar Ficha de Ingreso"**
- Ubicación: Menú "Oxigenoterapia" → "Generar Ficha"
- Función: `generarFichaIngresoPDF()`
- Proceso:
  1. Validar datos obligatorios completos
  2. Generar PDF desde template HTML
  3. Guardar en Drive con nombre: `FICHA_{RUT}_{NOMBRE}`
  4. Abrir PDF en nueva pestaña para impresión/firma

**Botón 3: "Subir Ficha Firmada"**
- Ubicación: Menú "Oxigenoterapia" → "Adjuntar Ficha Firmada"
- Función: `subirFichaFirmada()`
- Destino: Columna `ag`
- Validación: Debe existir ficha generada previamente

**Botón 4: "Enviar a Instalación"**
- Ubicación: Menú "Oxigenoterapia" → "Enviar a Instalación"
- Función: `enviarAInstalacion()`
- Proceso:
  1. Validar filas seleccionadas tienen URL en columna `ag`
  2. Copiar datos a hoja "Instalación"
  3. Marcar en origen como "Enviado a Instalación"
  4. Mostrar confirmación

**Botón 5: "Enviar a Recargas"**
- Ubicación: Menú "Oxigenoterapia" → "Enviar a Recargas"
- Función: `enviarARecargas()`
- Proceso:
  1. Validar columna `ai` = "Sí"
  2. Copiar datos a hoja "Recargas"
  3. Registrar fecha solicitud automática
  4. Mostrar confirmación

**Botón 6: "Subir Certificado Defunción"**
- Ubicación: Menú "Oxigenoterapia" → "Adjuntar Certificado"
- Función: `subirCertificadoDefuncion()`
- Destino: Columna `am`
- Validación: Motivo egreso = "Fallecido"

**Botón 7: "Subir Documento Retiro"**
- Ubicación: Menú "Oxigenoterapia" → "Adjuntar Doc. Retiro"
- Función: `subirDocumentoRetiro()`
- Destino: Columna `ap`

**Botón 8: "Enviar a Cajas"**
- Ubicación: Menú "Oxigenoterapia" → "Enviar a Cajas"
- Función: `enviarACajas()`
- Proceso:
  1. Validar columna `al` (Fecha Alta Médica) tiene valor
  2. Copiar datos a hoja "Cajas"
  3. Marcar como "Listo para facturación"

#### HOJA "Instalación" - 1 botón

**Botón: "Subir Comprobante Entrega"**
- Ubicación: Menú "Oxigenoterapia" → "Adjuntar Comprobante"
- Función: `subirComprobanteEntrega()`
- Destino: Columna `o`

#### HOJA "Recargas" - 1 botón

**Botón: "Subir Orden Entrega"**
- Ubicación: Menú "Oxigenoterapia" → "Adjuntar Orden"
- Función: `subirOrdenEntrega()`
- Destino: Columna `l`

---

## 4. TEMPLATE HTML FICHA DE INGRESO

**Estructura requerida:**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    @page { size: A4; margin: 2cm; }
    body { font-family: Arial; font-size: 11pt; }
    .header { text-align: center; margin-bottom: 20px; }
    .logo-left { float: left; width: 150px; }
    .logo-right { float: right; width: 150px; }
    .title { clear: both; font-size: 18pt; font-weight: bold; }
    .field { margin: 10px 0; }
    .field-label { font-weight: bold; display: inline-block; width: 200px; }
    .checkbox { display: inline-block; width: 20px; height: 20px; border: 2px solid black; }
    .footer { margin-top: 40px; font-size: 9pt; }
  </style>
</head>
<body>
  <div class="header">
    <img src="[LOGO_VITALAIRE]" class="logo-left">
    <img src="[LOGO_HCUCH]" class="logo-right">
    <h1 class="title">FICHA INGRESO</h1>
    <h2>CONVENIO HCUCH</h2>
    <p>SERVICIO OXIGENOTERAPIA DOMICILIARIA AIR LIQUIDE CHILE S.A.</p>
  </div>
  
  <div class="field">
    <span class="field-label">Fecha:</span> {{FECHA}}
  </div>
  <div class="field">
    <span class="field-label">Nombre del paciente:</span> {{NOMBRE_COMPLETO}}
  </div>
  <div class="field">
    <span class="field-label">RUT:</span> {{RUT}}-{{DV}}
  </div>
  <div class="field">
    <span class="field-label">Domicilio:</span> {{DOMICILIO}}
  </div>
  <div class="field">
    <span class="field-label">Comuna:</span> {{COMUNA}}
  </div>
  <div class="field">
    <span class="field-label">Teléfonos de contacto paciente:</span> {{TELEFONO_PACIENTE}}
  </div>
  <div class="field">
    <span class="field-label">Nombre de tutor:</span> {{NOMBRE_TUTOR}}
  </div>
  <div class="field">
    <span class="field-label">Teléfonos Contacto Tutor:</span> {{TELEFONO_TUTOR}}
  </div>
  <div class="field">
    <span class="field-label">Flujo indicado por médico:</span> {{FLUJO}}
  </div>
  
  <div class="field">
    <span class="field-label">Terapia:</span>
    <div style="margin-left: 220px;">
      <div><span class="checkbox">{{CHECK_CONC_5}}</span> Concentrador 5 LPM</div>
      <div><span class="checkbox">{{CHECK_CONC_10}}</span> Concentrador 10 LPM</div>
      <div><span class="checkbox">{{CHECK_CIL_10}}</span> Cilindro 10 m3</div>
      <div><span class="checkbox">{{CHECK_CIL_RESP}}</span> Cilindro 10m3 respaldo</div>
    </div>
  </div>
  
  <div class="field">
    <span class="field-label">Nombre de quien solicita el servicio:</span> {{SOLICITANTE}}
  </div>
  <div class="field">
    <span class="field-label">Observación:</span>
    <div style="margin-left: 0; margin-top: 10px; border: 1px solid black; min-height: 80px; padding: 10px;">
      {{OBSERVACIONES}}
    </div>
  </div>
  
  <div class="footer">
    <p><strong>NO OLVIDAR ENVIAR POR MAIL ESTA FICHA A:</strong></p>
    <p>ci-ingresosvitalaire@airliquide.com</p>
    <p>maria.alvarado@airliquide.com</p>
    <br>
    <p><strong>CONSULTAS Y SOLICITUDES PACIENTES DEBEN LLAMAR A</strong></p>
    <p>CALL CENTER: 6004264114</p>
  </div>
</body>
</html>
```

---

## 5. CONEXIÓN CON PLANILLA EXTERNA

### 5.1 Fórmulas VLOOKUP desde "Excel Cuidados Paliativos 2026"

**Prerequisito:** Importar hoja "Consolidado" como referencia

**Método 1: IMPORTRANGE (Recomendado)**
```javascript
// En celda de configuración (ej: Config!A1)
=IMPORTRANGE("URL_PLANILLA_CCP","Consolidado!A:AH")
```

**Método 2: Script de sincronización periódica**
```javascript
function sincronizarDatosCCP() {
  const planillaCCP_URL = 'URL_PLANILLA_CCP';
  const planillaCCP = SpreadsheetApp.openByUrl(planillaCCP_URL);
  const hojaConsolidado = planillaCCP.getSheetByName('Consolidado');
  
  // Copiar datos a hoja oculta "Datos_CCP" en planilla Oxigenoterapia
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const hojaDatos = ss.getSheetByName('Datos_CCP') || ss.insertSheet('Datos_CCP');
  
  const datos = hojaConsolidado.getDataRange().getValues();
  hojaDatos.clear();
  hojaDatos.getRange(1, 1, datos.length, datos[0].length).setValues(datos);
}

// Trigger diario automático
function crearTriggerSincronizacion() {
  ScriptApp.newTrigger('sincronizarDatosCCP')
    .timeBased()
    .everyDays(1)
    .atHour(6)
    .create();
}
```

### 5.2 Fórmulas de autocompletado

**Ejemplo: Columna `l` (DV) desde RUT:**
```javascript
=IFERROR(
  VLOOKUP(
    K2, 
    IMPORTRANGE("URL_CCP","Consolidado!B:B"),
    1,
    FALSE
  ),
  ""
)
```

**Procesamiento de RUT con guión:**
```javascript
// Extraer solo números
=REGEXEXTRACT(VLOOKUP(K2, Datos_CCP!B:B, 1, FALSE), "(\d+)")

// Extraer DV
=REGEXEXTRACT(VLOOKUP(K2, Datos_CCP!B:B, 1, FALSE), "-(\w+)")
```

**Ejemplo: Columna `m,n,o` (Nombre, Apellidos) desde Nombre Completo:**
```javascript
// Columna m (Nombre)
=IFERROR(SPLIT(VLOOKUP(K2, Datos_CCP!B:C, 2, FALSE), " ", TRUE, FALSE)[1], "")

// Columna n (Primer Apellido)
=IFERROR(SPLIT(VLOOKUP(K2, Datos_CCP!B:C, 2, FALSE), " ", TRUE, FALSE)[2], "")

// Columna o (Segundo Apellido)
=IFERROR(SPLIT(VLOOKUP(K2, Datos_CCP!B:C, 2, FALSE), " ", TRUE, FALSE)[3], "")
```

---

## 6. PLAN DE TRABAJO PROPUESTO

### FASE 1: CONFIGURACIÓN BASE (Semana 1)
- [ ] Crear estructura de carpetas en Drive
- [ ] Configurar permisos de carpetas
- [ ] Establecer conexión IMPORTRANGE con planilla CCP
- [ ] Crear hoja oculta "Datos_CCP" para caché
- [ ] Configurar trigger de sincronización diaria

### FASE 2: FÓRMULAS Y VALIDACIONES (Semana 1-2)
- [ ] Implementar todas las fórmulas ARRAYFORMULA
- [ ] Configurar VLOOKUP para autocompletado desde CCP
- [ ] Crear validaciones de datos (listas desplegables)
- [ ] Implementar formato condicional para alertas visuales
- [ ] Fórmula ID_Paciente único

### FASE 3: MENÚ Y BOTONES (Semana 2)
- [ ] Crear menú personalizado "Oxigenoterapia"
- [ ] Agregar opciones de menú para cada botón
- [ ] Implementar diálogos de confirmación
- [ ] Configurar permisos de ejecución

### FASE 4: SISTEMA DE CARGA DE ARCHIVOS (Semana 2-3)
- [ ] Crear HTML FileUploader genérico
- [ ] Implementar script de carga base64
- [ ] Sistema de renombrado automático
- [ ] Escritura de URLs en celdas
- [ ] Manejo de errores y feedback

### FASE 5: GENERACIÓN DE FICHA PDF (Semana 3)
- [ ] Crear template HTML con CSS
- [ ] Integrar logos (VitalAire + HCUCH)
- [ ] Script de generación PDF desde Google Docs
- [ ] Sistema de apertura automática en nueva pestaña
- [ ] Guardar PDF en Drive

### FASE 6: FUNCIONES DE ENVÍO ENTRE HOJAS (Semana 3-4)
- [ ] Función `enviarAInstalacion()`
- [ ] Función `enviarARecargas()`
- [ ] Función `enviarACajas()`
- [ ] Validaciones previas al envío
- [ ] Prevención de duplicados
- [ ] Logs de auditoría

### FASE 7: TESTING Y AJUSTES (Semana 4)
- [ ] Pruebas con datos reales
- [ ] Verificación de fórmulas
- [ ] Test de carga de archivos
- [ ] Validación de flujos completos
- [ ] Ajustes de UX

### FASE 8: DOCUMENTACIÓN Y CAPACITACIÓN (Semana 4-5)
- [ ] Manual de usuario
- [ ] Video tutoriales
- [ ] Guía de solución de problemas
- [ ] Capacitación equipo SCCP/DCA

---

## 7. CONSIDERACIONES TÉCNICAS

### Limitaciones de Google Apps Script
- Tiempo de ejecución: máximo 6 minutos por función
- Cuota diaria: 90 minutos de ejecución total
- Tamaño archivos: máximo 50 MB por archivo
- IMPORTRANGE: máximo 500,000 celdas por planilla

### Optimizaciones Recomendadas
1. **Caché de datos CCP**: Evitar múltiples IMPORTRANGE en tiempo real
2. **Procesamiento por lotes**: Envío múltiple de filas en una sola operación
3. **Lazy loading**: Cargar datos solo cuando se necesitan
4. **Índices**: Usar columnas de ID para búsquedas rápidas

### Seguridad
- Carpetas de Drive con permisos restrictivos
- Solo usuarios autorizados pueden ejecutar scripts
- Log de auditoría para cambios críticos
- Backup automático semanal

---

## 8. ESTRUCTURA DE ARCHIVOS DEL PROYECTO

```
📁 Apps Script Project: "Oxigenoterapia_HCUCH"
  ├── 📄 Código.gs (script principal)
  ├── 📄 Menus.gs (creación de menús)
  ├── 📄 FileUpload.gs (sistema de carga)
  ├── 📄 GenerarFicha.gs (generación PDF)
  ├── 📄 EnvioHojas.gs (transferencia datos)
  ├── 📄 Utilidades.gs (funciones auxiliares)
  ├── 📄 FileUploader.html (interfaz carga)
  ├── 📄 FichaTemplate.html (template PDF)
  └── 📄 Config.gs (constantes y configuración)
```

---

## 9. PRÓXIMOS PASOS INMEDIATOS

1. ¿Tienes ya creada la planilla "Seguimiento de O2" con las hojas?
2. ¿Tienes acceso a la planilla "Excel Cuidados Paliativos 2026"?
3. ¿Necesitas que cree primero la estructura base de la planilla?
4. ¿Prefieres que empecemos directamente con los scripts?
5. ¿Hay alguna prioridad específica (ej: primero el sistema de carga)?

**Mi recomendación:**
Empezar por:
1. Configurar estructura de carpetas Drive
2. Establecer conexión con planilla CCP
3. Implementar fórmulas de autocompletado
4. Luego pasar a scripts y botones

¿Procedemos así o prefieres otro orden?
