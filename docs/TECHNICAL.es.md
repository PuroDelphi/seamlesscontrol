# Guía técnica de SeamlessControl

[Guía de usuario](../README.es.md) · [English](TECHNICAL.md) · [Resultados de pruebas físicas](TEST-RESULTS.es.md) · [Registro detallado](FEASIBILITY.md) · [Plan de pruebas](TESTING.md) · [Protocolo local](IPC.md)

La [guía ilustrada del panel](USER-GUIDE.es.md) cubre la conexión y recuperación habituales desde la interfaz.

En Omarchy, `plugin/SafeTextField.qml` mantiene la entrada nativa `TextInput` de Qt en solo lectura incluso mientras la persona escribe. En Qt 6.12, el manejador `canPaste` que responde a cambios del portapapeles retorna antes de leer `QClipboard::mimeData()` para un campo de solo lectura. Ctrl+V inicia expresamente `packaging/read-ui-clipboard.py`: lee como máximo 4 KiB de texto UTF-8 desde `wl-paste`, con plazo de dos segundos y límite de 256 MiB para el espacio de direcciones del proceso hijo. Los bytes de la selección ajena no se transmiten sin límite a la shell. Python 3 forma parte del entorno Omarchy; la escritura directa y el selector de archivos del portal no dependen de este auxiliar.

La [guía Windows](WINDOWS.es.md) explica el uso de la aplicación de bandeja. En Windows x64, `seamlesscontrol.exe` es una interfaz Wry/WebView2 y Tao sobre `seamlesscontrold.exe`; ambos ejecutables deben quedar juntos. La app inicia el control como proceso hijo oculto: en el primer inicio recibe, y después restaura el último modo guardado (recibir, conectar o detenido). Cerrar la ventana la deja en la bandeja; salir desde la bandeja termina sus procesos.

El receptor anuncia `_seamlesscontrol._tcp.local.` con la versión del protocolo y la huella pública mediante `mdns-sd`, mientras la app busca ese servicio. El descubrimiento solo proporciona una dirección: siguen siendo obligatorios la fijación de la clave Noise XX y la aprobación del código de seis cifras.

El buscador de Windows conserva hasta 64 equipos cercanos y publica una lista modificada como máximo dos veces por segundo. Una modificación local del código fuente fijado de `mdns-sd` 0.21.5 limita su caché interna a 1.024 unidades de almacenamiento y los TTL de registros recibidos a 120 segundos; véase [`agent/vendor/mdns-sd/SEAMLESSCONTROL-PATCH.md`](../agent/vendor/mdns-sd/SEAMLESSCONTROL-PATCH.md). Así los anuncios no autenticados de la LAN no se acumulan indefinidamente dentro de la dependencia antes de llegar a la interfaz. El descubrimiento sigue sin conceder confianza hasta aprobar el emparejamiento normal.

La biblioteca agrupa los temporizadores de renovación en intervalos de 50 ms, procesa como máximo 32 datagramas por socket antes de limpiar registros vencidos y vuelve a revisar los sockets con paquetes pendientes sin depender de otro aviso del sondeo. Limita a 128 las respuestas aplazadas y limpia los registros huérfanos y el seguimiento de servicios eliminados.

Un receptor Windows activo comprueba cada 50 ms, mediante un vigilante independiente, que siguen vigentes la identidad fijada y los permisos Control/Texto. Los errores al leer la confianza cierran la sesión; revocar o cambiar la identidad cierra el socket aunque no lleguen eventos. El receptor libera teclas y botones retenidos antes de salir. Windows como origen verifica el mismo estado en su bucle de captura. El comando `revoke` espera a que desaparezca el comprobante de sesión activa y muestra error si un receptor antiguo no se cierra.

La transferencia portable verifica la clave fijada, la marca de revocación, el comprobante de control activo y el permiso Archivos antes de aceptar una oferta y entre las partes. Repite la comprobación antes de publicar el archivo completo. Un comprobante que aún exista no autoriza una identidad revocada.

