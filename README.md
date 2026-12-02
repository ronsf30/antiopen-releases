<div align="center">

<img src="assets/icono.png" alt="Ícono de AntiOpen" width="96" height="96">

# AntiOpen

**Un agente de programación con interfaz de escritorio, sobre el motor de OpenCode.**

Abre una carpeta, pídele algo y mira lo que hace: qué archivos lee, qué cambia, qué comandos ejecuta y qué plan propone. Si no te gusta, lo deshaces.

[![Última versión](https://img.shields.io/github/v/release/ronsf30/antiopen-releases?label=versi%C3%B3n&color=3d322e)](https://github.com/ronsf30/antiopen-releases/releases/latest)
[![Pre-release v0.9.0](https://img.shields.io/badge/pre--release-v0.9.0-9a4120)](https://github.com/ronsf30/antiopen-releases/releases/tag/v0.9.0)
![Windows 10 y 11](https://img.shields.io/badge/Windows-10%20%7C%2011-5c4339)
![macOS](https://img.shields.io/badge/macOS-Apple%20silicon%20e%20Intel-5c4339)
![Motor OpenCode 2](https://img.shields.io/badge/motor-OpenCode%202-1f1e1d)
![Interfaz en español](https://img.shields.io/badge/interfaz-espa%C3%B1ol-12744a)

### [Descargar última versión estable](https://github.com/ronsf30/antiopen-releases/releases/latest) · [Probar v0.9.0 (pre-release)](https://github.com/ronsf30/antiopen-releases/releases/tag/v0.9.0)

</div>

<br>

<img src="assets/chat.png" alt="AntiOpen v0.9.0 con nuevo ícono, paleta cálida y panel derecho de cambios, archivos y plan" width="100%">

## Por qué existe

[OpenCode](https://opencode.ai) es un agente de programación muy capaz y, con el plan **OpenCode Go**, da acceso a muchos modelos por una cuota fija. Pero se usa desde la terminal, y ahí cuesta seguirle el ritmo: qué archivo tocó, qué comando lanzó, cuánto plan llevas gastado, cómo revisar un plan o cómo volver atrás.

Herramientas como Antigravity demostraron que trabajar con un agente se disfruta mucho más en una aplicación de escritorio. AntiOpen junta las dos cosas: **la experiencia de una app de escritorio con el motor de OpenCode y tus proveedores**. El nombre es un guiño a Antigravity.

No reemplaza a OpenCode: lo usa por debajo. Tus sesiones, tus claves y tu configuración siguen siendo las de OpenCode, así que también las ves desde la terminal si quieres.

## Qué hace

**Trabajar con el agente**
- Abre la carpeta de tu proyecto y conversa: respuesta en vivo con código resaltado, botón para copiar la respuesta completa y duración del razonamiento (*«Pensó N s»*).
- Herramientas consecutivas agrupadas en una sola línea plegable para mantener limpia la lectura.
- **Editar y reenviar**, **bifurcar conversación (`Fork`)** y **Deshacer desde aquí** restaurando los archivos tocados.
- **Menciones `@archivo`**, comandos `/` de OpenCode, borradores guardados por sesión, adjuntos/imágenes y selector de nivel de razonamiento (*effort*).
- Escribe mientras trabaja con **cola interactiva**: *Enviar ya* para redirigir al instante o *Cancelar*.

**Panel derecho redimensionable (`Ctrl+J`)**
- **Cambios Git en vivo:** rama actual, lista de archivos modificados y diffs expandibles con apertura en editor externo.
- **Visor de archivos:** navega el repositorio, previsualiza Markdown o código numerado y menciona rutas con `@archivo`.
- **Plan revisable:** detecta planes estructurados, permite comentar por sección y ejecutar directamente con *«Ejecutar plan con Build»*.

**Tu plan y configuración bajo control**
- **Nuevo Centro de Ajustes (`Ctrl+,`)** en modal con buscador y 7 categorías: General y Ventana, Chat y Editor, Proveedores y Cuotas, Agentes/Skills/`AGENTS.md`/MCP, Permisos por carpeta con frenos (`git push`, `rm -rf`, `npm publish`), Datos/Papelera de sesiones archivadas y Motor/Diagnóstico redactado.
- **Medidor de consumo de OpenCode Go** plegable (5 horas, semana y mes) y gestión multi-cuenta de credenciales e integraciones.
- Selector de modelos con favoritos, ocultos y los de **tu plan Go primero**.
- Indicador de **contexto** con autocompactación configurable.

**Organización y escritorio**
- **Barra lateral plegable (`Ctrl+B`)**, **Paleta de Comandos (`Ctrl+K`)**, fijar sesiones (*Pin*), agrupación por fecha (*Hoy / Ayer / Últimos 7 días*), grupos personalizados y subagentes desplegables.
- **Bandeja global multi-carpeta (`Ctrl+Shift+I`):** supervisa agentes activos y permisos pendientes en todas tus carpetas.
- Recuerda tamaño, posición y maximizado de ventana, clic derecho con corrector ortográfico, zoom (`Ctrl +/-/0`), reparación en 1 clic de `dubious ownership` en Git y temas claro/oscuro con contraste WCAG AA verificado.

<table>
  <tr>
    <td width="50%"><img src="assets/modelos.png" alt="Selector de modelos en modo oscuro con los del plan OpenCode Go"></td>
    <td width="50%"><img src="assets/ajustes.png" alt="Centro de Ajustes de AntiOpen con buscador y 7 categorías"></td>
  </tr>
  <tr>
    <td align="center"><sub>Selector de modelos y modo oscuro</sub></td>
    <td align="center"><sub>Centro de Ajustes con 7 categorías y buscador</sub></td>
  </tr>
</table>

## Instalar

### Windows

1. Descarga `AntiOpen-Setup-x.y.z.exe` desde la [última versión](https://github.com/ronsf30/antiopen-releases/releases/latest) (o la [pre-release v0.9.0](https://github.com/ronsf30/antiopen-releases/releases/tag/v0.9.0)) y ábrelo.
2. Si Windows muestra **"Windows protegió su PC"**, pulsa **Más información → Ejecutar de todas formas**. Aparece porque el instalador no está firmado con un certificado de pago; no es un virus.
3. Abre AntiOpen y sigue los pasos de [Primer arranque](#primer-arranque).

### Mac

1. Descarga `AntiOpen-x.y.z-mac.dmg` desde la [última versión](https://github.com/ronsf30/antiopen-releases/releases/latest) (sirve para Apple silicon e Intel), ábrelo y arrastra AntiOpen a **Aplicaciones**.
2. Como la app no está firmada con un certificado de Apple, macOS dirá que no puede verificarla. Ve a **Ajustes del Sistema → Privacidad y seguridad** y pulsa **Abrir igualmente** (aparece justo después de intentar abrirla). En macOS anteriores a Sequoia basta con clic derecho sobre la app → **Abrir**.
3. Abre AntiOpen y sigue los pasos de [Primer arranque](#primer-arranque). Si falta Node.js, la app te dice cómo instalarlo (nodejs.org o `brew install node`).

### Primer arranque

1. Si el equipo no tiene OpenCode, pulsa **Instalar OpenCode** y la app se encarga (en Windows, Node.js incluido si hace falta). Si prefieres la terminal: `npm install -g --allow-scripts=@opencode/cli @opencode/cli` (en Windows, `npm.cmd`). El `--allow-scripts` hace falta con npm 12 o posterior. No uses el paquete `opencode-ai`: es la versión 1 y no funciona con AntiOpen.
2. Pega tu clave de OpenCode Go (o conecta cualquier otro proveedor desde **Ajustes → Proveedores y Cuotas**). En la [consola de OpenCode](https://opencode.ai/console), pon la región en **Global** (pestaña Go → *Manage privacy*).
3. Pulsa **Abrir carpeta**, elige tu proyecto y empieza.

**Necesitas:** Windows 10 u 11 de 64 bits, o un Mac con macOS (Apple silicon o Intel), y un plan de [OpenCode Go](https://opencode.ai) (o cualquier otro proveedor configurado en OpenCode). Para ver los cambios y deshacerlos, la carpeta necesita git; si no lo tiene, la app ofrece activarlo.

## Actualizaciones

- **En Windows, AntiOpen se actualiza solo.** Busca versiones nuevas al abrirse y cada pocas horas, las descarga en segundo plano y te muestra **Reiniciar para actualizar**.
- **En Mac te avisa, pero no se actualiza solo** (la app no está firmada): cuando hay una versión nueva aparece un aviso en la barra lateral con un botón **Descargar**; instalas el nuevo `.dmg` encima.
- **OpenCode se actualiza desde la app** (Ajustes → Motor y Diagnóstico). Antes de terminar comprueba que la versión nueva funciona, y si algo falla vuelve sola a la anterior.

## Privacidad y seguridad

- **Tu clave no pasa por aquí.** AntiOpen se la entrega a OpenCode, que la guarda en tu PC. No va en el instalador ni en este repositorio.
- AntiOpen arranca su propio servidor de OpenCode solo en tu equipo (`127.0.0.1`), con una contraseña nueva en cada arranque que nunca sale de la app.
- Tus conversaciones van únicamente al proveedor del modelo que elijas, como cuando usas OpenCode directamente.
- Este repositorio solo contiene los instaladores y su documentación pública. El código fuente es privado.

## Preguntas frecuentes

<details>
<summary><b>Me sale "Insufficient account funds"</b></summary>

Elegiste un modelo que no está en tu plan Go (por ejemplo de OpenCode Zen, que se paga aparte con saldo). Abre el selector de modelos y elige uno de la sección **Tu plan OpenCode Go**.
</details>

<details>
<summary><b>Me sale "This Go model requires Global regions"</b></summary>

En la [consola de OpenCode](https://opencode.ai/console): pestaña **Go → Manage privacy → Global**.
</details>

<details>
<summary><b>No veo qué archivos cambió el agente ni puedo deshacer</b></summary>

OpenCode necesita que la carpeta tenga git para seguir los cambios. AntiOpen te ofrece activarlo (o confiar en la carpeta si Windows marca `dubious ownership`) con un botón. Abre siempre la carpeta de un proyecto concreto, no una carpeta que contenga muchos proyectos.
</details>

<details>
<summary><b>¿Puedo usar mis sesiones en otro PC?</b></summary>

Sí: menú de la carpeta → **Exportar sesiones de esta carpeta**, y en el otro PC → **Importar sesiones**.
</details>

<details>
<summary><b>Algo falló y no sé por qué</b></summary>

Abre **Registro** en la barra lateral o **Ajustes → Motor y Diagnóstico → Copiar informe de diagnóstico**. Cada error viene explicado y clasificado (*Pasajero*, *Configuración* o *Importante*), con las claves redactadas.
</details>

## Versiones

Todas las versiones, con sus notas, están en [Releases](https://github.com/ronsf30/antiopen-releases/releases).

---

<div align="center">
<sub>AntiOpen es un proyecto independiente: no es un producto oficial de OpenCode ni de Antigravity. OpenCode es de sus respectivos autores, en <a href="https://opencode.ai">opencode.ai</a>.</sub>
</div>
