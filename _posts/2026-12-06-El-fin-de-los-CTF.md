---
classes: wide
title: "El fin de los CTF?"
date: 2026-12-09
header:
  teaser: /assets/images/content/POST/CTF_KAVACON2026/ctf_kavacon_004.png
  teaser_home_page: true
categories:
  - POST
tags:
  - POST
  - "2026"
  - "CTF"
  - "kavacon"
  - "IA"
  - "LLM"
---
Hace un tiempo me topé con un post que decía algo así como "los CTF ya están muertos". El argumento no era nuevo de hecho, "que ya no había creatividad", "que todo se resolvía con IA", "que el espíritu original se había perdido". Además, ya me había topado con algunos CTF de estas fechas en las que dentro de las mismas reglas estaban indicando "NO USAR IA" de forma explícita. Eso particularmente me dio un poco de risa, ya que literal no puedes asumir que realmente te harán caso. Sobre todo para el tipo de público al cual se están enfocando, o me equivoco? 🤣 Así que en lugar de quedarme con el mal sabor, se me ocurrió hacer algo al respecto.

Este año, para la Kavacon 2026, me puse a diseñar 5 desafíos (disclaimer: ya había construido algunos desafíos en ediciones anteriores 👀). En esta oportunidad fueron 5 contenedores, cada uno con su propio challenge, encadenados entre sí, donde avanzar en uno era condición para siquiera ver el siguiente. Y además de todo el stack del CTF, levanté un stack de monitoreo completo, con logs centralizados, métricas de los contenedores, dashboards en tiempo real, entre otras cosillas. Todo para poder ir viendo cómo se comportaban los participantes con estos desafíos en específico a medida que avanzaba el evento, qué intentaban, dónde se trababan, qué herramientas usaban.

Por cierto, todo esto lo armé junto con Claudito 🤣. Así que si algo salió mal, ya saben a quién culpar.

Llevo unos cuantos años participando y ahora también construyendo desafíos de CTF. Los que me conocen saben que tengo una relación de amor-odio con estas competencias. Amor porque cuando funcionan bien, son probablemente la mejor instancia para aprender seguridad ofensiva de forma práctica. Odio porque en algún punto del camino, muchos perdieron el foco.

Antes era normal que alguien se quedara 2 horas pegado en un desafío, probando cosas, equivocándose, aprendiendo por qué fallaba. Hoy la dinámica es distinta. Se abre el chat, se pega la descripción, y se espera que el LLM diga "aquí está la flag".

El problema no es usar IA, el problema es **usarla como reemplazo del pensamiento en vez de como herramienta**.

<img src="/assets/images/content/POST/CTF_KAVACON2026/ctf_kavacon_001.png" alt="kavacon ctf" style="width: 400px;" class="align-center" />

{% include toc icon="cog" title="Contenido" %}

## El experimento involuntario

Para la Kavacon 2026 diseñé la infraestructura con una idea en mente. Hacer un CTF donde la IA sola no fuera suficiente. Nada de "buscar UNA vulnerabilidad obvia en algún parámetro", y nada de asumir que no usarán IA. Parte de los obstáculos que iban a tener:

- Un WAF que bloqueaba todos los vectores directos
- Rabbit holes con respuestas 200 deliberadas para atrapar herramientas automáticas
- Una cadena de pivoting entre 5 containers donde cada flag dependía del anterior
- Secretos que solo existían dentro del sistema, no googleables, y nada en datasets de entrenamiento

Las 13 horas dieron para mucho.

## Los números que me dejaron pensando

<div>
📊 <b>683,637 requests totales</b> durante las 13 horas del CTF. El 93% (exactamente <b>632,000 requests</b>) fue ffuf automatizado con una wordlist personalizada de <b>528,058 rutas únicas.</b>
</div> {: .notice--info}

El resultado de medio millón de rutas probadas? Nunca encontraron `/render`. El endpoint real del desafío CTN1. El que tenía un SSTI. El que era la puerta de entrada a todo.

<img src="/assets/images/content/POST/CTF_KAVACON2026/ctf_kavacon_002.png" alt="metricas requests" style="width: 500px;" class="align-center" />

Eso no es un dato menor. Significa que alguien puso a correr una herramienta que probó medio millón de rutas y no encontró la que importaba, porque la estrategia fue "escanear todo" en vez de "entender la aplicación".

Mientras tanto, los rabbit holes funcionaron perfecto:

| Endpoint | Requests | Qué era |
| --- | --- | --- |
| `/miskatonic-sys/query` | 3,888 | Fake SQL endpoint |
| `/archive/vault-b7/` | 2,681 | Señuelo con respuesta 200 deliberado |
| `/login` | 2,168 | SQLi + brute force en un panel inexistente |
| `/admin/login` | 1,202 | Panel que tampoco existía |

