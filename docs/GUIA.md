<p align="center">
  <img src="logo.svg" width="96" alt="Logo de SC Deck">
</p>

<h1 align="center">SC Deck: tu primer panel</h1>

<p align="center"><a href="GUIDE.md">Read in English</a></p>

En 15 minutos tendrás tu tablet o tu teléfono funcionando como botonera de Star Citizen, con un modo armado por ti. Sigue los pasos en orden; cada captura marca con números amarillos dónde hacer clic.

## Qué es SC Deck y qué necesitas

SC Deck convierte una tablet o un teléfono en un panel de botones táctiles para Star Citizen, como un Stream Deck pero sin comprar nada. Tocas un botón en la tablet y el PC presiona la tecla en el juego. Es gratis y funciona solo en tu casa: sin cuentas ni nube.

Necesitas tres cosas:

- **Un PC con Windows 10 u 11** donde juegas Star Citizen.
- **Una tablet o un teléfono** con navegador (iPad, Android, iPhone; cualquiera sirve).
- **Los dos conectados a la misma red WiFi** de tu casa.

No instalas nada en la tablet: el panel se abre en el navegador.

## Paso 1 · Instala la app en el PC

1. Entra a [Releases](https://github.com/tavomk/sc-deck/releases/latest) y descarga el archivo **SC-Deck_x.y.z_x64-setup.exe** (las letras x.y.z son el número de versión).
2. Ábrelo. Windows mostrará un aviso azul que dice «Windows protegió su PC». Es normal: la app no tiene un certificado pagado. Haz clic en **Más información** y luego en **Ejecutar de todas formas**. Esto pasa solo la primera vez.
3. Sigue el instalador hasta el final. Él mismo crea el permiso del firewall para que la tablet pueda conectarse.
4. Abre **SC Deck**. Verás una ventana oscura con pestañas arriba: Conexión, Mapeo de teclas, Mi Deck, Minería, Registro y Ajustes.

Desde ahora la app se actualiza sola cuando sale una versión nueva, y conserva todo lo que armes.

## Paso 2 · Conecta tu tablet

1. En el PC, abre la pestaña **Conexión**. Ahí hay un código QR (1).
2. En la tablet, abre la cámara y apunta al QR. Toca el enlace que aparece: se abre el panel en el navegador.
3. La tablet aparece en la lista **Dispositivos** del PC como «Pendiente de aprobación». Haz clic en **Aprobar** (2). Solo los dispositivos aprobados pueden enviar teclas, así nadie más en tu WiFi puede usar tu PC.
4. Para verlo a pantalla completa, en el navegador de la tablet usa **Compartir › Añadir a pantalla de inicio**. Queda un ícono de SC Deck como si fuera una app.

![La pestaña Conexión: el código QR (1) y el botón Aprobar del dispositivo nuevo (2)](guide/es/01-conexion.jpg)

Si la tablet no conecta, revisa que esté en la misma WiFi que el PC y que la red de Windows sea **Privada**.

## Paso 3 · Revisa tus teclas

No tienes que configurar teclas: SC Deck las lee de Star Citizen. Si cambiaste un control en el juego, el botón usa tu tecla nueva sin que hagas nada.

1. Abre la pestaña **Mapeo de teclas**. Cada fila es una acción del juego con su tecla.
2. Busca una acción escribiendo en el buscador (1), por ejemplo «tren».
3. Si una acción dice **Sin asignar**, no tiene tecla en tus controles. Ponle una en el juego, o haz clic en **Capturar** (2) y presiona la combinación que quieras.

![Mapeo de teclas: el buscador (1) y el botón Capturar para poner una tecla propia (2)](guide/es/02-mapeo.jpg)

## Paso 4 · Arma tu primer modo en Mi Deck

Un **modo** es una pantalla de botones para una actividad: Vuelo, Combate, Minería… SC Deck ya trae varios listos. Aquí vas a crear uno propio desde cero para aprender cómo funciona. Abre la pestaña **Mi Deck**: a la izquierda están tus modos, al centro la vista previa de la tablet y a la derecha la configuración de lo que selecciones.

### 4.1 Crea un modo nuevo

En la lista de modos, haz clic en **+ Nuevo modo**. Elige una plantilla o, para empezar en blanco, **Personalizado** (1) en la sección Nave.

![La ventana Nuevo modo: Personalizado (1) crea un modo vacío](guide/es/03-nuevo-modo.jpg)

### 4.2 Ponle nombre

A la derecha, en la pestaña **Modo**, escribe el nombre en **Nombre (ES)** (1), por ejemplo «Mi primer modo». Ese nombre aparece como pestaña arriba del panel. En la vista previa, cada cuadro con un «＋» (2) es un espacio libre.

![El modo nuevo: su nombre (1) y los espacios libres de la vista previa (2)](guide/es/04-nombre.jpg)

### 4.3 Agrega un botón

Haz clic en cualquier «＋» de la vista previa. Se abre el menú **Agregar aquí**: elige **Botón** (1). También puedes arrastrar un elemento desde la biblioteca de la izquierda.

![El menú Agregar aquí: Botón (1)](guide/es/05-agregar.jpg)

### 4.4 Dile qué tecla envía

Con el botón seleccionado, ve a la pestaña **Acción** a la derecha.

1. En **Qué envía**, elige **Acción SC** (1): así el botón usa la tecla que tengas en el juego.
2. Abre la lista de acciones y escribe parte del nombre, por ejemplo «tren». Elige **Tren de aterrizaje** (2).

![Pestaña Acción: Acción SC (1) y la búsqueda de la acción (2)](guide/es/06-accion.jpg)

### 4.5 Elige cómo funciona

En **Tipo**, elige cómo reacciona el botón:

- **Pulsar**: un toque, una tecla. Para casi todo.
- **Mantener**: deja la tecla apretada mientras tocas.
- **On / off** (1): para cosas que se encienden y apagan, como el tren o las luces. El botón muestra una luz (LED) cuando está encendido.
- **Repetir**: envía la tecla una y otra vez cada cierto tiempo.
- **Secuencia**: varias teclas seguidas con un solo toque.

Para el tren, elige **On / off**.

![El botón con Tipo On / off (1) y la acción Tren de aterrizaje, con su tecla N](guide/es/07-on-off.jpg)

### 4.6 Ponle nombre e ícono

En la pestaña **Apariencia**, escribe el texto del botón en **Nombre (ES)** (1), por ejemplo «Tren». Con **Buscar entre todos los iconos…** (2) eliges uno de los casi 9.700 íconos incluidos, o subes el tuyo. Ahí mismo cambias el color, el estilo y el tamaño.

![Pestaña Apariencia: el nombre del botón (1) y el buscador de íconos (2)](guide/es/08-apariencia.jpg)

### 4.7 Acomódalo

En la pestaña **Posición** cambias su tamaño en columnas y filas (1). Con **½ Medio alto** (2) el botón ocupa media fila, ideal para botones que usas poco. Para moverlo, arrástralo en la vista previa.

![Pestaña Posición: ancho y alto (1) y medio alto (2)](guide/es/09-posicion.jpg)

Repite 4.3 a 4.7 para cada botón que quieras: luces, energía, escudos, mapa…

## Paso 5 · Envíalo a la tablet y juega

1. Cuando termines, haz clic en **Guardar y enviar a los paneles** (1), arriba a la derecha. La tablet se actualiza sola en un segundo.
2. ¿Te equivocaste? Las flechas de deshacer y rehacer están al lado, y **Descartar** vuelve a lo último guardado.

![Guardar y enviar a los paneles (1)](guide/es/10-guardar.jpg)

En la tablet, tu modo aparece como una pestaña nueva arriba. Abre Star Citizen, súbete a tu nave y toca **Tren**: el tren baja y el LED del botón se enciende.

![El resultado: «Mi primer modo» en una tablet y en un teléfono](guide/es/11-resultado.jpg)

Dos cosas a saber al jugar:

- SC Deck solo envía teclas cuando **Star Citizen es la ventana activa**. Si tocas un botón con el navegador del PC al frente, no pasa nada (es a propósito).
- Si Star Citizen corre **como administrador**, SC Deck también debe hacerlo. Si no, la app te avisa con una franja arriba y un botón **Reiniciar como administrador**.

## Extras para después

Con tu primer modo listo, esto es lo siguiente que vale la pena activar:

- **Telemetría del juego** (Ajustes): los LEDs muestran el estado real de la nave (tren, luces, energía), el panel cambia solo entre Nave y A pie y ves comida y agua arriba. Actívala con el interruptor **Leer el estado real del juego** (1); si te lo pide, usa **Activar telemetría** y reinicia el launcher de RSI y el juego.
- **Minería** (pestaña Minería): marca una vez el número de firma en tu pantalla y el panel te dice qué mineral es, cuántas rocas y su rareza, con un sonido para los que te importan.
- **Temas** (Ajustes › Apariencia del panel): 15 temas, casi todos inspirados en fabricantes, o tus propios colores. Puedes darle un tema distinto a cada modo.
- **Al tocar un botón** (Ajustes): un efecto visual, un sonido corto y vibración en Android.
- **Copia de seguridad** (Ajustes): **Exportar** guarda tu Deck en un archivo .scdeck para pasarlo a otro PC o compartirlo.

![Ajustes › Telemetría del juego: el interruptor para leer el estado real (1)](guide/es/12-telemetria.jpg)

## Si algo no funciona

| Problema | Qué hacer |
| --- | --- |
| La tablet no conecta | Misma WiFi en los dos. En Windows, la red debe ser **Privada**. Revisa la regla en Ajustes › Windows › Crear / reparar regla. |
| Toco un botón y el juego no reacciona | Star Citizen debe ser la ventana activa. Si aparece el aviso de administrador, usa **Reiniciar como administrador**. En **Registro** ves qué tecla se envió. |
| Un botón dice «Sin asignar» | Esa acción no tiene tecla. Asígnala en el juego o captúrala en **Mapeo de teclas**. |
| Los LEDs no siguen al juego | Activa la telemetría en Ajustes y reinicia el launcher y el juego. |
| El iPad o iPhone se apaga | Toca el panel una vez después de abrirlo. Si igual se apaga, pon **Bloqueo automático** en Nunca mientras juegas. |
| Quiero mi Deck en otro PC | Ajustes › **Exportar** y, en el otro PC, **Importar**. |

<p align="center"><a href="../README.md">← Volver al README</a></p>
