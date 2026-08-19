# Motor de Cotización Inteligente — Arquitectura

Objetivo que planteas: cuando un cliente cuenta qué necesita (formulario web o mensaje de WhatsApp en texto libre), se arma una cotización en segundos o minutos, con tus tarifas reales, con el nombre de tu negocio.

**Principio de diseño no negociable:** el precio final **nunca** lo calcula un modelo de lenguaje (IA). Un LLM puede _interpretar_ lo que pide el cliente, pero el _cálculo_ del precio siempre lo hace tu motor de reglas determinístico, sobre tu tabla de tarifas real. Un LLM puede alucinar un número; una función de precio con tu tabla, no. Esto es una extensión directa del control de seguridad #8 (mass assignment / no confiar en datos calculados fuera del servidor) del documento de arquitectura anterior — aquí aplica también al output de la IA, no solo al input del cliente.

## Arquitectura de dos niveles

```
Cliente escribe/completa formulario
│
▼
┌───────────────────────────────────────────────┐
│ NIVEL 1 — Instantáneo (segundos) │
│ Formulario estructurado del cotizador web │
│ → Motor de tarifas (función server-side) │
│ → Cotización calculada al instante │
└───────────────────────────────────────────────┘
│ (si el cliente escribe en texto libre —
│ WhatsApp, "cuéntanos tu idea", email)
▼
┌───────────────────────────────────────────────┐
│ NIVEL 2 — Asistido por IA (minutos) │
│ Texto libre / foto del proyecto │
│ → Claude API extrae parámetros estructurados │
│ (servicio, material, dimensiones, cantidad)│
│ → Mismo motor de tarifas del Nivel 1 │
│ → Borrador de cotización + alerta al admin │
│ para confirmar/ajustar antes de enviar │
└───────────────────────────────────────────────┘
```

Los dos niveles comparten el **mismo motor de tarifas** — no se duplica lógica de precios en dos lugares.

## 1\. Motor de tarifas (fuente única de verdad)

  * Vive en el servidor (Route Handler / función), nunca en el cliente.

  * Tabla de precios en base de datos (no hardcodeada en código), editable desde el panel admin — así puedes ajustar tarifas sin tocar código ni redeploy.

  * Estructura mínima sugerida:

    * pricing_rules: servicio, material/papel, unidad de cobro (por m², por hoja, por minuto de corte, tarifa fija + variable, etc. — según cómo ya calculaste tus tarifas), precio base, recargos (urgencia, cantidad, tamaño fuera de estándar).

    * Función calcularCotizacion(input validado) → aplica las reglas, nunca recibe un precio ya calculado desde el cliente o desde el LLM.

## 2\. Extracción con IA (Nivel 2 — Claude API)

Cuando el cliente escribe en texto libre ("necesito 20 letras en MDF de unos 15cm, para una fiesta el sábado"), se usa la Claude API con **tool use / structured output** para convertir eso en un JSON con el mismo esquema que espera el motor de tarifas — por ejemplo:

```json
{
  "servicio": "grabado_cnc",
  "material": "PENDIENTE_CONFIRMAR_POR_CLIENTE",
  "dimensiones_aprox": "15cm alto",
  "cantidad": 20,
  "fecha_requerida": "sabado",
  "confianza_extraccion": "media",
  "campos_faltantes": ["material_exacto", "espesor"]
}
```

Reglas clave de este paso:

  * El modelo **solo extrae** , nunca fija precio.

  * Si confianza_extraccion es baja o faltan campos críticos (material, dimensiones, cantidad), el sistema no cotiza automáticamente — genera un mensaje pidiendo el dato faltante, o marca la solicitud para revisión manual. Esto evita cotizar mal por una interpretación ambigua.

  * Rate limiting en este endpoint (igual que en el resto del cotizador — control #12 del documento de seguridad): cada llamada a la API tiene un costo real, y un formulario público sin límite es una superficie de abuso económico, no solo de spam.

## 3\. Generación de la cotización con tu marca

  * Salida como mensaje de WhatsApp con formato de marca (nombre del negocio, logo si se envía como imagen/PDF, desglose claro: servicio, material, cantidad, precio, validez de la cotización) — no como texto plano genérico.

  * Para cotizaciones más formales (empresas, universidades), un PDF simple generado server-side (ej. con una librería de PDF en el mismo backend) con el mismo desglose.

  * Estado en el panel admin: la cotización queda registrada con status='Nuevo' (o 'Cotizado' si Nivel 1 la calculó al instante) desde el primer momento — nunca vive solo en el chat de WhatsApp, para no perder trazabilidad.

## 4\. Por qué "minutos" y no "segundos" en el Nivel 2

La extracción por IA de texto libre no es instantánea de forma confiable si hay ambigüedad — por eso el diseño contempla una confirmación rápida del admin (o del propio cliente, respondiendo "¿es correcto esto que entendimos?") antes de considerar la cotización final. Prometer "segundos" también para texto libre ambiguo sería una promesa que no se puede sostener con precisión — mejor ser honesto en el propio sitio: formulario estructurado = cotización instantánea; mensaje libre = respuesta en minutos.

## 5\. Costo operativo a tener en cuenta

Cada llamada de extracción a la Claude API tiene un costo por token — marginal por cotización individual, pero debe considerarse en el diseño del rate limiting del formulario público para evitar que alguien genere miles de llamadas artificialmente. No tengo tu volumen esperado de cotizaciones/mes, así que el costo mensual real queda **PENDIENTE DE CONFIRMAR** hasta que definas ese volumen.
