# Reglas propuestas — Fase 2

Hallazgos de ingeniería extraídos del análisis del repositorio
[`tarea-2.`](.), organizados por categoría. Cada regla cita al menos
un hecho concreto (archivo, carpeta o comportamiento observado) y
ofrece una guía accionable para futuros contribuyentes o agentes.

---

## Arquitectura

### A-1 — Separar lógica de negocio de las rutas HTTP
**Hecho:** `backend/app/routes.py` (~400 líneas) mezcla definición de rutas, generación de datos mock,
filtrado, agregación, detección de alertas y modelos Pydantic en un solo archivo.  
**Regla:** Extraer la lógica de negocio a módulos separados (`services/`, `models/`, `generators/`).
Las rutas deben limitarse a recibir requests, delegar en servicios y devolver responses.

### A-2 — No regenerar datos mock en cada request
**Hecho:** `generate_mock_movements(seed=42)` se invoca en **7 endpoints distintos** de
`routes.py` (líneas 186, 193, 199, 232, 265, 308, 349). Cada llamada genera 360 objetos
desde cero.  
**Regla:** Cachear el dataset mock con `lru_cache` o un singleton para que se genere una sola vez
por proceso, no por request.

### A-3 — Unificar el filtro `business_type` dentro de `filter_movements`
**Hecho:** El filtro por `business_type` se aplica manualmente con list comprehension en
4 endpoints (`get_metrics_summary`, `get_top_categories`, `get_metrics_comparison`,
`get_metrics_alerts`) antes de llamar a `filter_movements`, mientras que `category` y
`operation_type` se filtran dentro de la función unificada.  
**Regla:** Añadir `business_type` como parámetro de `filter_movements()` para evitar
duplicación de lógica de filtrado.

### A-4 — Mover `seed=42` a una constante compartida
**Hecho:** El literal `42` aparece hardcodeado en 7 endpoints de `routes.py` y en
`test_routes.py`. Si se cambia la semilla, hay que actualizarlo en 8+ lugares.  
**Regla:** Definir `MOCK_SEED = 42` como constante de módulo en `routes.py` y referenciarla
en tests también.

### A-5 — Eliminar CORS `allow_origins=["*"]` con `allow_credentials=True`
**Hecho:** En `backend/app/main.py` (línea 9) se configura CORS con
`allow_origins=["*"]` y `allow_credentials=True`. La especificación CORS
prohíbe el comodín cuando `credentials=true` — los navegadores ignoran el `*`.  
**Regla:** En desarrollo usar `allow_origins=["*"]` con `allow_credentials=False`.
Si se necesitan credenciales, listar orígenes explícitos.

---

## Naming & Conventions

### N-1 — Rutas: archivo `routes.py`, funciones `get_*`
**Hecho:** El backend usa `backend/app/routes.py` (no `views.py`, `endpoints.py`, etc.)
y todas las funciones de ruta se nombran `get_metrics`, `get_b2b_metrics`,
`get_metrics_summary`, etc.  
**Regla:** Mantener esta convención: archivo `routes.py` para definiciones de endpoints,
prefijo `get_` para handlers GET.

### N-2 — Helpers "privados" con guion bajo, públicos sin prefijo
**Hecho:** `_build_movement` y `_year_for_month` tienen prefijo `_` (convención Python
para uso interno), mientras que `filter_movements`, `summarize_movements`,
`build_metrics_facets` no llevan prefijo.  
**Regla:** Usar `_` para funciones que solo se usan dentro del módulo; funciones
públicas (potencialmente reutilizables) sin prefijo.

### N-3 — Frontend: kebab-case para archivos, PascalCase para componentes y tipos
**Hecho:**  
- Archivos: `kpi-card.tsx`, `income-outcome-chart.tsx`, `financial-utils.ts`  
- Componentes: `export function KPICard`, `export function IncomeOutcomeChart`  
- Tipos: `interface KPIMetrics`, `type OperationType`  
- CSS vars: `--chart-income`, `--income-badge`  
**Regla:** Usar kebab-case para nombres de archivo, PascalCase para componentes y tipos,
y kebab-case para variables CSS.

### N-4 — Tests: nomenclatura `test_<feature>_<scenario>`
**Hecho:** `test_b2b_endpoint_only_returns_b2b_records`, `test_health_endpoint_returns_ok`,
`test_metrics_endpoint_respects_date_filters`.  
**Regla:** Nombrar tests con el patrón `test_<unidad>_<condición>` para que el nombre
describa qué se prueba y bajo qué circunstancia.