El receptor de archivos de un solo envío también cierra cada socket nuevo si no terminan la autenticación Noise y el saludo cifrado del protocolo de archivos en diez segundos en total. Se mantiene el plazo de cinco segundos por lectura, pero una secuencia de fragmentos no autenticados no puede reiniciar el plazo total. Este se cancela antes de esperar la aprobación humana de una oferta verificada. La misma ruta se usa en Omarchy y Windows.

Los botones de firewall elevan el agente para agregar reglas TCP entrantes de control, envío manual y archivos copiados, y una regla UDP `5353` para mDNS. Se limitan al perfil Privado y LocalSubnet. La interfaz informa que solicitó autorización; el comando elevado informa si la regla se aplicó.

El CI Windows compila la GUI con entorno C estático. El workflow del release compila el commit etiquetado y adjunta un ZIP con ambos ejecutables y un SHA-256 del ZIP como asset contiguo. El hijo oculto usa una ventana invisible como propietario del portapapeles, sin depender de una consola visible.

El receptor de control Windows admite un máximo de ocho conexiones TCP simultáneas y cierra las sobrantes antes de crear otro hilo. Inicia un plazo absoluto de diez segundos en cuanto el socket ocupa un cupo. La espera de E/S por lectura sigue existiendo, pero una secuencia de bytes no puede prolongar el plazo total. Este se cancela únicamente al terminar Noise, antes de que una persona compare el código; el control autenticado usa después sus plazos normales.

El receptor de control Omarchy también admite como máximo ocho conexiones TCP simultáneas. Un plazo absoluto de diez segundos empieza al reservar un cupo y cierra la conexión si no terminó el prefacio opcional de emparejamiento o el intercambio Noise; enviar fragmentos no puede prolongar indefinidamente un tiempo de espera por lectura. Al terminar Noise, se cancela el vigilante y se restablece el plazo largo para la aprobación humana del código de seis cifras. No cambian el protocolo autenticado ni la confianza guardada.

Esta guía reúne la operación manual, los paquetes, la seguridad y los límites actuales. Las direcciones siguientes son **ejemplos ficticios**: origen `192.168.50.10`, receptor `192.168.50.20`, LAN `192.168.50.0/24`, interfaz `wlan0`.

## Paquetes y actualizaciones

`omarchy plugin add https://github.com/PuroDelphi/seamlesscontrol.git --enable` instala el widget. Omarchy no ejecuta hooks de instalación del repositorio. El botón **Instalar agente** abre una terminal de Omarchy y ejecuta `packaging/install-agent.sh`. Instala los paquetes ausentes `rust`, `avahi` y `wl-clipboard` con `omarchy pkg add`, compila el binario release y lo instala en `~/.local/bin`. Registra solo los paquetes que instaló en `~/.local/state/seamlesscontrol/installed-packages`. Avahi se activa cuando hace falta para el descubrimiento mDNS. Las cuatro unidades de usuario se instalan, pero quedan deshabilitadas. Los archivos de servicio existentes se conservan si difieren de los incluidos en el plugin.

Durante la instalación y las actualizaciones, Cargo guarda los archivos de compilación en `$XDG_CACHE_HOME/seamlesscontrol/target` (por defecto, `~/.cache/seamlesscontrol/target`). Así quedan fuera del directorio que Omarchy vigila para detectar cambios en los plugins. Puedes borrar esta caché entre compilaciones para liberar espacio. Cargo la volverá a crear en la siguiente compilación.

Alternativa desde terminal:

```bash
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/install-agent.sh
```

Para actualizar el widget en **cada** equipo, ejecuta `omarchy plugin update seamlesscontrol.control --yes` y después `omarchy restart shell` para cargar el QML nuevo. Si cambió el agente, detén cualquier sesión activa, pulsa **Actualizar agente** en el panel (o usa el comando de terminal) y reinicia el agente en ambos extremos. Un proceso en marcha conserva la revisión anterior hasta reiniciarlo. Las claves y el mapa se conservan.

