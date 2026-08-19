# Plan de Arquitectura y Seguridad — Sitio Web CNC / Láser / Impresión

**Estado del proyecto:** greenfield — sin código existente (confirmado por el usuario). Por lo tanto, el "paso 1" de tu prompt (inspeccionar repositorio) **NO APLICA** : no hay repo que inspeccionar. Este documento reemplaza esa fase por un **diseño propuesto** que cumple los 20 controles desde el día 0, en vez de una auditoría de código real.

Todo lo marcado como **NO IMPLEMENTADO** lo es porque no existe código todavía — es el punto de partida, no un hallazgo de falla.

## 0\. Supuestos (deben confirmarse contigo antes de escribir código)

**Decisión** |  **Propuesta** |  **Por qué** |  **Estado**
---|---|---|---
Frontend |  Next.js (App Router) + TypeScript + Tailwind |  Ya tienes experiencia en React/Tailwind |  PROPUESTA — a confirmar
Backend/DB |  Supabase (Postgres + Auth + Storage) |  RLS nativo en Postgres, Storage con RLS integrado, evita construir auth/uploads desde cero |  PROPUESTA — a confirmar
Hosting |  Vercel (frontend) + Supabase Cloud (backend) |  Combinación estándar, HTTPS forzado por defecto |  PROPUESTA — a confirmar
WhatsApp |  Enlace directo wa.me/... (no WhatsApp Business API) para el MVP |  Evita manejar tokens/webhooks adicionales; API oficial se puede agregar después si se necesita automatizar |  PROPUESTA — a confirmar
Cuentas de clientes |  No hay login público de clientes en el MVP; solo formulario de cotización + panel admin |  Simplicidad; reduce superficie de ataque (menos autenticación = menos que asegurar) |  PROPUESTA — a confirmar

Si cambias cualquiera de estos supuestos (por ejemplo, si ya tienes hosting o DB decidido, o si quieres cuentas de cliente), el modelo de datos y las políticas RLS de las secciones 6–9 deben ajustarse.

## 1\. Arquitectura propuesta

```
Cliente (navegador)
│
├── Next.js App Router (Vercel)
│ ├── Páginas públicas (SSR/SSG): servicios, materiales, galería, cotizador, contacto
│ ├── Server Actions / Route Handlers → validan input, aplican reglas de negocio,
│ │ y son el ÚNICO lugar que calcula precios finales y decide qué se guarda
│ └── /admin (protegido) → panel administrativo, requiere sesión + rol admin
│
└── Supabase
├── Postgres (RLS activado en TODAS las tablas, deny-by-default)
├── Auth (solo para staff/admin, no para clientes en el MVP)
└── Storage
├── bucket "quote-files" (privado, RLS, signed URLs)
└── bucket "gallery" (público, solo lectura, sin datos sensibles)
```

Principio clave: el cliente (navegador) **nunca** tiene la service_role key ni puede escribir campos administrativos directamente. Toda escritura sensible pasa por un Route Handler/Server Action que valida y aplica un allowlist de campos.

## 2\. Riesgos identificados (para este tipo de negocio, no genéricos)

  1. **Archivos de clientes con propiedad intelectual** (planos, diseños) — el mayor activo a proteger. Un bucket mal configurado como público expone diseños de clientes a cualquiera con el link.

  2. **Formulario de cotización público** — vector típico de spam/DoS y de intentos de manipular el precio final si el precio se calcula en el cliente y se confía en él.

  3. **IDOR sobre cotizaciones** — si las cotizaciones se identifican con IDs secuenciales, cualquiera podría iterar /cotizacion/123, /124... y ver datos de otros clientes.

  4. **Panel admin como único punto de fallo** — si se compromete, se accede a todos los archivos y datos de clientes.

  5. **Mass assignment en formularios** — el cliente podría intentar enviar campos como status: "Aprobado" u owner_id propios si el backend no filtra explícitamente qué campos acepta.

  6. **CVEs recientes en el stack** : en diciembre de 2025 se reveló una vulnerabilidad crítica (CVSS 10.0) en el protocolo de React Server Components que afectaba apps Next.js App Router en configuración por defecto, y en enero de 2026 un CVE adicional (denegación de servicio por agotamiento de memoria) — referencia en la sección de Fuentes. Esto confirma que **mantener Next.js actualizado y el escaneo de dependencias (control 20) no es opcional** , es P0 de facto para este framework.

## 3\. Matriz de los 20 controles obligatorios

