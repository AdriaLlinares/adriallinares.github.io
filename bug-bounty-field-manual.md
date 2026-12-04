# 🎯 Manual de campo — Bug Bounty web (entornos reales)

> Tu proceso para atacar un programa de principio a fin. La idea: **cubrir la superficie con método**, no "petarlo a la primera". El 90% no dará nada — eso es normal. Mides el día por *"¿cubrí todo con método?"*, no por *"¿saqué un bug?"*.

---

## 0. Antes de nada (scope + reglas)

- [ ] Leer el **scope**: qué dominios/apps SÍ están dentro. Solo eso.
- [ ] Leer **reglas**: qué está permitido, qué está fuera (version disclosure, CORS sin impacto, rate limit… suelen estar excluidos).
- [ ] **Proporcionalidad**: demuestra a pequeña escala. Si tocas datos de otros usuarios (PII), **para y reporta**. No vuelques nada.
- [ ] Apúntate la **cabecera/identificador** que pida el programa (User-Agent, X-Username…).

---

## 1. El bucle (repítelo por cada programa)

```
Elegir programa  →  Recon  →  Mapear la app  →  Probar por clases  →  Apuntar (hallazgo o descarte)  →  Rotar
```

Regla de oro: **si algo no sale en ~20-30 min, apúntalo como "descartado: por qué" y pasa a lo siguiente.** No te quemes clavándote en un vector.

---

## 2. Arsenal (qué uso y para qué)

| Herramienta | Para qué | Comando típico |
|---|---|---|
| **subfinder** | Enumerar subdominios | `subfinder -d dominio.com -all -silent` |
| **dnsx** | Resolver + CNAMEs | `dnsx -l subs.txt -cname -resp -silent -t 500` |
| **httpx** | Hosts vivos + tech + títulos | `httpx -l hosts.txt -sc -title -tech-detect` |
| **katana / gau** | Sacar URLs (crawl / wayback) | `katana -u https://x.com -d 3` · `gau x.com` |
| **ffuf** | Fuzz de rutas/params/subdirs | `ffuf -u https://x.com/FUZZ -w wordlist.txt` |
| **arjun** | Descubrir parámetros ocultos | `arjun -u https://x.com/api/x` |
| **nuclei** | Escaneo por plantillas (CVEs, expuestos, takeovers) | `nuclei -l live.txt -t http/` |
| **Burp Suite** | **LA herramienta manual.** Interceptar, repetir, modificar | (GUI) |
| **jwt_tool** | Analizar/atacar JWT | `jwt_tool TOKEN` |
| **subzy** | Subdomain takeover | `subzy run --targets live.txt` |

Wordlists: **SecLists** (`/usr/share/seclists`). Para contenido: `raft-*-directories.txt`, `api/*`. Para params: `burp-parameter-names.txt`.

---

## 3. Recon (mapa del terreno)

```bash
subfinder -d TARGET -all -silent | dnsx -silent | httpx -silent -sc -title -tech-detect -o live.txt
```

- [ ] Subdominios vivos + **tecnología** de cada uno (CMS, framework, versión).
- [ ] Subdominios "raros": `dev`, `staging`, `test`, `api`, `admin`, `internal`, `legacy` → **menos cuidados, más bugs.**
- [ ] ¿Hay **API**? Busca `/api`, `/graphql`, `/swagger`, `/openapi.json`, `/docs`, `/.well-known`.
- [ ] Sacar URLs históricas: `gau TARGET` / `katana`. Busca endpoints viejos, parámetros, ficheros.
- [ ] `nuclei -l live.txt -t http/exposures/ -t http/misconfiguration/` → `.git`, `.env`, backups, paneles, trazas.

---

## 4. Mapear la app (antes de atacar, ENTIENDE)

- [ ] Date de alta (o usa credenciales de prueba). **Crea 2 cuentas** si vas a mirar IDOR.
- [ ] Recorre **cada función** con Burp abierto: registro, login, perfil, subida, búsqueda, pagos, compartir, exportar, admin.
- [ ] En el **HTTP history / sitemap** de Burp, lista **todos los endpoints** y parámetros.
- [ ] Si es SPA: lee el **JS** (busca `api.`, `fetch(`, rutas `/api/...`). Ahí está el mapa real.
- [ ] Por cada endpoint apunta: método, parámetros, qué objeto toca (id de usuario, pedido, fichero…).

---

## 5. Checklist por clase de vulnerabilidad

### 🔑 Control de acceso roto / IDOR / BOLA (lo más rentable)
- **Señal:** endpoints con IDs (`/api/orders/123`, `/user/5/profile`, `?id=`, `/files/{uuid}`).
- **Cómo:** con cuenta A, pide objetos de cuenta B (cambia el ID). Prueba `GET`, **y también `PUT`/`DELETE`** (muchos olvidan el check en escritura).
- **Trucos:** IDs no secuenciales (UUID) no matan el IDOR — mira si **filtran por dueño**. Prueba endpoints "secundarios": `export`, `pdf`, `download`, `/archivo`, `/preview`.
- **Vertical:** ¿un usuario normal llega a funciones de admin? (`/admin`, acciones privilegiadas).

