# Entorno de desarrollo y trabajo desde dos equipos

## Punto de partida

El 30 de noviembre de 2026 se inspeccionó el primer equipo. En la carpeta de trabajo solo estaba la [ERS v1.0](../ERS_v1.0.md). Se comprobó que el remoto público de GitHub carecía de referencias y se inicializó Git localmente en `main` con `origin` apuntando a ese remoto. El primer commit y su publicación requieren revisión y autorización explícita. [Repositorio público de HelpDesk](https://github.com/iAlexX-16/HelpDesk)

### Herramientas verificadas

| Herramienta | Versión observada | Resultado de la comprobación |
| --- | --- | --- |
| Windows 11 Pro x64 y PowerShell | 26H2, compilación 26300.9974 y PowerShell 7.6.9 | Metadatos del sistema y sesión de PowerShell. |
| Codex Desktop | 26.1120.6357.0 | Paquete de Windows. La sesión local identifica el motor 0.171.0-alpha.13.2. |
| Git para Windows y Git Credential Manager | 2.54.0.windows.1 y 2.7.3 | `git --version` y `git credential-manager --version`. La lectura del remoto público funciona. La identidad de autoría y la autenticación local de escritura están pendientes. |
| Eclipse Temurin JDK | 21.0.13.1+2 | `java -version`, `javac -version` y `JAVA_HOME` disponible. |
| Apache Maven | 3.9.16 | `mvn -v` usa Java 21. En el sandbox se observó un aviso de acceso denegado con código de salida 0. La comprobación fuera del sandbox terminó con código 0 y sin ese aviso. |
| Node.js, npm y pnpm | 24.19.0, 11.17.0 y 11.25.0 | `node --version`, `npm.cmd --version` y `pnpm --version`. Disponibilidad local, pendiente de fijar el gestor y las versiones que use el proyecto. |
| PostgreSQL | 18.7 | `psql`, `pg_dump`, `pg_restore`, `pg_isready` y `postgres.exe`. El proceso que escucha en el puerto 5432 también se identificó como 18.7. `pg_isready` respondió «accepting connections». La consulta SQL requiere credenciales locales. |
| SpecStory | 2.17.0 | Ejecutable portátil x64 de la publicación oficial, con SHA-256 del ZIP verificado. La configuración de proyecto es válida y se exportó esta sesión por ID. |
| Chrome y Firefox | Chrome 158.0.8127.37 | Versión de Chrome obtenida de su ejecutable. Firefox no se localizó en las rutas habituales. RNF-10 y RNF-11 requieren ambos en la aceptación. |
| WinGet, Docker y Docker Compose | 1.29.380, 29.6.2 y 5.3.1 | WinGet respondió fuera del sandbox. Se verificaron los clientes de Docker y Compose, con el motor Docker sin respuesta desde esta sesión. Son herramientas disponibles, ajenas a los pasos de preparación de esta guía. |

Los parches del inventario describen este equipo. Las versiones y mecanismos que el código requiera se fijarán cuando corresponda y se expresarán en archivos versionables, por ejemplo mediante un wrapper y un fichero de bloqueo.

## Preparar el segundo equipo con Windows 11

1. Instala Git para Windows con Git Credential Manager y Codex Desktop. La guía de Codex documenta el descubrimiento de `AGENTS.md` y el uso del agente nativo de Windows. [Git para Windows](https://gitforwindows.org/) · [Codex Desktop en Windows](https://learn.chatgpt.com/docs/windows/windows-app) · [Instrucciones AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
2. Instala JDK 21 para la arquitectura del equipo y apunta `JAVA_HOME` al directorio del JDK. Asegura que `java` y `javac` en `PATH` sean los del JDK 21. Para replicar el inventario, instala Maven 3.9.16 con su `bin` en `PATH` y la versión observada de Node.js desde su distribución oficial. [Temurin 21](https://adoptium.net/temurin/releases/?version=21&os=windows) · [Instalación de Maven](https://maven.apache.org/install.html) · [Distribución de Maven 3.9.16](https://archive.apache.org/dist/maven/maven-3/3.9.16/binaries/) · [Distribución de Node.js 24.19.0](https://nodejs.org/download/release/v24.19.0/)
3. Instala PostgreSQL **18** y añade su carpeta `bin` al `PATH` del usuario si el instalador no lo hace. Para reproducir la comprobación, usa el servicio local en el puerto 5432 o ajusta solo el puerto de la comprobación a la configuración de ese equipo. Mantén las credenciales locales. [Instalador de PostgreSQL para Windows](https://www.postgresql.org/download/windows/)
4. Tras el primer push autorizado, clona el remoto en una carpeta nueva y abre su raíz en Codex en modo local de Windows. Antes del primer push, un clon del remoto no contiene los archivos de preparación. Configura la autoría Git en cada clon con el nombre elegido por el estudiante y, para el repositorio público, usa su dirección `noreply` de GitHub si desea preservar su correo personal. Git Credential Manager puede gestionar la autenticación por HTTPS. [Remotos de GitHub](https://docs.github.com/en/get-started/git-basics/about-remote-repositories) · [Correo de autoría en GitHub](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)

```powershell
git clone https://github.com/iAlexX-16/HelpDesk.git
Set-Location HelpDesk
git config --local user.name '<nombre de autoría>'
git config --local user.email '<dirección noreply de GitHub>'
git status --short --branch
```

En una ventana nueva de PowerShell, comprueba que se resuelven los ejecutables y que PostgreSQL responde. Si hay varias instalaciones, usa `Get-Command` para identificar la que toma prioridad en `PATH`.

```powershell
git --version
git credential-manager --version
java -version
javac -version
mvn -v
node --version
npm.cmd --version
psql --version
pg_dump --version
pg_restore --version
pg_isready -h localhost -p 5432
```

Instala SpecStory con el bloque siguiente. Antes de la aceptación de la aplicación, comprueba Chrome y Firefox conforme a RNF-10 y RNF-11. [Descarga de Firefox para Windows](https://www.mozilla.org/firefox/windows/)

## SpecStory con Codex de escritorio

### Instalar el ejecutable portátil

Desde la raíz del proyecto, descarga el ZIP oficial de SpecStory 2.17.0 para la arquitectura del equipo, verifica su SHA-256 y extrae el ejecutable en `.tools/`. Esta instalación es local a cada copia y se puede usar sin modificar el `PATH`. El directorio está excluido de Git. Se verificó el bloque equivalente para x64 en el primer equipo. [Instalación de SpecStory en Windows](https://docs.specstory.com/integrations/terminal-coding-agents) · [Publicación v2.17.0](https://github.com/specstoryai/getspecstory/releases/tag/v2.17.0)

```powershell
$specStoryVersion = '2.17.0'
$specStoryArch = [System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture.ToString()
switch ($specStoryArch) {
    'X64' {
        $specStoryAsset = 'SpecStoryCLI_Windows_x86_64.zip'
        $specStorySha256 = '5029141c5f91ad16f2fd5c12ed225444a1cc1d010c9dd0aad751b8079687c128'
    }
    'Arm64' {
        $specStoryAsset = 'SpecStoryCLI_Windows_arm64.zip'
        $specStorySha256 = '6744f3bd0f53fe8276d4bc381d1ebe97a6dab1aee94839d76a6624a214b137ec'
    }
    default { throw "Arquitectura sin ZIP preparado en esta guía ($specStoryArch)." }
}
$specStoryDir = ".\.tools\specstory\$specStoryVersion"
$specStoryExe = Join-Path $specStoryDir 'specstory.exe'
if (-not (Test-Path -LiteralPath $specStoryExe -PathType Leaf)) {
    $specStoryZip = Join-Path $env:TEMP ("helpdesk-specstory-" + [guid]::NewGuid() + ".zip")
    try {
        $specStoryRelease = "https://github.com/specstoryai/getspecstory/releases/download/v$specStoryVersion"
        Invoke-WebRequest -Uri "$specStoryRelease/$specStoryAsset" -OutFile $specStoryZip -ErrorAction Stop
        if ((Get-FileHash -LiteralPath $specStoryZip -Algorithm SHA256).Hash -ine $specStorySha256) {
            throw 'El SHA-256 del ZIP de SpecStory no coincide.'
        }
        New-Item -ItemType Directory -Path $specStoryDir -Force -ErrorAction Stop | Out-Null
        Expand-Archive -LiteralPath $specStoryZip -DestinationPath $specStoryDir -ErrorAction Stop
    } finally {
        if (Test-Path -LiteralPath $specStoryZip) { Remove-Item -LiteralPath $specStoryZip }
    }
}
& $specStoryExe version
```

### Exportar y comprobar cada conversación

1. Usa HelpDesk en Codex Desktop en modo local. En PowerShell, desde la raíz de esa misma copia, localiza la conversación por fecha y título y usa su UUID. El proveedor de SpecStory se denomina `codex` y lee las sesiones nativas. [Integración de SpecStory con Codex](https://docs.specstory.com/integrations/codex-cli) · [Ubicación de transcripciones de Codex](https://learn.chatgpt.com/docs/reference/troubleshooting#feedback-and-logs)
2. Ejecuta `sync` después de la última respuesta que deba quedar registrada, antes de cambiar de equipo o cerrar la tarea. Comprueba que el comando finaliza con código 0 y que el archivo contiene el UUID, los mensajes y el resultado esperado del último turno. Realiza esta comprobación también para intentos fallidos y conversaciones incompletas. La exportación actualiza el Markdown generado para esa sesión. [Referencia de la CLI de SpecStory](https://docs.specstory.com/integrations/terminal-coding-agents/usage)
3. Si la sesión no aparece, comprueba el modo local, la raíz exacta y el equipo donde se creó. Repite `list` desde la copia original. Conserva los registros nativos de Codex hasta comprobar la exportación. Si faltan mensajes o el registro de origen, documenta qué evidencia está disponible.

```powershell
$specStoryExe = '.\.tools\specstory\2.17.0\specstory.exe'
$env:OTEL_SDK_DISABLED = 'true'
& $specStoryExe check codex --no-usage-analytics --no-version-check
& $specStoryExe list codex --no-usage-analytics --no-version-check
$sessionId = '<UUID que devuelve list>'
& $specStoryExe sync codex -s $sessionId --no-cloud-sync --no-usage-analytics --no-version-check --no-telemetry-prompts --no-stats
if ($LASTEXITCODE -ne 0) { throw 'Falló la exportación local de SpecStory.' }
Get-ChildItem -LiteralPath '.specstory/history' -Filter '*.md' -File
```

La [configuración del proyecto](../.specstory/cli/config.toml) usa `.specstory/history/` con nombres en UTC, desactiva la nube, la analítica y la comprobación automática de versiones, y mantiene el filtrado de secretos del exportador. Conserva el registro nativo fuera del repositorio. El filtrado automático complementa la revisión humana del archivo íntegro.

En este equipo `list codex` reconoció la sesión «Define criterios del TFG HelpDesk» y `sync codex -s` generó `2026-11-30_02-29-37Z-files-pasted-by-the.md`. Se comprobaron el UUID y los marcadores de usuario y asistente. Una segunda exportación recuperó mensajes nuevos en el mismo archivo, sin duplicarlo. En el sandbox, el exportador falló al renombrar una caché de su filtro de secretos. Funcionó desde PowerShell fuera del sandbox, con el filtro activo. Las dos pruebas con `watch codex` durante este chat abierto no confirmaron actualizaciones automáticas. El cierre se comprueba con `sync` por UUID. Se requiere repetir la comprobación en el segundo equipo.

## Sincronizar por GitHub

- **Al empezar.** Revisa la rama y los cambios locales. Tras el primer push autorizado, usa `git fetch origin` y vuelve a consultar el estado para ver si hay adelanto o atraso respecto de la rama de seguimiento. Con el árbol preparado para actualizar y solo si va por detrás, integra mediante avance rápido. Si hay divergencia o cambios locales, inspecciona ambos estados y conserva el trabajo antes de integrar. [Documentación de Git merge](https://git-scm.com/docs/git-merge)
- **Antes de cambiar de equipo.** Exporta y comprueba las sesiones locales. Revisa el diff y los historiales candidatos. Tras la aprobación de la tarea y la autorización de commit y push, publica los productos y las copias revisadas correspondientes. En el otro equipo, actualiza desde GitHub antes de asignar otro número de conversación. Los cambios sin commit se conservan en el equipo de origen. Para un traspaso a mitad de tarea, el estudiante puede autorizar expresamente un punto intermedio.
- **Al preparar un nuevo chat.** Revisa los historiales versionados y los chats activos, archivados o pendientes en ambos equipos. Usa el siguiente correlativo del prefijo de la fase confirmado y guarda la correspondencia entre ID semántico, UUID de SpecStory y producto. Esta preparación queda identificada por su sesión y archivo nativo hasta validar los prefijos del plan.

```powershell
git status --short --branch
git fetch origin
git status --short --branch
# Ejecutar si la rama solo está por detrás y la copia está preparada para actualizar.
git merge --ff-only --no-overwrite-ignore '@{upstream}'
```

### Publicar un historial revisado

1. Selecciona una exportación de la sesión completa en `.specstory/history/`. Revisa todos los mensajes, salidas, rutas, nombres, datos personales, credenciales y adjuntos citados. La sesión de preparación conservada en este equipo queda privada hasta completar esa revisión.
2. Mantén el archivo nativo intacto. Crea en la misma carpeta una copia de publicación llamada `<ID>-<UUID>.md`. Si es necesario anonimizar, usa `<ID>-<UUID>-anonimizada.md`, identifica la copia como tal y conserva el original privadamente. Aplica la anonimización solo a la copia.
3. Antes de escribir la copia, actualiza el estado de Git y verifica que el UUID no tiene ya otra copia versionada ni una copia local pendiente con el mismo destino. Si ya existe, conserva el archivo y revisa cualquier actualización de forma explícita. El nombre de publicación es distinto del que genera SpecStory y evita que `sync` escriba sobre el archivo publicado.
4. Git ignora por defecto tanto las exportaciones como las copias aún sin revisar. Tras revisar la copia concreta y con autorización de publicación, añádela por ruta exacta con `git add -f -- '<ruta-de-la-copia>'`. Revisa `git diff --cached --name-only` y el contenido staged antes del commit. Publica una sola copia por UUID. Una vez que se comparte, se consulta como Markdown en el otro equipo y queda como evidencia del TFG.

## PostgreSQL y datos sintéticos

PostgreSQL 18 está disponible localmente. Además de `pg_isready`, cada equipo puede comprobar la conexión real con una consulta de solo lectura. Usa la cuenta local correspondiente y responde al prompt de la contraseña en la terminal.

```powershell
psql -X -W -h localhost -p 5432 -U postgres -d postgres -Atc 'SHOW server_version;'
```

Para reproducir RF-05.a, RNF-12 y CA-24, cada equipo reconstruirá la base a partir de la estructura versionada y de un procedimiento versionado de carga de datos sintéticos. Se registrarán la versión efectiva de PostgreSQL, los pasos de creación, la carga y, para los datos de rendimiento, la semilla y distribución aprobadas en el plan de pruebas. Las dos copias tendrán credenciales locales propias, suministradas al proceso mediante variables de entorno. Los respaldos locales se guardarán en un directorio ignorado, como `backups/`, o fuera del proyecto. Los comandos de inicialización, arranque y pruebas se concretarán junto a los productos correspondientes.

## Organización de archivos

- `ERS_v1.0.md` permanece en su ubicación aprobada. `docs/requisitos/` contiene el registro de revisión.
- `docs/entorno.md` contiene este inventario y el procedimiento de trabajo. `AGENTS.md` y `README.md` se sitúan en la raíz.
- `.specstory/cli/config.toml` contiene únicamente configuración compartida. `.specstory/history/` alberga los Markdown nativos y las copias revisadas. `.tools/` conserva el ejecutable portátil local.
- Se propone incorporar `docs/arquitectura/`, `docs/diseno/` y `docs/pruebas/` cuando las tareas generen productos. Desde T3, el documento de decisiones de cada tarea se ubicará junto a sus productos. `backend/` y `frontend/` se crearán al empezar su implementación.

## Pendientes de validar

- Confirmar la autoría Git y realizar la primera publicación con autorización explícita. Clonar y comprobar la sincronización, las herramientas y una exportación de Codex Desktop en el segundo equipo.
- Verificar la conexión SQL autenticada con credenciales locales. La base de HelpDesk, sus datos sintéticos y la comprobación completa de RNF-12 y CA-24 dependen de los productos de implementación y verificación.
- Recuperar del plan aprobado el reparto de las 297 horas y la lista completa de prefijos. La entrada de preparación identifica `ARQ` en los ejemplos y carece de los dos listados.
- Validar esta preparación, revisar las cuestiones de la [ERS](requisitos/revision-ers-v1.0.md) y aplicar únicamente los cambios de requisitos aprobados antes de iniciar arquitectura.
