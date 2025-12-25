# Funcionalidades Clave de GENis

## 🧬 Perfiles
* Alta datos de la muestra (metadata) manual
* Modificación de datos de la muestra
* Alta de análisis manual (con doble carga)
* Alta de análisis individual a través de archivo
* Ampliación de genotipificación manualmente y a través de archivo
* Alta masiva de análisis
* Alta de electroferogramas
* Alta de mezclas
* Etiquetado de mezclas:
    * Con etiquetas existentes
    * Con etiquetas genéricas
* Para los genetistas: aceptación o rechazo de los análisis dados de alta masivamente
* Búsquedas avanzadas por datos de la muestra

## 🔍 Matching
* Matches de perfiles para cromosomas:
    * Autosómicos, X, Y, Mitocondrial
* Matches con severidad Alta, Media y Baja (según especificaciones ENFSI)
* Cálculo de Random Matching Probability (RMP) y Likelihood Ratio (LR) parametrizable por:
    * Modelos: Hardy-Weinberg, NRC II Recomendación 4.1 y NRC II
    * Generación de hipótesis para cálculo de LR con parámetros de drop-in, drop-out, subestructura poblacional y cantidad de desconocidos en cada una.
    * Bases de frecuencias alélicas
* Matching contra perfiles de mezcla
* Matching parametrizable por subcategorías de los perfiles
* Saseo de frecuencias alélicas

## 🔔 Notificaciones
* Nuevos perfiles dados de alta cuyos análisis están pendientes
* Nuevos análisis dados de alta masivamente pendientes de aprobación o rechazo
* Perfiles a cargo del usuario que son parte de un match

## Otras Funcionalidades
* Alta de laboratorios
* Alta de genetistas (no usuarios del sistema)