---

## Testing

### T-1 — Usar `conftest.py` para configuración de pytest, no para manipular `sys.path`
**Hecho:** `backend/tests/conftest.py` inserta `ROOT_DIR` en `sys.path` manualmente.
Esto es frágil y no sigue las mejores prácticas de pytest.  
**Regla:** Configurar `PYTHONPATH` o usar `pythonpath` en `pyproject.toml` / `setup.cfg`
en lugar de mutar `sys.path` en `conftest.py`.

### T-2 — Cada test debe verificar un comportamiento específico
**Hecho:** `test_b2b_endpoint_only_returns_b2b_records` verifica status 200, que todos
los items sean B2B, y que estén ordenados por fecha — pero todo en una misma
función.  
**Regla:** Mantener tests atómicos. Si un test verifica múltiples condiciones,
separar en tests distintos o usar aserciones parametrizadas.

### T-3 — Usar seed fijo para datos mock en tests
**Hecho:** `generate_mock_movements(seed=42)` produce datos deterministas y
reproducibles.  
**Regla:** Fijar siempre una semilla en tests que usen datos generados aleatoriamente.
Documentar el seed elegido.

### T-4 — Agregar tests unitarios para funciones de filtrado y agregación
**Hecho:** `test_routes.py` prueba principalmente endpoints vía `TestClient`.
Funciones como `filter_movements_by_date`, `summarize_movements`,
`detect_outcome_alerts` no tienen tests directos (solo se prueban indirectamente
a través de los endpoints).  
**Regla:** Añadir tests unitarios para cada función pública de `routes.py`
para aislar errores de lógica de negocio de errores de integración HTTP.

---

## Documentación

### D-1 — Crear la estructura `.agents/rules/`, `.agents/skills/` y `memory-bank/`
**Hecho:** `AGENTS.md` (líneas 1-5) especifica que los agentes deben buscar reglas en
`.agents/rules/`, skills en `.agents/skills/` y memoria en `memory-bank/`. Ninguno
de estos directorios existe.  
**Regla:** Mantener la estructura de directorios que `AGENTS.md` describe. Crear
`.gitkeep` en cada uno para que persistan vacíos si es necesario.

### D-2 — Mantener `frontend/.env.example` sincronizado con el código
**Hecho:** `README.md` referencia `frontend/.env.example` y el archivo **sí existe**.
Contiene `VITE_API_BASE_URL=` que se usa en `App.tsx` vía `import.meta.env.VITE_API_BASE_URL`.  
**Regla:** Mantener `.env.example` sincronizado con las variables de entorno reales
que el código consume. Cualquier nueva variable `VITE_*` debe agregarse aquí.

### D-3 — README bilingüe con secciones ocultas para badges
**Hecho:** `README.md` usa comentarios HTML `<!-- hide -->`/`<!-- endhide -->` para
ocultar badges institucionales, y enlaza a `README.es.md` para la versión en español.  
**Regla:** Mantener este patrón de documentación bilingüe con secciones colapsables
para contenido institucional no esencial.

---

## Developer Experience (DX)

### R-1 — Usar `--reload` en desarrollo, quitarlo en producción
**Hecho:** El `Dockerfile` del backend (`CMD` con `uvicorn ... --reload`) está
diseñado para desarrollo con recarga automática.  
**Regla:** Mantener `--reload` en desarrollo. Para producción, usar un CMD
separado (o docker-compose.override.yml) sin `--reload` y sin `debugpy`.

### R-2 — Aprovechar el proxy de Vite para desarrollo local
**Hecho:** `vite.config.ts` configura un proxy de `/api` a `http://backend:8000`,
y `App.tsx` usa `import.meta.env.VITE_API_BASE_URL ?? ""` (cadena vacía = proxy).  
**Regla:** No hardcodear URLs de backend en el frontend. Usar el proxy de Vite
en desarrollo y `VITE_API_BASE_URL` para otros entornos.

### R-3 — Mantener `@/` alias como path base del frontend
**Hecho:** `tsconfig.app.json` define `"@/*": ["./src/*"]` y `vite.config.ts`
lo resuelve con `path.resolve(__dirname, "./src")`. Todos los imports usan
`@/components/...`, `@/lib/...`.  
**Regla:** Usar siempre el alias `@/` para imports locales del frontend, nunca
rutas relativas como `../../lib/...`.