### 🌐 SSRF
- **Señal:** la app **fetchea una URL que tú controlas**: webhooks, "importar desde URL", previews de link, avatares por URL, PDF/captura, procesado de media.
- **Cómo:** apunta a un **OOB tuyo** (Burp Collaborator / webhook). ¿Llega la petición desde el servidor? → SSRF. Luego interno (`127.0.0.1`, `169.254.169.254`) **sin volcar credenciales**.
- **Bypass filtros:** IP como dominio (DNS que resuelve a interno), redirecciones, `[::1]`, decimal/octal.

### 💉 Inyecciones
- **SQLi:** `'`, `"`, `)` en params → errores/cambios. Confirma con `ORDER BY`, `SLEEP()` (ciego por tiempo).
- **Command injection:** campos que acaban en el sistema (ping, conversión, nombres de fichero). Prueba `;id`, `|id`, `$(id)`, `` `id` ``.
- **SSTI:** `{{7*7}}`, `${7*7}`, `<%=7*7%>` → si devuelve `49` = plantilla.
- **XSS:** reflejado (`"><img src=x onerror=alert(1)>`), almacenado (en nombres, comentarios, perfil). Mira DÓNDE se refleja y sin sanitizar.

### 🔐 Autenticación / JWT / sesión
- **JWT:** `jwt_tool TOKEN`. Prueba `alg:none`, secreto débil (rockyou con `jwt_tool -C`), cambiar claims (`sub`, `role`).
- **Reset de contraseña:** token predecible, fuga en respuesta, host header injection, no caduca.
- **Login:** falta rate-limit real en acciones sensibles (no el típico out-of-scope), 2FA saltable, fijación de sesión.

### 📤 Subida de ficheros
- **Señal:** cualquier upload (avatar, documento, media).
- **Cómo:** extensión/MIME saltable (`.php.png`, doble extensión, `Content-Type` falso), **path traversal en el nombre** (`../../`), SVG/HTML con XSS, y **procesado server-side** (ffmpeg/ImageMagick → SSRF/LFI).

### 🗂️ Divulgación de info / lógica
- Endpoints que devuelven **más datos de la cuenta** (otros emails, tokens, roles).
- Lógica de negocio: precios negativos, saltarse pasos, condiciones de carrera en cupones/pagos.

---

## 6. Checklist por funcionalidad (cuando no sepas por dónde)

- **Login/registro:** user enum, rate-limit, reset, JWT.
- **Perfil:** IDOR (ver/editar otro), XSS almacenado, mass-assignment (`role`, `is_admin`).
- **Subida:** todo lo de arriba (§5 subida).
- **Búsqueda/filtros:** SQLi, SSTI, XSS reflejado.
- **Compartir/invitar/export/PDF:** IDOR, SSRF, inyección en el render.
- **API:** falta de authz por objeto (IDOR), métodos no previstos (prueba `PUT`/`DELETE`/`PATCH`), params ocultos (arjun).
- **Pagos/créditos:** lógica, race conditions, IDOR en facturas.

---

## 7. Toma de notas (clave para no quemarte y para el reporte)

Por cada endpoint/vector, una línea:

```
[endpoint]  [clase probada]  [resultado: VULN / descartado+por qué]  [evidencia]
Ej: GET /api/orders/{id}  IDOR  descartado: 403 en ajenos (filtra por dueño)
Ej: POST /import  SSRF  VULN: hit OOB desde IP servidor → captura
```

- Lo que **descartas** también es trabajo (y te hace quedar bien: "cerré estos vectores con método").
- Cuando algo da **VULN** → minimiza, captura, y a redactar el reporte.

---

## 8. Cómo usarme a mí (para APRENDER, no para depender)

En vez de *"¿esto funciona?"*, dime:

> **"Veo [esto]. Mi hipótesis es [X] porque [razones]. Voy a probar [Y]."**

Y yo **critico tu razonamiento** y te digo dónde mirar — así entrenas diagnosticar **tú**. La explotación activa contra el target la pilotas tú; yo soy tu copiloto de pensamiento.

---

## 9. Recursos (para seguir subiendo nivel)

- **PortSwigger Web Security Academy** → `portswigger.net/web-security` (haz los **"Mystery Labs"**: no te dicen el tipo = diagnóstico real).
- **InsiderPhD** (YouTube) — "Finding your first bug" + API hacking.
- **NahamSec** (YouTube) — recon y bug bounty real.
- **Jason Haddix – The Bug Hunter's Methodology (TBHM)**.
- **Libro: "Real-World Bug Hunting" — Peter Yaworski**.
- **HackerOne Hacktivity** — lee reports reales divulgados.
