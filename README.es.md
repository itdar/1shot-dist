# 1shot

[English](README.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md)


> Permite que un agente LLM inicie sesión en macOS sin ver la contraseña.

## Instalación

```bash
brew install --cask itdar/tap/1shot
```

- Requisitos: Apple Silicon, macOS 14 o posterior
- Descarga directa: descarga el archivo `.dmg` desde [Releases](https://github.com/itdar/1shot-dist/releases/latest). En la app, pulsa **Instalar comando de terminal**.
- Permisos: en Ajustes del Sistema > Privacidad y seguridad > Accesibilidad, activa la terminal (o la app del agente), 1shot y 1shot-cli. Si no funciona, ejecuta `1shot doctor` para ver el estado de los permisos.

## Demostración

Inicio de sesión (usuario y contraseña)

![Inicio de sesión (usuario y contraseña)](docs/demo/login.gif)

Formulario de datos personales (`1shot info auto` en cada campo)

![Formulario de datos personales (`1shot info auto` en cada campo)](docs/demo/form.gif)


1shot escribe el usuario y la contraseña guardados en el campo de inicio de sesión.
El agente solo ejecuta comandos. El agente recibe únicamente `ok` o `fail: <motivo>`.

**Entorno compatible: Mac con Apple Silicon (M1 o posterior), macOS 14 o posterior.** No son compatibles los Mac con Intel, iPhone, iPad ni Windows.

**Idiomas:** inglés (predeterminado), coreano, español, francés, alemán, ruso, japonés. 1shot usa el idioma del sistema.

```mermaid
sequenceDiagram
    participant A as Agente
    participant O as 1shot
    participant K as Llavero
    participant W as Campo de inicio de sesión
    A->>O: 1shot auto pass
    O->>W: Comprueba la app, el dominio y el tipo de campo
    O->>K: Lee la contraseña (Touch ID)
    O->>W: Escribe carácter por carácter
    O-->>A: ok
    Note over A,K: El agente no ve la contraseña
```

## Qué hace

| Función | Descripción |
|---|---|
| 🔑 Escritura de inicio de sesión | Escribe el usuario, la contraseña y el código de verificación en dos pasos (TOTP) |
| 🛡️ Comprobación previa | Escribe solo si coinciden la firma de la app, el dominio de la página web y el tipo de campo |
| ✋ Comprobación durante la escritura | Se detiene de inmediato si el foco pasa a otro campo |
| 📝 Registro de escritura | Guarda cuándo, dónde y quién escribió. Detecta las alteraciones |
| 📇 Datos personales | Guarda y escribe en formularios contactos, perfiles en línea, trabajo, currículo, finanzas, datos por país (por ejemplo, la solicitud de vivienda en Corea) y campos propios |
| 🔄 Sincronización | Sincroniza los Mac con el Llavero de iCloud o con un archivo cifrado |

1shot guarda las contraseñas en el Llavero de macOS. No usa el portapapeles ni argumentos de línea de comandos.

## Empieza en 3 pasos

```mermaid
flowchart LR
    S["① Guardar<br/>Botón 1shot<br/>junto al campo"] --> C["② Conectar<br/>1shot agent claude"] --> U["③ Usar<br/>El agente<br/>ejecuta 1shot auto"]
```

**① Guardar.** Haz clic en un campo de inicio de sesión en el navegador. Junto al campo aparece un botón con una fila por acción: **⇧⌘1 Guardar** y **⇧⌘9 Datos** en un sitio nuevo, **⇧⌘1 Escribir**, **⇧⌘2 Editar** y **⇧⌘9 Datos** en uno guardado. Pulsa **Guardar** y escribe el usuario y la contraseña.
Otras opciones: el atajo ⇧⌘1, `1shot new` en la terminal, o la importación de CSV desde otra app.

Si cambias la contraseña en el sitio, pulsa ⇧⌘2 o haz clic en **Editar** junto al campo de inicio de sesión y escribe la nueva contraseña. Si vuelves a pulsar ⇧⌘1 en el mismo formulario en menos de 90 segundos, 1shot pregunta si falló el inicio de sesión y ofrece cambiar la contraseña. 1shot no lee los valores escritos en la página. Por eso no detecta por sí solo que la contraseña cambió.

**Datos personales.** En un formulario (por ejemplo, una solicitud de empleo), haz clic en un campo y pulsa ⇧⌘1 o ⇧⌘9. En el lugar del botón se abre la lista de datos personales del sitio. El dato que pide el campo está arriba. Haz clic en un dato para escribirlo. En un campo de inicio de sesión, ⇧⌘1 escribe el inicio de sesión. ⇧⌘9 siempre abre la lista. Los cuadros de búsqueda y otros campos que no son de inicio de sesión no muestran el botón de inicio de sesión.

**② Conectar.** Instala en Claude Code el skill y las reglas de permisos.

```bash
1shot agent claude
```

**③ Usar.** El agente hace clic en el campo y ejecuta estos comandos.

```bash
1shot auto         # usuario y contraseña a la vez (se puede empezar en cualquier campo)
1shot auto user    # solo el usuario
1shot auto pass    # solo la contraseña
1shot auto otp     # código de verificación
```

Si el campo ya tiene texto, 1shot lo borra y escribe de nuevo. Si un sitio tiene varias cuentas, consulta la lista con `1shot matches` y elige con `1shot fill <id> login`. El botón junto al campo y el atajo de la app muestran un menú con la lista de usuarios.

En una página de código de 2 pasos, `1shot auto` (y ⇧⌘1) escribe el código si el elemento tiene un código guardado y el campo pide un código.

## Qué puede hacer el agente

| El agente puede | Solo una persona puede (Touch ID o contraseña del Mac) |
|---|---|
| `auto`, `fill`: escribir | `add`, `new`, `rm`: guardar y eliminar elementos |
| `check`: solo comprobar | `import`, `import-logins`: importar |
| `list`: ver los nombres de los elementos | `sync`, `store`: sincronización y ubicación de almacenamiento |
| `info list`, `info auto`, `info fill`, `info get`: escribir y leer datos personales (solo los elementos permitidos) | `info set`, `info rm`: guardar datos personales |

El agente no puede superar Touch ID. Por eso el agente no puede cambiar los ajustes ni enviar la contraseña al exterior.


> [!IMPORTANT]
> El valor predeterminado de un elemento nuevo es **sin autenticación**. Entonces el agente puede escribir esa contraseña sin control humano. Aun así, 1shot solo escribe en la app, el dominio y el campo que coinciden. Para cuentas importantes (banco, correo, trabajo, nube), elija **Touch ID** o **Touch ID o contraseña del Mac** en el elemento. Así una persona aprueba cada escritura.

## Comprobación previa

```mermaid
flowchart TD
    F[1shot auto pass] --> A{¿Coinciden el ID del paquete de la app y la firma?}
    A -- No --> X[fail, no escribe]
    A -- Sí --> D{¿Coincide el dominio de la página web?}
    D -- No --> X
    D -- Sí --> T{¿Es un campo de contraseña?}
    T -- No --> X
    T -- Sí --> P[Touch ID] --> I[Escribe carácter por carácter<br/>Comprueba el foco en cada carácter] --> L[Guarda el registro, ok]
```

Las páginas web solo se permiten en navegadores conocidos (Safari, Chrome, Edge, Firefox, Brave, Arc) y solo con https. Una página en un puerto que no es el predeterminado necesita el puerto en el elemento (por ejemplo `nas.example.com:5001`).

## Sincronización entre dispositivos

Los datos solo están en el Llavero del Mac de cada usuario. 1shot no tiene servidor. Para usarlos en otro Mac, elige uno de estos dos métodos.

| Método | Destino | Funcionamiento |
|---|---|---|
| **Llavero de iCloud (recomendado)** | Mac con el mismo ID de Apple | Apple lo transfiere automáticamente (cifrado de extremo a extremo). Está activado de forma predeterminada. Para desactivarlo, usa Ajustes > Ubicación de almacenamiento. |
| Archivo de almacén cifrado (`1shot sync`) | Si no usas iCloud, o Mac con otro ID de Apple | Coloca un único archivo cifrado en una carpeta o en un repositorio git. Una herramienta de sincronización de carpetas o git se encarga de transferirlo. |

El archivo de almacén cifrado no es una sincronización en tiempo real.

```mermaid
sequenceDiagram
    participant A as Mac A 1shot
    participant F as Carpeta / git
    participant B as Mac B 1shot
    A->>F: Escribe 1shot-vault.age cuando cambia un elemento
    Note over F: Carpeta: iCloud Drive, Dropbox, etc. lo transfieren<br/>git: 1shot hace commit + push
    B->>F: Comprueba la fecha del archivo cada 3 segundos
    B->>F: Con git, hace pull cada 5 minutos
    F-->>B: Si el archivo es más reciente, lo importa automáticamente
```

- 1shot cifra el archivo con la contraseña de sincronización (age, scrypt). La carpeta y el servidor git solo contienen el archivo cifrado.
- La importación solo se hace mientras la app 1shot está en ejecución.
- Si otro Mac cambió el archivo más recientemente, el envío automático se detiene. Primero se importa y después se envía.
- Después de la configuración, el primer envío pide Touch ID y muestra la carpeta. El envío automático empieza después.

Comandos detallados: "Sincronización entre dispositivos" en el [manual de uso](docs/USAGE.md).

## Límites

- 1shot no bloquea por completo un programa malicioso de la misma cuenta de usuario. 1shot es una medida para evitar accidentes.
- Algunas apps no ofrecen información de los campos. En esas apps, usa 1shot con la comprobación del tipo de campo desactivada.
- Todavía no es compatible con Windows.

## Documentos

| Documento | Contenido |
|---|---|
| [Manual de uso](docs/USAGE.md) | Todos los comandos, opciones de elementos, datos personales, sincronización, importación |
| [SECURITY.md](SECURITY.md) | Modelo de amenazas, riesgos restantes, informe de seguridad |
| [Resultados de pruebas](docs/TESTING.md) | Resultados de pruebas por navegador y por app |
| [Registro de cambios](https://github.com/itdar/1shot-dist/releases) | Cambios por versión (GitHub Releases) |
| [Política de privacidad](PRIVACY.md) · [Términos de uso](TERMS.md) · [Lista de licencias](THIRD_PARTY_LICENSES.md) | |

## Apoyo

1shot es gratis. Si 1shot le ahorra tiempo, puede apoyar el desarrollo en [GitHub Sponsors](https://github.com/sponsors/itdar).

## License

Software propietario. Todos los derechos reservados. Las copias de la versión 0.8.5 y anteriores publicadas bajo la licencia MIT conservan esa licencia. Consulta [LICENSE](LICENSE).
