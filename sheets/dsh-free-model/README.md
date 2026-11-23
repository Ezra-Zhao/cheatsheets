# 🚪 Guía rápida: dsh-our-free-model — modelos de frontera sin API key en DeepSeek Harness (ES · PT)

[🇧🇷 Versão em português](README.pt.md)

Una sola página para quien quiere usar modelos de frontera sin pagar cuentas ni registrarse: **dsh-our-free-model** (de Ebony-Vinyl) es un plugin para **DeepSeek Harness (dsh)**. Lo instalas y el selector de modelos muestra DeepSeek V4.1 Flash, Kimi K3 y otros modelos — sin login, sin registro y sin API key. Esta hoja resume tres cosas: cómo se instala (dos pasos), de dónde sale ese acceso «gratis» y cómo auditarlo tú mismo antes de confiar.

**Autor:** Ezra-Zhao · Octubre 2026

Proyecto original: https://github.com/Ebony-Vinyl/dsh-our-free-model (licencia MIT; más de 36.000 estrellas en octubre de 2026) · El harness: DeepSeek Harness (`dsh`), también MIT.

> **Nota de autoría:** guía original de síntesis del autor; no reproduce la documentación del proyecto. Todo lo afirmado aquí se contrastó con el README y el código público del repositorio en octubre de 2026.

> ⚠️ **Honestidad ante todo:** «gratis» significa que hoy dos pasarelas públicas de terceros (OpenCode Zen y Kilo AI) ofrecen un nivel gratuito sin clave. Esas pasarelas no son del autor del plugin ni de esta guía: pueden limitar el uso, empezar a cobrar o desaparecer en cualquier momento. **Nadie te promete que seguirá siendo gratis.** Además, «sin límite» es la expresión del proyecto: no hay un sistema de cuotas del plugin, pero el upstream sí limita por sesión (error 429) y por región (403).

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

---

## 1 · Instalación en dos pasos

> 🚫 **Nunca lo instales desde npm.** El paquete `dsh-our-free-model` que hay en npm lo empaquetó un tercero: trae archivos modificados y no es la compilación revisada del proyecto. El propio repositorio lo advierte. Solo Releases oficiales o el código fuente.

**Paso 1 — Consigue el plugin desde el repositorio oficial.**
Descarga el paquete de la sección *Releases* de https://github.com/Ebony-Vinyl/dsh-our-free-model (o clona el repositorio) y descomprímelo en una carpeta local.

**Paso 2 — Regístralo en dsh y reinicia una vez.**

```bash
dsh plugin --profile web add /ruta/absoluta/dsh-our-free-model
```

`--profile` lleva el nombre del perfil web que uses de verdad. Después abre el selector de modelos del cuadro de entrada: los modelos aparecen en el grupo **Our Free Model** (los que tu región no puede usar van a un grupo aparte, *region-limited*). La intensidad de razonamiento se ajusta en el mismo menú (*Effort*).

Notas rápidas:

- La instalación por línea de comandos solo sirve para perfiles web puros (`dsh web`). Si usas la app de escritorio, instala desde su propio gestor de plugins (Ajustes → Plugins): el perfil de escritorio lo gestiona la app y el comando no puede escribir en él.
- No hay paso de compilación ni dependencias que instalar: el plugin es JavaScript en texto plano.

## 2 · De dónde salen los modelos «gratis»: los canales

| Canal | Qué es | ¿Necesita clave? | Límites conocidos | Privacidad |
|---|---|---|---|---|
| **Carril gratuito (OpenCode Zen)** | Pasarela pública sin clave de OpenCode; es la fuente principal de modelos del selector | No: usa una credencial pública fija, no una tuya | Cuota contabilizada por sesión → 429 si te pasas; 403 según la región; la lista de modelos se refresca desde el upstream | Tus prompts viajan a OpenCode como en cualquier API de modelos |
| **Kilo AI (pool gratuito público)** | Pasarela pública de Kilo AI; el pool gratuito son los modelos marcados `isFree`, incluido `kilo-auto/free` (ruta automática) | No: ni cuenta, ni clave, ni sesión | La oferta y las condiciones las fija Kilo y pueden cambiar | ⚠️ Kilo declara en la ficha de estos modelos que **los prompts pueden quedar registrados y usarse para mejorar su servicio** |
| **EAC (solo escritorio)** | Canal de copago que despliega el mantenedor del repositorio; solo aparece en las apps de escritorio de dsh | Exige login con GitHub **y** haber dado star al repositorio; la credencial va cifrada y sellada | Solo usuarios autorizados; no existe en línea de comandos | El tráfico pasa por la pasarela del mantenedor |

### Extra: comparte estos modelos con tus otras herramientas (puerto local)

El plugin puede abrir un puerto local compatible con OpenAI para que otras herramientas de tu máquina llamen a los mismos modelos:

1. Ajustes → Our Free Model → **Reenvío local**: actívalo, copia la *base URL* y genera tu clave local.
2. El puerto solicitado por defecto es **18899**; si está ocupado, el plugin escucha en el siguiente libre y el panel muestra el puerto real. Escucha **solo en 127.0.0.1** y rechaza cualquier petición sin clave.