### R-4 — TypeScript estricto: mantener `noUnusedLocals` y `noUnusedParameters`
**Hecho:** `tsconfig.app.json` tiene `"noUnusedLocals": true` y
`"noUnusedParameters": true`.  
**Regla:** No relajar estas reglas. Si una variable o parámetro no se usa,
eliminarlo o prefijarlo con `_`.

---

## Data & Mocking

### M-1 — Los datos mock del backend y del frontend no deben divergir
**Hecho:** El backend genera 360 movimientos mock con `random.uniform(800, 12000)`
mientras que `frontend/src/lib/mock-data.ts` contiene 49 movimientos hardcodeados
con valores como `48200`, `12400`, etc. — escalas y distribución diferentes.  
**Regla:** Usar una única fuente de datos mock. Si el frontend necesita datos
offline, consumir el mismo generador del backend o sincronizar formatos.

### M-2 — El dataset mock debe tener cobertura de todos los valores de catálogo
**Hecho:** `mock-data.ts` del frontend tiene 49 movimientos. Algunas categorías
como "others" en operation_type "outcome" solo aparecen una vez (abril).  
**Regla:** Asegurar que los datos mock incluyan al menos un ejemplo de cada
categoría, operation_type, business_type y mes para evitar falsos negativos en
pruebas visuales.

### M-3 — Documentar el rango y distribución de los datos mock
**Hecho:** Los montos mock en backend usan `random.uniform(800, 12000)` para income
y `random.uniform(500, 9000)` para outcome (líneas 56-58 de `routes.py`).  
**Regla:** Documentar en un comentario o archivo README los rangos, distribución
y supuestos de los datos mock para que sean comprensibles por otros desarrolladores.

---

## Calidad / Riesgos

### Q-1 — No mezclar `allow_origins=["*"]` con `allow_credentials=True`
**Hecho:** `backend/app/main.py` línea 9. Es una combinación inválida según la
especificación CORS.  
**Regla:** Corregir inmediatamente: usar `allow_origins=["*"]` sin credentials,
o listar orígenes explícitos si se necesitan credentials.

### Q-2 — Evitar ordenamientos redundantes
**Hecho:** `ensure_chronological_order()` hace `sorted()` sobre datos que ya vienen
ordenados de `generate_mock_movements()` (línea 75: `movements.sort(...)`) y de
`filter_movements_by_date()` que preserva el orden original.  
**Regla:** Si los datos ya están ordenados aguas arriba, documentarlo y evitar
el `sorted()` redundante. Agregar un assert para verificar el orden si se desea
defensa adicional.

### Q-3 — No exponer el debugger (`debugpy`) en producción
**Hecho:** El `Dockerfile` del backend expone el puerto 5678 y ejecuta
`python -m debugpy --listen 0.0.0.0:5678`. En un entorno productivo esto
es un riesgo de seguridad.  
**Regla:** Usar perfiles de Docker Compose o un `Dockerfile.prod` sin debugpy
para entornos productivos.

### Q-4 — La línea base de alertas debe ser fija, no acumulativa
**Hecho:** `detect_outcome_alerts()` (línea 159) calcula `baseline` como el
promedio de todos los periodos anteriores procesados hasta el momento. Esto
significa que la línea base cambia a medida que se evalúan más periodos,
distorsionando las alertas.  
**Regla:** Calcular la línea base sobre un conjunto fijo de periodos (ej. los
primeros N meses o una ventana deslizante) en lugar de acumulativa.

### Q-5 — Extraer `business_type` filter de las rutas duplicadas
**Hecho:** La expresión `[item for item in movements if item.business_type == business_type]`
aparece en 4 endpoints (summary, top categories, comparison, alerts) y en los
endpoints dedicados b2b/b2c.  
**Regla:** Centralizar este filtro en `filter_movements()` para eliminar
duplicación y reducir riesgo de inconsistency.

### Q-6 — El frontend debe reintentar ante fallos de red
**Hecho:** `App.tsx` (`fetchFinancialData()`) falla silenciosamente mostrando un
mensaje de error, pero no reintenta. En entornos con latencia variable, un único
fallo de red deja el dashboard vacío.  
**Regla:** Implementar reintentos con backoff exponencial en `fetchFinancialData()`
o usar una librería como `react-query`/`SWR`.

### Q-7 — No hay validación de `start_date` vs `end_date`
**Hecho:** Los endpoints aceptan cualquier combinación de `start_date` y `end_date`,
incluso `start_date > end_date`, lo que devuelve listas vacías sin advertencia.  
**Regla:** Agregar validación Pydantic que asegure `start_date <= end_date`
y devolver un error 422 descriptivo si no se cumple.