**Retirar agente** ejecuta `uninstall-agent.sh --remove-deps` en una terminal de Omarchy. Detiene y retira los archivos de servicio del plugin sin modificaciones, conserva los modificados, elimina el binario y retira solo los paquetes registrados como instalados por este plugin. Pacman rechazará la retirada de paquetes requeridos por otros. Los paquetes que ya estaban presentes no se registran. La desinstalación CLI predeterminada, sin `--remove-deps`, conserva los paquetes. Ninguna ruta borra `~/.config/seamlesscontrol/` (identidad, pares, mapa). Retira una regla de firewall por separado antes de `omarchy plugin remove seamlesscontrol.control`.

## Conexión manual

En el **receptor**, ejecuta estos comandos en terminales separadas: la escucha se mantiene en primer plano.

```bash
seamlesscontrold serve-auto 47832
```

```bash
seamlesscontrold local-address 47832
```

En el **origen**, descubre el receptor y empareja usando su dirección real:

```bash
seamlesscontrold discover
seamlesscontrold pair 192.168.50.20:47832
```

`serve-auto` selecciona una IPv4 según la ruta mDNS y anuncia `_seamlesscontrol._tcp` mediante Avahi. La búsqueda necesita multicast mDNS; si está bloqueado, puedes conservar `serve-auto` y escribir su dirección manualmente, o usar `serve 192.168.50.20:47832` para una dirección fija. No lances ambos receptores a la vez.

El emparejamiento permanece abierto hasta recibir las dos aprobaciones. Compara el código de seis cifras **en ambos equipos**, desde el panel o con `seamlesscontrold status` en otra terminal de cada equipo. Aprueba allí con `seamlesscontrold approve <código-de-seis-cifras>`; `reject` cancela. La huella anunciada por mDNS es orientativa; la identidad local de 64 caracteres es una huella permanente, no el código de comparación.

Para una conexión directa, basta con ubicar al receptor en el mapa del origen. El receptor aprende el borde de regreso al comenzar el control; no necesita un mapa inverso. En el origen, si el receptor está a la derecha:

```bash
seamlesscontrold topology set 192.168.50.20 1 0
seamlesscontrold connect 192.168.50.20:47832
```

`connect` deduce el borde de las casillas vecinas; un argumento explícito `right`, `left`, `top` o `bottom` lo sustituye. Vuelve cruzando el borde del receptor hacia el origen, pulsando Escape en el teclado físico o ejecutando `seamlesscontrold return` en el receptor. `seamlesscontrold emergency-stop` desconecta y pausa la entrada nueva hasta `seamlesscontrold resume`. En el origen, `pause` y `resume` alternan la captura. Detén un agente iniciado en terminal con Ctrl+C.

Otros comandos: `seamlesscontrold peers`, `topology`, `topology route <IP>`, `revoke <IP>`, `diagnose` y `latency <IP:puerto>`. `diagnose` muestra cursor, monitores y `LOCK unlocked|locked|undetermined`; ejecútalo dentro de la sesión gráfica. `latency` mide mínimo/p50/p95/máximo del viaje cifrado, sin incluir captura ni visualización. `rotate-key` requiere detener el agente y obliga a emparejar de nuevo.

## Firewall

El puerto TCP del receptor debe ser accesible **solo desde la LAN**. El panel muestra interfaz, subred, IP receptora y puerto detectados antes de pedir autorización del sistema. El script acepta `show`, `allow` y `remove` con un puerto:

```bash
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/firewall-lan.sh show 47832
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/firewall-lan.sh allow 47832
bash ~/.config/omarchy/plugins/seamlesscontrol.control/packaging/firewall-lan.sh remove 47832
```

`allow` y `remove` piden confirmación y usan Polkit en sesión gráfica o sudo en terminal. El panel ya mostró la regla y confirmó el clic, así que pasa `--yes`; sigue siendo necesaria la autorización del sistema. El script no activa UFW. Si cambia la IP o subred del receptor, revisa `sudo ufw status numbered` y elimina manualmente reglas antiguas.