**#** |  **Control** |  **Estado** |  **Evidencia** |  **Riesgo** |  **Acción** |  **Prioridad**
---|---|---|---|---|---|---
1 |  Ocultar API keys y secretos |  NO IMPLEMENTADO |  No existe código |  Alto — exposición de service_role key en bundle cliente si se usa mal el prefijo |  Variables de entorno; en Next.js **nunca** prefijar secretos con NEXT_PUBLIC_ (ese prefijo los envía al bundle del navegador) |  P0
2 |  Purgar secretos de Git |  NO APLICA |  No existe historial de Git aún |  — |  Prevención desde el primer commit: .gitignore con .env*, hook de pre-commit con secret scanning (ej. gitleaks) |  P2
3 |  Claves públicas vs privadas |  NO IMPLEMENTADO |  No existe código |  Alto |  anon key de Supabase puede ir en cliente (está diseñada para eso, protegida por RLS); service_role key solo en variables de entorno server-side |  P0
4 |  Row Level Security |  NO IMPLEMENTADO |  No existe schema |  Crítico |  RLS activado y con política deny-by-default en TODAS las tablas desde el primer CREATE TABLE, no como parche posterior |  P0
5 |  Encriptación (tránsito/reposo) |  NO VERIFICADO |  Depende del plan/infra de Supabase, no verificable sin cuenta activa |  Medio |  Confirmar en el dashboard de Supabase que TLS está forzado y cifrado en reposo activo (es el comportamiento estándar de su infraestructura, pero debe confirmarse, no asumirse) |  P1
6 |  Forzar autenticación en funciones admin |  NO IMPLEMENTADO |  No existe código |  Crítico |  Middleware de Next.js que verifica sesión en /admin/* \+ verificación adicional en cada Route Handler (nunca confiar solo en ocultar la ruta en frontend) |  P0
7 |  Restringir acceso a registros (IDOR/BOLA) |  NO IMPLEMENTADO |  No existe código |  Crítico |  UUIDs no secuenciales como identificadores; RLS por owner/rol, no por "conocer el ID" |  P0
8 |  Prevenir mass assignment |  NO IMPLEMENTADO |  No existe código |  Alto |  Validación con allowlist explícito (Zod) en cada mutation; el cliente nunca envía status, role, owner_id, final_price |  P1
9 |  Cookies y sesiones |  NO IMPLEMENTADO |  No existe código |  Medio |  Supabase Auth maneja la sesión; confirmar que las cookies usan HttpOnly, Secure, SameSite=Lax o Strict |  P1
10 |  Contraseñas |  NO APLICA (clientes) / NO IMPLEMENTADO (admin) |  No hay cuentas de cliente en el MVP; admin no existe aún |  Alto (para admin) |  Delegar hashing a Supabase Auth (no reinventar); nunca guardar contraseñas propias en texto plano |  P1
11 |  Protección de login |  NO IMPLEMENTADO |  No existe código |  Medio |  Rate limiting en el endpoint de login (Supabase Auth ya limita intentos, pero agregar throttling propio en el middleware/edge) |  P1
12 |  AntiBot |  NO IMPLEMENTADO |  No existe código |  Medio |  Cloudflare Turnstile en formulario de contacto y cotización, con validación del token en el servidor (nunca solo en el cliente) |  P2
13 |  Parametrización |  NO APLICA (aún no hay queries) |  — |  — |  Por diseño: usar el query builder de Supabase/Postgres, nunca SQL concatenado con input de usuario |  P1
14 |  Validación de inputs |  NO IMPLEMENTADO |  No existe código |  Alto |  Schemas Zod server-side para cada endpoint (tipos, rangos, longitudes, enums); la validación de frontend es solo UX |  P1
15 |  XSS y contenido de usuarios |  NO IMPLEMENTADO |  No existe código |  Medio |  React escapa por defecto; evitar dangerouslySetInnerHTML en descripciones de proyectos/mensajes de contacto; si se necesita HTML enriquecido, sanitizar con una librería dedicada, no regex propia |  P1
16 |  Upload seguro de archivos |  NO IMPLEMENTADO |  No existe código |  **Crítico** — es el control más importante de este proyecto |  Bucket privado en Supabase Storage; createSignedUrl() para acceso temporal; validar tipo real de archivo (no solo extensión); límite de tamaño; nombres generados por servidor (UUID), nunca el nombre original del cliente; RLS en storage.objects restringido a rol admin para lectura |  P0
17 |  Minimización de respuestas API |  NO IMPLEMENTADO |  No existe código |  Bajo-Medio |  select() explícito de columnas en cada query a Supabase, nunca select *, especialmente en endpoints públicos |  P2
18 |  Security Headers |  NO IMPLEMENTADO |  No existe código |  Medio |  CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame-ancestors configurados en next.config.js/middleware |  P2
19 |  HTTPS |  NO APLICA (aún no hay deployment) |  — |  — |  Vercel fuerza HTTPS por defecto; verificar certificado y ausencia de mixed content una vez desplegado |  P3 (verificación post-deploy)
20 |  Escaneo de dependencias |  NO IMPLEMENTADO |  No existe código |  Alto (dado el historial reciente de CVEs en Next.js/RSC) |  npm audit \+ Dependabot/Snyk en CI desde el primer commit |  P2

## 4\. Plan por prioridad

**P0 — Crítico (bloqueante antes de cualquier deploy):** controles 1, 3, 4, 6, 7, 16. **P1 — Alto:** controles 5, 8, 9, 10, 11, 13, 14, 15. **P2 — Medio:** controles 2, 12, 17, 18, 20. **P3 — Mejoras:** control 19 (verificación post-deploy) + defense-in-depth adicional (logging de acceso admin auditado, políticas de retención de archivos, gates de seguridad en CI/CD).

## 5\. Estructura de archivos propuesta

```
/app
/(public)/servicios
/(public)/corte-cnc
/(public)/grabado-cnc
/(public)/impresion
/(public)/materiales
/(public)/galeria
/(public)/cotizador
/(public)/contacto
/admin
/servicios /materiales /medios-impresion /proyectos /solicitudes
middleware.ts ← protege todo /admin
/lib
/supabase (clients: server-only y browser-safe, separados)
/validation (schemas Zod, allowlists)
/pricing (lógica de cálculo autoritativo, SOLO server-side)
/app/api (o Server Actions)
/quotes/route.ts ← recibe cotizaciones, valida, calcula precio real
/uploads/route.ts ← genera signed upload URL tras validar la cotización
supabase/
migrations/ ← SQL versionado: schema + políticas RLS juntas
.env.local (nunca commiteado)
.gitignore
```

## 6\. Modelo de datos (con RLS por tabla)

**Tabla** |  **Propósito** |  **RLS (resumen)**
---|---|---
profiles |  Extiende auth.users; campo role ('admin'/'staff') |  Usuario lee su propio perfil; **nadie** puede modificar su propio role vía cliente (solo un proceso admin server-side)
services |  Servicios ofrecidos |  Lectura pública si active=true; escritura solo admin
materials |  Materiales CNC |  Igual que services
print_media |  Medios de impresión (A0–A4) |  Igual que services
projects |  Galería de proyectos |  Lectura pública si published=true; escritura solo admin
quotes |  Solicitudes de cotización |  **INSERT** permitido vía Route Handler (no INSERT directo del cliente a la tabla); **SELECT** restringido a admin — no hay "ver mi cotización por ID" público en el MVP; si se quiere ese feature, usar un token largo no adivinable, nunca el ID de la fila
quote_files |  Metadata de archivos subidos (FK a quotes) |  Mismo patrón que quotes: solo admin lee
messages |  Formulario de contacto |  INSERT vía Route Handler con rate limit + Turnstile; SELECT solo admin
faqs |  Preguntas frecuentes |  Lectura pública si published=true; escritura solo admin

Regla transversal: **deny-by-default** — cada tabla nace sin políticas (= nadie accede a nada) y se agregan políticas explícitas una por una, con test para cada una.

## 7\. Arquitectura de autenticación

  * Supabase Auth exclusivamente para staff/admin — no hay cuentas de cliente en el MVP.

  * El rol (admin/staff) vive en la tabla profiles, protegido por RLS: un usuario puede leer su propio rol pero **no puede escribirlo** ; solo se asigna manualmente o vía un proceso server-side con service_role.

  * middleware.ts de Next.js verifica sesión antes de servir cualquier ruta /admin/*.

  * Cada Route Handler bajo /admin **también** verifica el rol server-side (nunca confiar solo en el middleware ni en ocultar el link en el frontend — control 6 explícitamente pide esto).

## 8\. Arquitectura de storage (uploads de clientes)

  1. Cliente sube archivo → Route Handler valida: extensión permitida, tamaño máximo, y **tipo MIME real** (no solo la extensión ni el Content-Type declarado por el navegador).

  2. Si pasa validación, el servidor genera una URL de subida firmada hacia el bucket privado quote-files, con un nombre de archivo generado por el servidor (UUID), nunca el nombre original.

  3. Lectura de archivos: **solo** vía createSignedUrl() con expiración corta, generada exclusivamente desde el panel admin tras verificar el rol.

  4. RLS en storage.objects restringe listado/lectura al rol admin; el bucket **no** es público.

  5. Política de retención: definir cuánto tiempo se conservan archivos de cotizaciones no aprobadas (a decidir con el negocio, no es una decisión puramente técnica).

## 9\. Arquitectura del cotizador

  1. Cliente completa formulario (servicio, material, dimensiones, cantidad) → el frontend muestra un **estimado** calculado en el cliente, solo para UX (nunca es el precio final).

  2. Al enviar, un Route Handler:

     * Valida todos los campos contra un schema Zod con allowlist estricto.

     * Recalcula el precio en el **servidor** , usando la tabla de precios como única fuente de verdad — el precio que el cliente vio o envió **nunca se confía**.

     * Valida el archivo adjunto (ver sección 8).

     * Guarda la cotización con status = 'Nuevo'.

  3. Estados sugeridos (los que ya definiste): Nuevo → Revisando → Falta información → Cotizado → Aprobado → En producción → Terminado → Entregado → Cancelado. Las transiciones de estado solo las hace el admin desde el panel, nunca el cliente.

  4. Rate limiting + Turnstile en el endpoint de envío para prevenir spam/DoS.

## 10\. Pruebas necesarias

**Categoría** |  **Qué probar**
---|---
RLS |  Para cada tabla: un usuario anónimo no puede leer/escribir filas fuera de lo permitido; un admin sí puede
IDOR/BOLA |  Intentar acceder a una cotización/archivo cambiando el ID/UUID en la URL o request
Mass assignment |  Enviar campos no permitidos (role, status, final_price) en un request y confirmar que se ignoran o rechazan
Validación de input |  Enviar tipos, longitudes y formatos inválidos a cada endpoint
Upload |  Subir archivo con extensión falsa (ej. .jpg que en realidad es un ejecutable), archivo sobre el límite de tamaño, y confirmar que el bucket no es enumerable públicamente
Rate limit |  Confirmar bloqueo tras N intentos en login y en el formulario de cotización
Headers |  Verificar con una herramienta de análisis de headers que CSP/HSTS/etc. están presentes en producción
Dependencias |  npm audit limpio o con hallazgos documentados y priorizados

## 11\. Posibles regresiones

**NO APLICA** — proyecto greenfield, no hay código previo que se pueda romper. El riesgo equivalente aquí no es "regresión" sino **deuda técnica de seguridad** : si se salta la fase P0 para "avanzar más rápido", cada feature nueva construida sobre un schema sin RLS o sin allowlists será más cara de asegurar retroactivamente que si se hace bien desde el inicio.

## 12\. Orden de implementación sugerido

  1. **Fase 0 — Fundaciones de seguridad (P0):** schema inicial con RLS desde el primer CREATE TABLE, separación de claves públicas/privadas, middleware de auth admin, diseño del bucket privado de uploads.

  2. **Fase 1 — Contenido público estático:** servicios, materiales, medios de impresión, galería (sin lógica sensible).

  3. **Fase 2 — Cotizador + uploads:** el flujo completo descrito en la sección 9, con todos los controles P0/P1 activos desde el primer commit de esta fase (no se agrega "sin seguridad" para luego asegurar).

  4. **Fase 3 — Panel administrativo:** CRUD de servicios/materiales/proyectos/solicitudes, con pruebas de autorización para cada acción.

  5. **Fase 4 — Hardening (P2/P3):** headers, antibot, escaneo de dependencias en CI, verificación post-deploy de HTTPS/HSTS.

## Fuentes consultadas

  * Supabase Docs — Storage Access Control y Row Level Security: [_https://supabase.com/docs/guides/storage/security/access-control_](https://supabase.com/docs/guides/storage/security/access-control) · [_https://supabase.com/docs/guides/database/postgres/row-level-security_](https://supabase.com/docs/guides/database/postgres/row-level-security)

  * Supabase Docs — Serving assets desde Storage (signed URLs): [_https://supabase.com/docs/guides/storage/serving/downloads_](https://supabase.com/docs/guides/storage/serving/downloads)

  * Next.js Docs — Content Security Policy: [_https://nextjs.org/docs/app/guides/content-security-policy_](https://nextjs.org/docs/app/guides/content-security-policy)

  * LogRocket, "Using Next.js security headers to strengthen app security" (actualizado mayo 2026): [_https://blog.logrocket.com/using-next-js-security-headers/_](https://blog.logrocket.com/using-next-js-security-headers/)

  * Medium/Security Start Kit, "The Next.js Security Hardening Checklist" (marzo 2026) — referencia a CVE de RCE en RSC (dic. 2025) y CVE-2026-23864 (DoS): [_https://medium.com/@securestartkit/the-next-js-security-hardening-checklist-12-steps-to-ship-a-secure-app-3cef1317b887_](https://medium.com/@securestartkit/the-next-js-security-hardening-checklist-12-steps-to-ship-a-secure-app-3cef1317b887)

**Nota de veracidad:** las CVEs mencionadas en la sección 2 y en esta lista provienen de una fuente secundaria (blog), no de la base de datos oficial de CVEs (NVD/MITRE). Márcalas como **NO VERIFICADO** hasta confirmar el identificador exacto en [_https://nvd.nist.gov_](https://nvd.nist.gov/) si vas a tomar decisiones de seguridad basadas específicamente en ellas — lo que sí es una recomendación sólida independientemente de esa fuente es mantener Next.js actualizado y con escaneo de dependencias activo (control 20).
