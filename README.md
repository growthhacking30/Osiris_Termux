# OSIRIS en Termux y NetHunter

Instalador autoinstalable para [simplifaisoul/osiris](https://github.com/simplifaisoul/osiris) (Next.js 16).
Funciona en **Termux** y en **NetHunter / Kali / Debian**. Detecta el entorno solo.

## Instalación (un solo comando)

```bash
bash install-osiris.sh --start     # instala, configura el PATH y arranca
bash install-osiris.sh             # solo instala
```

Variables opcionales:

```bash
OSIRIS_DIR=~/mi-osiris OSIRIS_PORT=3000 bash install-osiris.sh --start
```

Es seguro volver a ejecutarlo: actualiza el repo, reaplica el parche y no duplica nada.

Después abre **http://127.0.0.1:3000** en el navegador. La primera carga compila y puede tardar varios minutos en teléfono: deja la terminal abierta hasta ver `GET / 200`.

## Uso diario

| Comando | Qué hace |
|---|---|
| `osiris-start` | Arranca en `http://127.0.0.1:3000` (solo este equipo) |
| `osiris-start --lan` | Visible en tu red local (la app no tiene login: úsalo solo en redes que controles) |
| `osiris-start --port N` | Cambia el puerto |
| `osiris-start --prod` | Build + `next start` (pesado en teléfono) |
| `osiris-update` | `git pull`, reinstala dependencias y reaplica el parche |

## Si algo sale mal

### `osiris-start: command not found`

Es el `PATH`: los comandos se instalan en `~/.local/bin` (Kali/NetHunter) o `$PREFIX/bin` (Termux).
Pasa si ejecutaste una versión **antigua** del instalador (el aviso decía "Agrega ... a tu PATH"). La versión actual lo arregla sola. Para repararlo ahora, pega esto una vez (es idempotente):

```bash
for rc in ~/.bashrc ~/.zshrc; do grep -qF "# osiris" "$rc" 2>/dev/null || echo 'export PATH="$PATH:$HOME/.local/bin"  # osiris' >> "$rc"; done
export PATH="$PATH:$HOME/.local/bin" && osiris-start
```

Alternativa sin tocar el `PATH`: `~/.local/bin/osiris-start`.

### El mapa sale en negro o vacío

1. Comprueba que el navegador soporta **WebGL2**: <https://get.webgl.org/webgl2/> (MapLibre 6 lo exige).
2. Comprueba que hay internet: el mapa base viene de OpenFreeMap.
3. Confirma que `.env` tiene `BASEMAP_FALLBACK=openfreemap` (si no tienes `BASEMAP_URL` propio).
4. Corre el diagnóstico (abajo) y revisa las líneas `[FAIL]`.

`/api/basemap/style` con **503** = faltan `BASEMAP_URL`/`BASEMAP_TILESET` y no está activo el fallback. Con **502** = OpenFreeMap no respondió.

### El instalador dice que el parche no encaja

Tu copia del repo tiene cambios en `src/app/api/basemap/`. El instalador sigue sin romper nada, pero el mapa necesitará `BASEMAP_URL` y `BASEMAP_TILESET` propios, o revertir tus cambios en esa carpeta y volver a ejecutarlo.

### `package-lock.json` aparece modificado

Pasaba con instaladores viejos (`npm install` reescribía el lock). La versión actual usa `npm ci`. Para limpiarlo: `git -C ~/osiris checkout package-lock.json`.

### Se queda "compilando" mucho tiempo (Termux)

Es normal la primera vez: Termux compila con SWC en WebAssembly. Si se cierra por falta de memoria, cierra otras apps y vuelve a lanzar `osiris-start`.

### `git pull` falla en `osiris-update`

Por cambios locales tuyos. Guárdalos (`git stash`) y vuelve a ejecutar `osiris-update`.

## Diagnóstico

Con el servidor corriendo:

```bash
bash diagnose-osiris.sh ~/osiris 3000
TSC=1 bash diagnose-osiris.sh      # además corre tsc --noEmit
```

Es de solo lectura: revisa Node, dependencias, `.env`, endpoints del mapa, `git status` y el estado de OpenFreeMap. Si pides ayuda, pega su salida completa.

## Qué hace el instalador

1. Instala `git`, `curl` y Node.js >= 20.9 (`pkg` en Termux, `apt` + NodeSource en Kali).
2. Clona el repo en `~/osiris` y crea `.env` desde `.env.example`.
3. Aplica el parche del mapa base y activa `BASEMAP_FALLBACK=openfreemap` si no hay `BASEMAP_URL`.
4. Ajusta el heap de Node según tu RAM.
5. Instala dependencias con `npm ci` y copia el worker de MapLibre.
6. Crea `osiris-start` y `osiris-update`, y agrega su carpeta al `PATH` en `~/.bashrc` y `~/.zshrc`.

**Solo en Termux** (Android no tiene binarios nativos de Next ni de `sharp`):
- instala `@next/swc-wasm-nodejs` (SWC en WebAssembly);
- instala `sharp` en su versión WASM (best-effort);
- arranca con `next dev --webpack`, porque Turbopack no funciona en Android.

**En NetHunter/Kali** usa los binarios nativos y Turbopack.

## Mapa base

OSIRIS necesita un servidor de teselas (`BASEMAP_URL` + `BASEMAP_TILESET` en `.env`); sin él, `/api/basemap/style` responde 503.

Para funcionar sin servidor propio, el instalador parchea `src/app/api/basemap/[...path]/route.ts`. Con `BASEMAP_FALLBACK=openfreemap` se usa el estilo oscuro de [OpenFreeMap](https://openfreemap.org) (sin clave, requiere internet):

- Prueba los estilos `dark`, `fiord`, `positron` y `liberty` en ese orden. Fija uno con `BASEMAP_FALLBACK_STYLE`.
- Las teselas y el sprite se cargan directo de OpenFreeMap.
- Las fuentes pasan por tu servidor; si falta `Noto Sans Bold`, se usa `Noto Sans Regular`.

Si defines tu propio `BASEMAP_URL`, el parche no interviene.

## Limitaciones conocidas

- Sin internet no hay mapa base.
- El navegador debe soportar **WebGL2**.
- En Termux la primera compilación es lenta.
- No se verificó el dibujo del mapa en un teléfono real ni que `Noto Sans Bold` exista en OpenFreeMap.
- La detección en cámaras depende de `sharp`; en Termux usa la versión WASM.

## Archivos

- `install-osiris.sh`: instalador (incluye el parche del mapa base).
- `diagnose-osiris.sh`: diagnóstico de solo lectura.