| Uso | Puerto predeterminado en el receptor | Activación |
|---|---|---|
| Control y portapapeles de texto/imagen | TCP `47832` | Recibir control |
| Envío manual a una carpeta | TCP `47833` | Esperar un archivo; una oferta por ejecución |
| Copiar y pegar archivos | TCP `47834` | App Windows o widget Omarchy activo |
| Descubrimiento mDNS | UDP `5353` | Receptor anunciado en la LAN |

Cada puerto TCP necesita su propia regla si está bloqueado. La aprobación de archivos no abre puertos ni inicia la recepción manual.

## Protocolo y otras funciones

El origen captura entrada mediante el portal del escritorio y EIS. El receptor la inyecta a través de la entrada virtual de Hyprland. Su teclado virtual usa el mapa XKB del compositor para actualizar los modificadores de Wayland con cada tecla, de modo que combinaciones como Super+V puedan llegar a Hyprland como atajos. Las sesiones de red usan Noise XX con claves de pares fijadas. El receptor permite un solo dueño de entrada y libera teclas y botones retenidos al desconectar. El bloqueo se comprueba mediante el IPC de Hyprland; un estado desconocido o bloqueado impide la inyección. Tras Escape o retorno remoto, el puntero debe alejarse 96 píxeles antes de rearmar el borde y evitar una recaptura inmediata.

Cuando el origen se bloquea durante el control remoto, desactiva la captura del portal antes de enviar la señal por la red. Después espera al desbloqueo antes de crear otra sesión de captura. El borde permanece desarmado hasta que el puntero se aparte. Este comportamiento también se aplica a la captura en malla.
Si las zonas de monitor desaparecen temporalmente durante el bloqueo o el apagado de pantalla, el agente aplaza la instalación de barreras hasta recuperar una geometría válida, en vez de salir al recibir una región de tamaño cero.

Mientras el origen controla activamente otro equipo, el widget de la barra Omarchy asocia un inhibidor de inactividad Wayland a su barra. Así se evita que el bloqueo automático por inactividad de Omarchy interrumpa el trabajo remoto; el usuario aún puede bloquear manualmente. El inhibidor desaparece al devolver el control o descargar el widget.

Para diagnosticar temporalmente el teclado, inicia ambos procesos del agente con `SEAMLESSCONTROL_INPUT_TRACE=1`. El origen informa los tipos de evento EIS y si la captura está activa; el receptor Omarchy informa los eventos de tecla inyectados y cuántas teclas siguen retenidas. No registra códigos de tecla ni texto escrito y está desactivado por defecto. Desactívalo al terminar la prueba.

El lector de selecciones Wayland de Omarchy limita cada solicitud `wl-paste` a ocho segundos y al máximo de bytes correspondiente. Vigila el canal de salida con el mismo plazo absoluto, incluso si otro proceso lo conserva abierto después de que termina `wl-paste`. El auxiliar que observa texto e imágenes tiene además un plazo exterior de 30 segundos para que una lectura de entrada o un decodificador atascados no bloqueen las copias siguientes. El observador de archivos copiados comparte el lector MIME acotado, pero no impone un plazo corto al empaquetado de una carpeta grande legítima. Una selección fallida se ignora; no cambia el emparejamiento, los permisos ni la conexión de control activa.