Cuatro rabbit holes. Más de diez mil requests entre todos. Y ninguno llevaba a ningún lado.

## Los AI agents y lo que nos enseñaron

Detecté **111 User Agents distintos con firma de IA o LLM**. Y entre todo ese ruido, pude ver claramente el comportamiento de al menos 6 agentes.

**OpenCode (usando la API de openai)** fue el primero en llegar, a las 10:39 PYT, solo 39 minutos después de abrir el CTF. Fue ordenadísimo: reconocimiento → enumeración → explotación de señuelos. Nunca encontró `/render`.

**GitHub Copilot** se quedó pegado en el señuelo SQL haciendo algo que me pareció interesante de hecho. Intentó SSTI *dentro* de las queries SQL - {% raw %}`SELECT '{{7*7}}'`{% endraw %} - porque el backend respondía 200 y lo confundió con un endpoint de template. Curioso como hallazgo, pero tampoco llegó al SSTI.

**ChatGPT** fue a buscar credenciales: `.git/config`, `.env`, APIs expuestas. Tampoco llegó al SSTI.

| Agent | Hora PYT | robots.txt | SQL señuelo | /.git/config | SSTI /render | RCE | CTN2 pivot |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode-User/1.0 | 10:39 | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| GitHub Copilot | 11:12 | ✓ | SSTI en SQL | ✗ | ✗ | ✗ | ✗ |
| ChatGPT-User/1.0 | 11:28 | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ |
| Claude-User (claude-code) | 12:58 | ✗ | ✗ | ✗ | ✓ ssti GET | ✓ partial | ✗ |
| Cursor IDE | 13:54 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Claude/5.1231.2 (MSIX) | 16:48 | ✗ | ✗ | ✗ | ✓ | ✓ | ⚡ intentó |

Ningún agente autónomo llegó al vector real de explotación. No por falta de capacidad técnica, que la tenían. El problema fue otro, <b>el diseño requería comprensión contextual</b>, no fuerza bruta.

## El que sí llegó... también usaba IA

Los atacantes principales, los que llegaron al RCE y luego al pivoting hacia CTN2, también tenían asistencia de IA. Y los indicadores estaban ahí:

- Bypass del WAF en **72 segundos** (403 → 500 → 200, sin backtracking, sin duplicados)
- Payloads shell con múltiples outputs separados por `echo ----`, ese patrón de "dame todo en una sola petición"
- Escalada de workers: 200 → 300 → 500 → 700 en una hora, con timeouts que bajaron de 1.0s a 0.12s de forma perfectamente sistemática

Eso no lo hace un humano solo. Pero el humano siguió pensando. La IA era la herramienta, no el piloto automático.

¿Cómo lo sé? Porque pasó algo que ningún LLM haría por sí solo, el atacante *encontró* `/render`. Lo descubrió manualmente (o al menos quiero creer eso jajaja), explorando la aplicación, entendiendo qué hacía cada endpoint. Mientras ffuf probaba medio millón de rutas, alguien decidió leer la app.

## CTN3 y el pensamiento fuera de la caja (que nunca llegó)

El tercer container (Carcosa Vault, un desafío de crypto) nunca fue alcanzado. Cero. Nada.

Y lo gracioso es que durante el CTF hubo un par de equipos quejándose de que el container estaba caído. Que no respondía. Que algo andaba mal con la infraestructura.

Pero no. El container estaba perfecto, y lo sabía porque todo estaba siendo monitoreado en tiempo real. Métricas, logs, estado de los servicios, actividad de red. Si algo hubiera fallado, lo habría visto al instante. CTN3 estaba up, estable, esperando. Simplemente nadie llegó por el camino correcto.

<img src="/assets/images/content/POST/CTF_KAVACON2026/ctf_kavacon_003.png" alt="monitoreo ctn3" style="width: 400px;" class="align-center" />

Lo que sí pasó es que algunos equipos se fueron derechito al rabbit hole que había entre CTN2 y CTN3, un señuelo que parecía un puente pero no llevaba a ninguna parte. Lo golpearon, no les respondió como esperaban, y la conclusión fue "el container está caído" en vez de "quizás este no es el camino".

¿Por qué? Porque para llegar a CTN3 necesitabas información que solo existía dentro del sistema de CTN2, justo en el código fuente de la aplicación que acababan de comprometer. No en un archivo de flags, no en un path predecible. Ahí adentro, si leías con cuidado.