```bash
curl http://127.0.0.1:18899/v1/models -H "Authorization: Bearer <tu-clave-local>"
# Endpoints: POST /v1/chat/completions · /v1/responses · /v1/messages (formato Anthropic)
```

Existe además un «acceso LAN» opcional (apagado por defecto) con **otra** clave distinta: actívalo solo en redes de confianza, porque quien tenga esa clave consume tu carril gratuito.

## 3 · Seguridad: audítalo tú mismo antes de confiar

### 3.1 Todo lo que el plugin contacta (según su documentación y su código)

| Uso | Destino | Credencial que viaja |
|---|---|---|
| Inferencia del carril gratuito | `POST opencode.ai/inference/v1/chat/completions` (también `/responses` y `/messages` según el modelo) | `Bearer public` — credencial pública del carril, nunca una tuya |
| Lista de modelos (carril gratuito) | `GET opencode.ai/inference/v1/models` | La misma |
| Inferencia Kilo | `POST api.kilo.ai/api/gateway/chat/completions` | Ninguna |
| Lista de modelos Kilo | `GET api.kilo.ai/api/gateway/models` | Ninguna |
| Avisos y lista de actualización | `feed/*.json` de este repositorio (`raw.githubusercontent.com`; respaldo: `cdn.jsdelivr.net`) | Ninguna |
| Detectar tu región | `api.ipify.org` / `ipinfo.io` / `ipapi.co` (solo leen tu IP pública y tu país) | Ninguna |

Según el proyecto, esa tabla es **todo** su tráfico saliente: sin pools de cuentas y sin intermediarios. El gateway EAC (solo escritorio) es el único destino adicional, y es la pasarela del propio mantenedor.

**¿Y lo que no sale en la tabla?** No está publicado como lista cerrada para los diez «canales de cuentas» opcionales (Cline, Gemini y otros): cada uno habla con el servicio de su proveedor dentro del harness. Método de autoauditoría: el código es JavaScript legible — antes de iniciar sesión en cualquier canal, revisa los destinos en `src/upstream.js` y `src/kilo.js` y busca las URL salientes del canal que vayas a usar.

### 3.2 Lo que el proyecto declara sobre privacidad (síntesis fiel)

- **El plugin es un cliente, no un servicio de modelos:** todas las respuestas las genera y transmite el upstream que elijas.
- **Tus prompts, los resultados de herramientas y las imágenes adjuntas se envían al upstream** como parte normal de la petición — igual que con cualquier API de modelos. Aparte de eso, el plugin afirma no subir nada: el panel de uso, los ajustes y las claves quedan en tu máquina (`DSH_HOME/our-free-model/`).
- **Kilo puede registrar prompts** en su pool gratuito (declaración del propio upstream, citada en la tabla de canales).
- Si pegas claves propias en el «carril agregado» (75 proveedores con tu key), se guardan solo en un `settings.json` local con permisos `0600`; la interfaz nunca las muestra — solo indica si hay clave y una huella tipo `…abcd`.
- **Las actualizaciones dentro de la app van firmadas:** el manifiesto lleva firma Ed25519 verificada contra una clave fijada en el plugin y cada archivo se comprueba por SHA-256; un espejo manipulado solo consigue que la actualización falle.

### 3.3 Lista de autoauditoría (antes de usarlo)

- [ ] ¿Lo instalaste desde los *Releases* oficiales del repositorio (o clonando el código)? **Jamás `npm install dsh-our-free-model`.**
- [ ] ¿Has mirado la tabla 3.1 y aceptas que tus prompts los procesa un upstream de terceros?
- [ ] **Nada sensible por los carriles gratuitos:** ni contraseñas, ni claves, ni datos personales, ni secretos de empresa. Para producción o datos sensibles, tu propia API de pago.
- [ ] ¿Conoces el riesgo reportado por la comunidad? En el *issue* #454 del propio repositorio, varios usuarios cuentan que, tras usar el plugin, OpenCode marcó su IP como «tráfico abusivo» (errores *free tier can only be used from within OpenCode* y *Detect Abuse Traffic*) y **todos los modelos gratuitos de su red local dejaron de funcionar, incluso después de desinstalar el plugin**; un usuario habla de 48 horas bloqueado. No es un comportamiento que el autor documente: es un riesgo reportado por usuarios. Decide si tu red puede asumirlo (el propio mensaje de error sugiere apagar VPN/proxy si aparece).
- [ ] ¿El reenvío local sigue en `127.0.0.1` y con clave? ¿El acceso LAN está apagado o solo en una red de confianza?
- [ ] ¿Tienes claro que «ilimitado» no significa garantizado? El upstream puede limitar por sesión (429), bloquear por región (403) o retirar modelos del selector sin avisar.

---

*Guía independiente sin afiliación con Ebony-Vinyl, DeepSeek, OpenCode ni Kilo AI. Los nombres y marcas pertenecen a sus propietarios. Esta guía se distribuye bajo licencia MIT (ver `LICENSE`); el proyecto original también es MIT.*