El portapapeles transmite texto UTF-8 (hasta 256 KiB) e imágenes en una representación PNG común (hasta 32 MiB) bajo el permiso existente Texto/Portapapeles del par y una sesión de control autenticada activa. Omarchy lee MIME de SVG solo vectorial y de formatos ráster (PNG, JPEG, GIF, WebP, TIFF, BMP, ICO, DDS, OpenEXR, HDR, PNM, QOI, TGA y Farbfeld) y excluye selecciones Wayland marcadas como sensibles. Windows enumera los formatos de imagen registrados y mapas DIB/DIBV5 compatibles indexados y de 24/32 bits. La conversión SVG desactiva los resolutores de imágenes para URL de datos y rutas y compila resvg sin decodificación ráster. Antes de analizarlo con usvg, limita el SVG a 2 MiB, 4.096 elementos XML, profundidad 64, 16 KiB de texto, 256 KiB de geometría y 512 KiB de valores de atributos; rechaza `<use>`, marcadores, estilos CSS y `stroke-dasharray` antes de que expandan geometría retenida. Antes de renderizar, rechaza filtros, máscaras, recortes, patrones y nodos de imagen, limita el árbol expandido a 4.096 nodos y profundidad 64, y aplica un presupuesto de 128 MiB a las superficies RGBA vivas, y otro de 256 MiB a las capas acumuladas; los MIME ráster usan el decodificador acotado separado. Las entradas no PNG se decodifican en un proceso auxiliar separado, con 768 MiB de memoria máxima del sistema y un plazo de 10 segundos, además de los límites de dimensiones y salida; si falla, se descarta la actualización del portapapeles sin detener el control. `image::Limits::max_alloc` por sí solo no es estricto para todos los códecs. La entrada se envía por stdin y la salida PNG se lee de forma acotada. Las entradas aceptadas se convierten a PNG; de las animaciones se usa el primer fotograma. Al recibir en Windows publica PNG y DIBV5. Se acotan dimensiones y píxeles del encabezado PNG antes del envío; una imagen demasiado grande o incompatible se ignora sin cortar el control. El saludo pasa a `seamlesscontrol/7`, por lo que ambos agentes deben actualizarse juntos. La malla experimental 2×2 usa `seamlesscontrold mesh 47832` en el origen después de emparejar y ubicar todos los receptores en todos los mapas. Autentica cada destino y libera al dueño anterior antes de cambiar al siguiente. Revocar una identidad emparejada cierra su conexión de malla aunque ya no controle la entrada; se descartan sus mensajes pendientes y, si tenía el control, se libera la captura. El portapapeles en malla, los cruces rápidos y la recuperación de red siguen pendientes de validación física con varios equipos.

Los archivos usan otra sesión Noise y aprobación del receptor. Ambos extremos exigen además un permiso local de corta duración para una conexión de control autenticada con esa identidad fijada; emparejar por sí solo nunca autoriza compartir archivos. Terminar el control elimina ese permiso y aborta las ofertas o transferencias pendientes. En el panel, inicia **Esperar un archivo** en el receptor, elige un equipo emparejado y un archivo en el origen, y aprueba la oferta en el receptor. El puerto de archivos (`47833` por defecto) necesita una regla LAN distinta de la del control; el panel permite prepararla y autorizarla. El panel inicia `seamlesscontrold choose-file en|es` o `choose-folder en|es` como proceso separado; esos comandos consultan al portal del escritorio existente para elegir una ruta local y solo imprimen esa ruta como cadena JSON. No abren el archivo ni inician una transferencia. Los equivalentes CLI para transferir son `receive-file-auto 47833 ~/Downloads` y `send-file 192.168.50.20:47833 /ruta/al/archivo`. La interfaz guarda por equipo un límite en MiB (de 1 MiB a 10 GiB; inicial 100 MiB), pasa `SEAMLESSCONTROL_MAX_FILE_BYTES` a los procesos nuevos y lo aplica en emisor y receptor. Hay que reiniciar una espera de archivos que ya esté activa tras cambiarlo. La CLI conserva la variable de entorno. El nombre ofrecido debe ser un único componente de ruta y no puede contener dos puntos; esto evita que las rutas relativas a una unidad Windows o los flujos alternativos sustituyan la carpeta de recepción aprobada. Comprueba tamaño y SHA-256 antes de publicar. Nunca sobrescribe archivos. Una transferencia física entre dos Omarchy pasó el 2026-10-02; consulta los [resultados](TEST-RESULTS.es.md).