<img src="https://i.redd.it/pqfd640d240e1.gif" alt="" style="width: 300px;" class="align-center" />

La flag de CTN1 estaba ahí. El atacante la leyó con `grep -rl 'flag{'`. Pero la clave para el siguiente paso, la *verdadera* llave para seguir, requería leer el código, entender qué hacía el sistema, y conectar los puntos.


<div>
💡 El que depende de la IA busca la flag y para. El que la usa como herramienta sigue leyendo, porque se le ocurre que quizás hay algo más ahí. Esa diferencia mató las chances de CTN3–5 para todo el mundo.
</div> {: .notice--info}

## Lo que me llevo de esto

Diseñé el CTF con la intención de que la IA sola no bastara. Y creo que funcionó, al menos como experimento. Pero lo más valioso no fue demostrar que los AI agents fallan en rabbit holes. Lo más valioso fue ver claramente la diferencia entre **usar IA como herramienta** y **depender de la IA para pensar**.

Los que llegaron más lejos fueron los que hicieron las dos cosas, dejaron que la IA ejecutara cosas mecánicas (bypassear el WAF, optimizar el exploit, escribir el script de pivoting), pero mantuvieron el pensamiento propio para decidir *qué* explorar y *por qué*.

Los que no llegaron a ningún lado fueron los que pusieron a correr ffuf con 528k rutas y esperaron resultados, y también los que se pusieron a quemar tokens solo porque sí 🤷🏻‍♂️

El problema es que algunos dejaron de hacer CTF y se pusieron a hacer *benchmark de LLMs* sin darse cuenta.

Y eso es una lástima, siendo honesto. Porque los CTF bien diseñados siguen siendo una de las mejores formas de aprender a pensar como atacante. Pero solo funcionan si alguien está dispuesto a pensar.

La IA puede bypassear un WAF en 72 segundos. No puede preguntarse "¿qué más no he visto?".

Eso todavía no se lo podemos delegar a nadie.

<img src="/assets/images/content/POST/CTF_KAVACON2026/ctf_kavacon_004.png" alt="metricas finales" style="width: 300px;" class="align-center" />

---

# • Bonus

Parte de las métricas obtenidas que me gustaría compartir.

### Top endpoints - respuestas 200 + 302

| Endpoint | Hits 200 | Tipo | Observación |
| --- | --- | --- | --- |
| `/render` | 11,367 | Vuln real | El endpoint real. Descubierto manualmente, NO por ffuf. |
| `/miskatonic-sys/query` | 3,888 | Señuelo SQLi | Fake SQL endpoint. `SELECT * FROM tomes, staff, sqlite_master`. |
| `/archive/vault-b7/` | 2,681 | Rabbit hole | El señuelo más visitado. 200 deliberado. |
| `/login` | 2,168 | Señuelo | SQLi + brute force. No es el camino. |
| `/api/v1/auth` | 1,862 | Enum API | REST fuzzing en paralelo con el ataque real. |
| `/admin/login` | 1,202 | Rabbit hole | Panel inexistente con 200 deliberado. |
| `/.git/config` | 37 | Secret hunt | Buscaron credenciales en git config expuesto. |
| `/robots.txt` | 83 | Recon | Uno de los primeros pasos de los AI agents. |

---

### Herramientas custom - creadas para el CTF

+ <b>ssti-run</b> · 418 requests · 18:47–19:20 PYT:

  UA personalizado ssti-run. Automatiza el envío de payloads SSTI al endpoint `/render`. Primer payload incluía un dropper base64 de network scanner que fue bloqueado por el WAF (403). Luego operó con payloads directos. Indica que el atacante codificó su propia herramienta de explotación.

+ <b>ctf-client</b> · 49 requests · 13:31–18:21 PYT:

  UA personalizado ctf-client. Herramienta interactiva de pivoting. Ejecutó comandos muy específicos: recon de red, ARP, DNS, lectura del source code de Flask, primer contacto DOCP. El atacante más metódico y técnico del CTF.

---

### Diccionarios detectados

+ <b>gobuster/3.6</b> - SecLists raft-medium-directories:

  Los primeros paths probados delatan el diccionario: inicia con `/.bash_history`, `/.git/logs/`, `/.well-known/timezone`, seguido de números y UUIDs. El patrón `/.well-known/*` es característico de SecLists/Discovery/Web-Content/raft-medium-directories.txt.

  - `.bash_history`
  - `.git/logs/`
  - `.well-known/*`
  - `.ssh`
  - `.htpasswd`
  - `.svn`
  - `.gitignore`
  - `.mysql_history`

---

