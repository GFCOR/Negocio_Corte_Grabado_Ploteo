# Negocio_Corte_Grabado_Ploteo

Repositorio base para la página web de negocio de corte, grabado y ploteo, con futura generación de cotizaciones en PDF.

## Configuración inicial recomendada

### 1) Acceso privado (solo tu persona)
En GitHub:
1. `Settings` → `General` → `Danger Zone` (si aplica) / visibilidad.
2. Confirmar que el repositorio esté en **Private**.
3. `Settings` → `Collaborators and teams`: dejar solo tu usuario con acceso.

### 2) Estado de `.gitignore`
Este repositorio ya incluye un `.gitignore` pensado para proyecto web con backend y generación de PDF, evitando subir:
- dependencias (`node_modules/`, `.venv/`)
- variables de entorno (`.env*`)
- builds (`dist/`, `build/`, `.next/`)
- archivos temporales y del sistema

## Estrategia de ramas recomendada

### Ramas a crear
- `main`: producción estable
- `develop`: integración de cambios antes de producción
- `feature/*`: nuevas funcionalidades (ej. `feature/cotizacion-pdf`)
- `hotfix/*`: correcciones urgentes en producción
- `release/*`: preparación de versión (opcional)

### Flujo sugerido
1. Crear ramas `feature/*` desde `develop`.
2. Hacer PR de `feature/*` hacia `develop`.
3. Cuando esté listo para publicar, merge de `develop` hacia `main`.
4. Usar `hotfix/*` desde `main` solo para urgencias.

## Cotización en PDF (plan mínimo de implementación)

Para la funcionalidad de “tengo duda de lo que quiero, pero quiero cotización”:
1. Formulario web con campos: tipo de servicio (corte/grabado/ploteo), material, medidas, cantidad, notas y datos de contacto.
2. Motor de cálculo base (reglas iniciales por tipo de trabajo).
3. Generación de PDF con:
   - folio de cotización
   - fecha
   - detalle de conceptos
   - total estimado
   - vigencia y notas
4. Guardar cotización para consulta futura (base de datos o archivo estructurado).

Rama recomendada para iniciar esto: `feature/cotizacion-pdf`.