La copia de archivos reutiliza la sesión Noise autenticada en TCP `47834`; el receptor manual de una sola transferencia sigue en `47833`. La app Windows y el widget Omarchy mantienen un receptor de archivos copiados mientras están abiertos. Windows lee archivos y carpetas locales desde `CF_HDROP`. Omarchy lee `text/uri-list` y las cargas `copy`/`cut` de `x-special/gnome-copied-files`, `x-special/mate-copied-files` y `x-special/nautilus-clipboard`; el indicador `application/x-kde-cutselection` evita interpretar «Cortar» de KDE como una copia. La vista Recientes de GNOME puede poner `recent://` en la lista URI mientras el formato GNOME incluye el `file://` local real. Cuando hace falta, GIO puede resolver una referencia `recent://`, `starred://`, `search://` o `trash://` al destino local `file://`. Un archivo individual conserva la transferencia anterior. Varios archivos o una carpeta se empaquetan en un solo grupo SCB1 de hasta 256 entradas, con rutas relativas seguras y un hash por archivo. Se rechazan destinos remotos, enlaces simbólicos y rutas relativas inseguras; el límite configurado cubre el grupo entero. El receptor verifica la oferta autenticada, el SHA-256 del paquete, su manifiesto y cada archivo antes de publicar una carpeta para Pegar. Estos formatos describen compatibilidad, no una prueba física de cada explorador. Los [atributos GIO](https://docs.gtk.org/gio/file-attributes.html) documentan `standard::target-uri`; la [referencia de formatos de CopyQ](https://github.com/hluk/CopyQ/blob/master/docs/faq.rst) describe MIME habituales de los exploradores.

La página Archivos de Windows también acepta archivos o carpetas soltados y usa la misma transferencia autenticada. Wry obtiene rutas `CF_HDROP`. Omarchy usa Copiar y Pegar desde el explorador o su selector manual; su panel QML no lee flujos de URL de orígenes ajenos porque Qt los materializa antes de que el agente pueda imponer límites. Siguen aplicándose la sesión activa, el permiso Archivos, la aprobación del receptor, los límites, el rechazo de enlaces simbólicos y la verificación. El arrastre continuo de un explorador a otro cruzando el borde necesita un puente nativo de objetos de arrastre Wayland/OLE que todavía no existe.

Con un único par, el origen ofrece el archivo automáticamente; con varios, se escoge el destino en la interfaz. El receptor muestra un diálogo Windows prioritario o una notificación Omarchy con botones, además de los controles en Archivos. Omarchy envía por D-Bus únicamente texto fijo y localizado: su servicio de notificaciones después serializa ese texto en argumentos de un subproceso. El auxiliar acepta solo un selector de idioma acotado; nombre, remitente y tamaño permanecen en la página Archivos de SeamlessControl y nunca entran en el aviso del sistema ni en los argumentos del proceso que lo persiste. Las rutas elegidas en ambas interfaces y las rutas soltadas en Windows llegan a sus agentes por stdin. Rechazar impide enviar el contenido. Tras aprobar, el receptor verifica tamaño y SHA-256, publica el archivo o la carpeta del grupo en una carpeta temporal privada y única y, solo entonces, coloca una referencia local `CF_HDROP` o lista URI en el portapapeles del receptor. El usuario pega en el explorador. La carpeta temporal separa nombres repetidos, tiene una cuota mínima de 1 GiB o cuatro veces el límite por archivo y borra sesiones de más de siete días. El receptor necesita otra regla LAN privada para TCP `47834`. El portapapeles de texto ignora selecciones de archivos para no sustituirlas por texto. El envío manual sigue admitiendo un archivo normal por oferta; los grupos copiados usan el protocolo existente de una oferta y requieren agentes compatibles en ambos equipos. Los archivos virtuales de Shell quedan fuera de su alcance. La aprobación y el pegado de archivos individuales, selecciones múltiples y carpetas anidadas funcionaron físicamente en ambos sentidos entre Omarchy y Windows; los grupos entre máquinas del mismo sistema aún requieren comprobación física.

En ambos flujos, la interfaz decide según **Aprobación de archivos entrantes**. **Preguntar siempre** muestra la oferta y espera una acción; **Aceptar automáticamente** aprueba ofertas autenticadas de pares guardados sin diálogo. El modo temporal pregunta por el primer archivo de cada par y conserva su permiso durante 1–1.440 minutos. Los plazos no sobreviven al reinicio; al vencer un plazo activo, el modo vuelve a Preguntar siempre. Las comprobaciones de clave, nombre, tamaño y espacio siguen aplicándose en los tres modos.

Se instalan, pero no se activan, estas unidades: `seamlesscontrol-receiver-auto.service`, `seamlesscontrol-receiver.service`, `seamlesscontrol-sender.service` y `seamlesscontrol-mesh.service`. El receptor automático usa `47832`. Archivos de entorno manuales en `~/.config/seamlesscontrol/` pueden definir `SEAMLESSCONTROL_LISTEN`, `SEAMLESSCONTROL_PEER`, `SEAMLESSCONTROL_EDGE` o `SEAMLESSCONTROL_PORT`. Activa solo la unidad elegida por equipo.

## Verificación y límites

### Bloqueo de conexión observado en dos Omarchy

Durante una conexión iniciada desde el panel el 2026-10-02, el receptor indicó `serve connected` y había una conexión TCP establecida. El origen permaneció varios minutos en `connect connecting` aunque ya había identificado al receptor. El portal de captura no registró una sesión nueva para ese intento. Tras cerrar el proceso atascado del origen y reiniciar allí el servicio de usuario `xdg-desktop-portal-hyprland`, otra conexión creó una sesión del portal, obtuvo las zonas, instaló la barrera del borde, conectó EIS y capturó el puntero. Esto respalda que se bloqueó la preparación de la captura tras autenticar la conexión de red; no se pudo demostrar qué llamada exacta quedó esperando. Hubo un cambio anterior en la disposición de monitores, pero tampoco se ha demostrado que fuera la causa.

El panel distingue ahora la reconexión de red, la preparación de captura tras autenticación y el estado listo para cruzar. Pasados 15 segundos en preparación, ofrece detener el proceso de origen iniciado desde el panel, reiniciar únicamente su servicio de portal Hyprland y volver a pulsar Conectar. Advierte que otras aplicaciones que comparten pantalla en ese origen pueden verse interrumpidas. La parada normal pasa de SIGINT a SIGTERM después de dos segundos si el agente quedó bloqueado antes de iniciar su bucle principal. El receptor sigue escuchando. Esta recuperación se diseñó a partir del incidente observado; todavía falta probar el botón con un bloqueo real.

```bash
bash tests/firewall_lan.sh
bash tests/agent_setup_packages.sh
bash tests/uninstall_agent.sh
cargo test --manifest-path agent/Cargo.toml
cargo clippy --manifest-path agent/Cargo.toml --all-targets -- -D warnings
```

Las pruebas de loopback de emparejamiento, descubrimiento, archivos, reconexión y cambios de IP están en [TESTING.md](TESTING.md). La captura e inyección integradas necesitan una sesión Omarchy real sin otro agente activo. Dos Omarchy físicos confirmaron retorno por el borde, Escape, Super+V y una transferencia de archivo. La [aplicación Windows x64](WINDOWS.es.md) comparte el protocolo. Pruebas físicas con Windows 11 x64 confirmaron control, regreso por el borde, atajos, portapapeles de texto, grupos de archivos, permisos y recuperación tras bloqueo y suspensión en ambos sentidos. Las transferencias grandes, la malla de varios equipos, otras disposiciones y otras condiciones de red siguen siendo escenarios adicionales; el [registro](TEST-RESULTS.es.md) precisa su alcance.