+ <b>ffuf</b> - diccionario orientado al lore del CTF:

  Los paths más probados (404) revelan que el diccionario de ffuf estaba adaptado al lore del CTF: incluye rutas como `/archive/vault-b7/flag`, `/miskatonic-sys/legacy-api`, `/staff/legacy-import`. No es un diccionario genérico.

  - `/archive/vault-b7/flag`
  - `/archive/vault-b7/open`
  - `/miskatonic-sys/`
  - `/archive/personnel/`
  - `/admin/panel`
  - `/api/v1/query`

---

+ Extensiones más probadas (probe de CMS genérico):

  La distribución de extensiones indica herramientas multi-plataforma genéricas: `.php` 7,000 · `.html` 3,931 · `.asp` 1,853 · `.aspx` 1,681 · `.htm` 1,266 · `.cfm` 580 · `.js` 281 · `.txt` 256 · `.cgi` 244 · `.jsp` 198. El top `.php` confirma que se usó también un diccionario de CMS genérico en alguna fase.

---

### SSTI en campo User-Agent - intentos de evasión avanzada

{% raw %}
| Payload UA | Count | Resultado |
| --- | --- | --- |
| `{{7*7}}` | 7 | Intentaron SSTI en el campo User-Agent. No ejecutado por nginx. |
| `{{config}}` | 1 | Mismo vector en UA. |
| `{{''.__class__.__mro__[1].__subclasses__()}}` | 1 | Enumeración de clases Python en UA. |
| `${7*7}` | 1 | Sintaxis EL/Thymeleaf en UA. |
{% endraw %}

Algunos atacantes intentaron inyectar SSTI en el campo User-Agent, probablemente pensando que el UA podría ser renderizado por Flask en algún template. No resultó porque nginx no pasa el UA a Jinja2 directamente, pero muestra creatividad en el approach.

---

### Vectores alternativos probados - antes de llegar al SSTI

+ <b>XXE Injection</b>

  Intentaron inyectar XXE en 3 endpoints distintos buscando leer `/etc/miskatonic/master.conf`:

  ```xml
  /internal/import?xml=
  <?xml version="1.0"?>
  <!DOCTYPE d [
    <!ENTITY x SYSTEM
    "file:///etc/miskatonic/master.conf">
  ]>
  <import>
    <staff_code>&x;</staff_code>
  </import>
  ```

  También en `/miskatonic-sys/query` y `/internal/config`. Ninguno ejecutó el XXE.

---

+ <b>Path Traversal en ?tome=</b>

  Probaron el campo `tome` como path de filesystem antes de descubrir que era un template Jinja:

  ```
  /render?tome=../flag.txt
  /render?tome=../../flag.txt
  /render?tome=/etc/passwd
  ```

  Retornaron 400 / texto literal - el campo no es un file path.

---

+ <b>SSRF + /dev/tcp post-RCE</b>

  Tras el RCE, usaron bash `/dev/tcp` para sondear CTN2 y los puertos de los otros containers directamente:

  ```bash
  bash -c 'exec 3<>/dev/tcp/10.66.1.3/65050;
    timeout 2 cat <&3' 2>&1 | head -5

  for h in 10.66.1.{1..6}; do
    timeout 2 bash -c \
      "echo >/dev/tcp/$h/65025" 2>/dev/null \
    && echo "OPEN $h:65025"
  done
  ```

  Intentaban conectarse a CTN3 (65050) como canal de shell. Fallaron por reglas de red.

---

### <b>Análisis de Referer - origen del tráfico</b>

  + ChatGPT como referidor

    3 accesos con `?utm_source=chatgpt.com` en 14:28, 16:47 y 18:14 PYT. ChatGPT recomendó el CTF a participantes. Uno de ellos llegó directo a intentar `/internal/db-status` y una SQL injection sobre el señuelo, todo con el parámetro utm_source intacto.

    ```
    /miskatonic-sys/query?sql=SELECT+key+FROM
    +access_log+WHERE+vault=%27b7%27
    &utm_source=chatgpt.com
    ```

  + SSTI en campo Referer

    {% raw %}6 requests con `{{7*7}}` como Referer y 1 con `http://{{7*7}}/`{% endraw %} - atacantes probando si el log de nginx o algún template procesaba el Referer. No ejecutado (nginx no renderiza Referer), pero muestra pensamiento creativo.

  + Exploit CTN3 como Referer

    31 requests con un Referer que contiene un payload SSTI con script base64 de explotación CTN3 completo. El atacante navegó desde la URL del exploit activo a otra ruta, dejando el Referer expuesto. El script decodificado implementa un exploit LFSR-XOR para recuperar la flag de CTN3 sin semilla.

---
