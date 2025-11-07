
# Tips Prácticos SAP Fiori / UI5 / BTP / BAS

Este documento recopila tips útiles para depuración, mantenimiento y desarrollo en SAP Fiori, SAPUI5 y BAS (Business Application Studio). Puedes ir agregando más tips con el tiempo para mantenerlo como una referencia viva.

---

## 🔍 Cómo obtener la URL real de un servicio OData desde SAP Fiori (sin $batch)

Cuando una app SAP Fiori consume datos desde un servicio OData, muchas veces las solicitudes se realizan mediante `$batch`, lo que dificulta ver directamente la información del backend.

Este método permite extraer la URL real para inspeccionar los datos en bruto.

### 1. Abrir la aplicación y consola del navegador
1. Abre la aplicación SAP Fiori en tu navegador.
2. Presiona `F12` para abrir **Developer Tools**.
3. Ve a la pestaña **Network** (Red).

### 2. Filtrar solicitudes OData
En la barra de filtro escribe:
```
odata
```
o
```
$batch
```

### 3. Identificar la llamada batch
Ubica algo como:
```
/sap/opu/odata/sap/<SERVICIO>/$batch
```

Haz clic y revisa la pestaña **Response**.

### 4. Extraer la operación GET de dentro del batch
Ejemplo de respuesta dentro del batch:
```
GET DataSolicitudPracticaSet(ObjidCs='00307270',ObjidSm='02030605',ObjidPr='51803054') HTTP/1.1
```

Esto corresponde al **EntitySet + Llaves**.

### 5. Construir la URL completa
La estructura base es:

```
<BASE URL>/sap/opu/odata/sap/<SERVICIO>/<ENTITYSET>(<CLAVES>)?$format=json
```

Ejemplo final:
```
https://<hostname>/sap/opu/odata/sap/ZFPRACTPROF_SRV/DataSolicitudPracticaSet(ObjidCs='00307270',ObjidSm='02030605',ObjidPr='51803054')?$format=json
```

### 6. Ver datos expandidos
Si quieres obtener datos relacionados:
```
&$expand=RelNav1,RelNav2
```

Ejemplo:
```
...?ObjidPr='51803054')?$format=json&$expand=PracticasNav,HistorialNav
```

### 7. Interpretación
| Resultado | Significa |
|----------|-----------|
| Devuelve datos | Backend correcto → revisar UI5 (bindings, models, view). |
| No devuelve datos | Revisar lógica ABAP, filtros, autorizaciones o llaves. |

---

## 📌 Beneficios
- Permite validar si el error es del **backend** o de la **UI**.
- Ahorra horas de depuración.
- Entrega visibilidad de estructuras reales.

---

## 📂 Próximos tips a agregar
- Cómo configurar destino en BAS.
- Cómo levantar aplicación UI5 local con proxy.
- Buenas prácticas para structure de controladores y modelos.
- Manejo de formateadores (`formatter.js`) y conversión de fechas `/Date(...)`.
- Navegación con routers y patrones `manifest.json`.
- Cómo debugear modelos JSON vs ODataModel.

---

Mantén este archivo como guía viva, actualizando con lo aprendido en cada proyecto.
