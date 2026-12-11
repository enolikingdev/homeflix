# homeflix
Self hosted multimedia server

Médiaszerver a **Fujitsu** gépen futó TrueNAS SCALE-re (25.10, `192.168.2.23`),
két külön TrueNAS appként:

| Mappa | TrueNAS app | Szolgáltatások |
|---|---|---|
| [`jellyfin/`](jellyfin/compose.yml) | `jellyfin` | Jellyfin |
| [`arr/`](arr/compose.yml) | `arr` | Radarr, Sonarr, Bazarr, Prowlarr, Deluge |
| [`proxy/`](proxy/compose.yml) | `proxy` | Caddy: névvel, HTTPS-sel (`https://sonarr.<domain>`), lásd [proxy app](#proxy-app-nevek-és-https) |

A gyökér [`compose.yml`](compose.yml) csak lokális futtatáshoz kell: mindkettőt include-olja.

## Telepítés TrueNAS-ra

### 1. Apps szolgáltatás bekapcsolása (egyszer)
Apps → **Configure** → **Choose Pool** → `tank`.
Amíg ez nincs meg, a Docker nem fut a gépen.

### 2. Datasetek létrehozása
Datasets → `tank` → **Add Dataset**:
- `tank/apps` (Preset: **Apps**) – az `apps` user (568) automatikusan jogot kap
- `tank/apps/jellyfin` (Preset: **Apps**)
- `tank/apps/jellyfin/config` (Preset: **Apps**)
- `tank/apps/arr` (Preset: **Apps**): az arr app közös config datasete; a
  `radarr/`, `sonarr/`, `bazarr/`, `prowlarr/`, `deluge/` mappák első indításkor jönnek létre
- `tank/apps/homeflix` (Preset: **Generic**): ide kerül a repó klónja. Utána Permissions →
  Edit → Owner User: `truenas_admin` (Apply User), különben nem lehet bele klónozni.
- `tank/media` (Preset: **Generic**, Advanced Options → Record Size: **1M**). Utána Permissions →
  Edit → Owner User: `apps` (Apply User), **Apply permissions recursively**: az arr appnak
  írnia kell bele. A Groupot hagyd, a jellyfin és az arr is az `apps` userrel fut.

A Jellyfinnek saját datasete van, az arr szolgáltatásoknak egy közös. A napi snapshot a
`tank/apps`-on rekurzív, így mindet menti. Egy elromlott szolgáltatás (pl. Sonarr) javítása:
az app leállítása, majd a mappa visszamásolása a
`/mnt/tank/apps/arr/.zfs/snapshot/<snapshot>/sonarr` alól.

A „Set ACL for this dataset” kérdésnél a Cancel elég: az `apps` user a szülőtől
örökli a jogot. (Az Owner Groupot ne állítsd `apps`-ra, azt a TrueNAS EPERM-mel elutasítja.)

A `tank/media` alá kerülnek a médiamappák: `Filmek`, `Sorozat`, `Mese`, `4k`,
és a letöltések: `torrents/Filmek`, `torrents/Sorozat` (félkész: `torrents/incomplete`). Egy datasetben vannak, így a
Radarr/Sonarr letöltés után hardlinkkel „másol”: nem foglal dupla helyet, és azonnali.
A Jellyfinnek csak olvasási jog kell (`:ro`), az arr app írja; mindkettő `/media` néven látja, így az útvonalak megegyeznek.

### 3. App telepítése
A repó a szerveren is ott van klónozva, a TrueNAS app csak include-olja:
```bash
git clone https://github.com/enolikingdev/homeflix.git /mnt/tank/apps/homeflix
```
Frissítés: `git -C /mnt/tank/apps/homeflix pull`, utána az appnál **Update / Redeploy**.

Apps → Discover Apps → ⋮ → **Install via YAML**, Name: `jellyfin`, tartalom:
```yaml
include:
  - /mnt/tank/apps/homeflix/jellyfin/compose.yml
```
Ugyanígy Name: `arr`, `/mnt/tank/apps/homeflix/arr/compose.yml`. Lásd még: [arr app](#arr-app).

Az alapértékek a Fujitsuhoz vannak beállítva:

| Mi | Útvonal a TrueNAS-on | Konténerben |
|---|---|---|
| Config | `/mnt/tank/apps/jellyfin/config` | `/config` |
| Média (csak olvasható) | `/mnt/tank/media` | `/media` |

### 4. Média áthelyezése a `tank/media` alá (jogokkal!)
A régi lemezről néhány mappa `770`-es joggal, `1000:1000` tulajdonossal jött át
(pl. `Filmek/V.for.Vendetta…`, több `Mese/…`): ezeket a Jellyfin (`apps` user, 568)
**nem látja**. Ezért áthelyezéskor a tulajdonost és a jogokat is javítani kell.

A `Filmek` és a `Sorozat` **átkerül** (a toshibán nem marad meg). A `Mese` egyelőre marad a toshibán.
A `tank/toshiba` és a `tank/media` külön dataset, így a `mv` itt is másolás + törlés
lenne (a ZFS block cloning datasetek között nem működik, kipróbálva: `Invalid cross-device link`,
kb. 135 MB/s). Az rsync `--remove-source-files` ugyanezt csinálja, de megszakítás után
folytatható, és közben a jogokat is beállítja:
```bash
sudo rsync -a --info=progress2 --remove-source-files --chown=apps:apps --chmod=D755,F644 \
  /mnt/tank/toshiba/Filmek /mnt/tank/toshiba/Sorozat /mnt/tank/media/
sudo find /mnt/tank/toshiba/Filmek /mnt/tank/toshiba/Sorozat -depth -type d -empty -delete   # üres mappák
sudo rsync -a --chown=apps:apps --chmod=D755,F644 /mnt/tank/toshiba/4k/ /mnt/tank/media/4k/   # a már átmásolt 4k-t is javítja
```
Ellenőrzés (üres kimenet = jó): `find /mnt/tank/media ! -perm -o+r -o ! -user apps`

### 5. Első indítás, varázsló
http://192.168.2.23:8096 → nyelv: Magyar → admin felhasználó →
**Preferred metadata language: Hungarian, Country: Hungary** → könyvtárak (lásd lent) →
„Allow remote connections” maradhat bekapcsolva (LAN), UPnP ki.

### 6. Könyvtárak
Minden könyvtárnál ugyanazok a beállítások (Dashboard → Libraries → ⋮ → Manage library):

| Könyvtár | Típus | Mappa |
|---|---|---|
| Filmek | Movies | `/media/Filmek` |
| 4K | Movies | `/media/4k` |
| Sorozatok | Shows | `/media/Sorozat` |
| Mese | Movies | `/media/Mese` |

A 4K külön könyvtár: a HD 2500 HEVC-t nem tud dekódolni, így ezt csak HEVC-t
közvetlenül lejátszó kliens (TV) tudja nézni, átkódolás nélkül.

- **Enable real-time monitoring**: be
- **Metadata language**: Hungarian, **Country**: Hungary
- **Automatically refresh metadata from the internet**: Never
- **Metadata savers → Nfo**: **ki** (a média `:ro`, nem írhat a film mellé)
- **Metadata readers → Nfo**: be, a lista tetején
- **Metadata / Image fetchers**: TheMovieDb be (a helyi képek mindig elsőbbséget kapnak)
- **Save artwork into media folders**: **ki**
- **Trickplay → Enable trickplay image extraction**: ki (vagy éjszakára, lásd lent)
- **Extract chapter images**: ki

### Metaadat és képek: központi tárolás
A média csak olvasható, ezért minden, amit a Jellyfin előállít (letöltött
képek, adatbázis, trickplay), a configba kerül:
`/mnt/tank/apps/jellyfin/config/data/metadata` (Dashboard → General →
**Metadata path** maradhat üresen = alapértelmezett).

A meglévő helyi fájlokat a Jellyfin magától beolvassa:
- mappás film: `poster.jpg`, `fanart.jpg`, `landscape.jpg` (thumb), `logo.png`
- mappa nélküli film (pl. `Filmek/*.mkv`, `4k/`): `<fájlnév>-poster.jpg`, `-fanart.jpg`, `-landscape.jpg`, `-logo.png`
- sorozat: `poster.jpg`, `fanart.jpg`, `season01-poster.jpg`

A `.nfo` fájlok **scene NFO-k** (ASCII art, nem Kodi XML), címet/leírást nem
adnak. Kb. 60-ban van IMDb-link, ebből a Jellyfin az IMDb-azonosítót
kiolvashatja, de a leírásokat, szereplőket a TheMovieDb adja.
Ha egy film rosszul azonosul: a filmen ⋮ → **Identify**.

### Trickplay (előnézeti képek a csúszkán)
Az i5-3470-nek ez nagyon nehéz feladat (filmenként percek, 4K-nál sokkal több).
Két lehetőség:
1. **Kikapcsolva** (ajánlott): a fenti könyvtárbeállítás elég.
2. **Csak éjszaka**: könyvtárnál „Enable trickplay image extraction” be, de
   „Extract trickplay images during the library scan” **ki**; a 4K könyvtárnál
   maradjon ki. Dashboard → Playback → Trickplay: „Only generate images from key
   frames” be, Process priority: Below normal / Idle, CPU threads: 2.
   Dashboard → Scheduled Tasks → **Generate Trickplay Images** → az alapértelmezett
   triggert töröld, új: Daily, 01:00, Time limit: 4 hours.

### Hardveres átkódolás (VAAPI)
A gépben Intel Core i5-3470 van (Ivy Bridge, HD 2500). Ez a régi iGPU csak
H.264-et (és MPEG-2/VC-1-et) tud hardveresen, HEVC-t, 10 bitet, HDR tone
mappinget nem. A compose ezért `LIBVA_DRIVER_NAME=i965`-öt állít.

Dashboard → Playback → Transcoding:
- Hardware acceleration: **Video Acceleration API (VAAPI)**
- VA-API Device: `/dev/dri/renderD128`
- Enable hardware decoding for: csak **H264, MPEG2, VC1** (HEVC, VP9, AV1, 10bit ki)
- Hardware encoding: be; Allow encoding in HEVC format: ki; Low-Power encoders: ki
- Tone mapping (VPP / OpenCL): ki
- Throttle transcodes, Delete segments: be

Ellenőrzés a TrueNAS shellben (System → Shell):
```bash
sudo docker exec jellyfin /usr/lib/jellyfin-ffmpeg/vainfo --display drm --device /dev/dri/renderD128
```
Ha `i965` drivert és `VAProfileH264…: VAEntrypointEncSlice` sort ír, működik.
Lejátszás közben Dashboard → Active devices: a „Transcoding” infónál látszik,
hogy HW-e. Ha hibát ad, állítsd **None**-ra (szoftveres átkódolás).

### Napi snapshot a configról
Data Protection → Periodic Snapshot Tasks → **Add**:
- Dataset: `tank/apps`, Recursive: be
- Snapshot Lifetime: 14 DAY
- Naming Schema: `auto-%Y-%m-%d_%H-%M`
- Schedule: Custom → 05:00 minden nap (az éjszakai Jellyfin feladatok után)
- Allow taking empty snapshots: ki

Visszaállítás: app leállítása → Datasets → `tank/apps/jellyfin/config` →
Snapshots → Rollback (vagy egy fájl a `.zfs/snapshot/…` alól).

## arr app
| Szolgáltatás | Port | Mire való |
|---|---|---|
| Radarr | 7878 | filmek |
| Sonarr | 8989 | sorozatok |
| Bazarr | 6767 | feliratok |
| Prowlarr | 9696 | indexerek (Jackett helyett) |
| Deluge | 8112 (web), 6881 tcp/udp, 58846 | torrent kliens |

Minden szolgáltatás a `tank/media`-t látja `/media` néven, ugyanúgy, mint a Jellyfin. Beállítások az első indítás után:
- **Deluge**: Preferences → Downloads → Download to: `/media/torrents/incomplete`, Move completed to:
  `/media/torrents`; Network → incoming port: `6881` (a routeren ezt kell továbbítani).
  Label plugin be: `filmek` → Move completed to `/media/torrents/Filmek`, `sorozat` → `/media/torrents/Sorozat`.
- **Radarr / Sonarr**: Settings → Download Clients → Deluge (host: `deluge`, port 8112),
  Category: `filmek` / `sorozat` (a Deluge labelekkel egyezzen). Root folder: Radarr `/media/Filmek` (+ `/media/4k`), Sonarr `/media/Sorozat` (+ `/media/Mese`).
- **Prowlarr**: Settings → Apps → Radarr és Sonarr hozzáadása (Prowlarr Server: `http://prowlarr:9696`,
  Radarr/Sonarr Server: `http://radarr:7878` / `http://sonarr:8989`, API kulcs: azok Settings → General
  oldaláról), utána az indexereket csak itt kell felvenni (Full Sync: magától átkerülnek).
- **Bazarr**: Settings → Sonarr / Radarr kapcsolat (host: `sonarr` / `radarr`), Languages: Hungarian profil,
  és a „Default Language Profiles For Newly Added Shows/Movies” legyen bekapcsolva erre a profilra.

## proxy app: nevek és HTTPS
A szolgáltatások port nélkül, névvel és böngészőfigyelmeztetés nélkül érhetők el:

| Cím | Hova mutat |
|---|---|
| `https://nas.<DOMAIN>` | TrueNAS felület (`192.168.2.23:81`) |
| `https://jellyfin.<DOMAIN>` | `:8096` |
| `https://sonarr.<DOMAIN>`, `radarr`, `bazarr`, `prowlarr`, `deluge` | `:8989`, `:7878`, `:6767`, `:9696`, `:8112` |

A `<DOMAIN>` egy ingyenes DuckDNS aldomain (pl. `enoliking.duckdns.org`). A Caddy erre
**Let's Encrypt wildcard tanúsítványt** (`*.<DOMAIN>`) kér **DNS-01** kihívással, ezért
kívülről semmit nem kell megnyitni, és root certet sem kell telepíteni egy eszközre sem.
A neveket otthon a router (OpenWrt dnsmasq) oldja fel a NAS IP-jére. A rövid nevek
(`http://sonarr`) a teljes https-es névre irányítanak át, ha a router azokat is feloldja.
A régi No-IP-s név (`enolikinghome.ddns.net`) ehhez nem jó: a No-IP-nél nem lehet TXT
rekordot beállítani, így DNS-01 nincs, a HTTP-01-hez pedig a 80-as portot kívülről nyitni kellene.

### 1. DuckDNS
[duckdns.org](https://www.duckdns.org) → belépés → aldomain hozzáadása (pl. `enoliking`).
A **current ip** mezőbe írd be: `192.168.2.23`, és kapcsold ki a DuckDNS automatikus
IP-frissítését. A DuckDNS a `*.enoliking.duckdns.org` neveket is erre az IP-re oldja fel, így
minden olyan eszközön működnek a nevek, amelynek a DNS-e nem szűri ki a privát IP-t tartalmazó
válaszokat. Ehhez nem kell sem hosts fájl, sem router-beállítás. A **token** az oldal tetején
látható.

### 2. Névfeloldás (ha a nyilvános DuckDNS válasz nem jut el)
Néhány router (pl. az OpenWrt **Rebind protection**) eldobja a nyilvános DNS-ből érkező
privát IP-ket. Ilyenkor:
- **OpenWrt** (a 192.168.2.x hálózat): Network → DHCP and DNS → General → Addresses:
  `/enoliking.duckdns.org/192.168.2.23` (ez az összes `*.enoliking.duckdns.org` nevet lefedi;
  a helyi bejegyzést a rebind protection nem szűri). A rövid nevekhez külön sorok kellenek:
  `/sonarr/192.168.2.23` stb.
- **Mac a Deco mögött** (192.168.68.x): a `/etc/hosts` nem ismer wildcardot, minden nevet fel kell sorolni:
  ```
  192.168.2.23 nas.enoliking.duckdns.org jellyfin.enoliking.duckdns.org sonarr.enoliking.duckdns.org radarr.enoliking.duckdns.org bazarr.enoliking.duckdns.org prowlarr.enoliking.duckdns.org deluge.enoliking.duckdns.org
  ```

Ellenőrzés: `dig +short sonarr.enoliking.duckdns.org` vagy `ping sonarr.enoliking.duckdns.org` → `192.168.2.23`.

### 3. TrueNAS felület áthelyezése
System → General → GUI → Settings: **Web Interface HTTP Port: 81**, **HTTPS Port: 8443**,
**Web Interface HTTP → HTTPS Redirect: ki** → Save. Utána a felület a
`http://192.168.2.23:81` címen érhető el, a 80/443 port a Caddyé. **A 443-at is át kell
állítani**: ha a TrueNAS foglalja, a proxy app nem indul el (`address already in use`).

### 4. Dataset és titok
Datasets → `tank/apps` → Add Dataset: `tank/apps/proxy` (Preset: **Apps**). A TrueNAS shellben:
```bash
sudo install -m 600 /mnt/tank/apps/homeflix/proxy/caddy.env.example /mnt/tank/apps/proxy/caddy.env
sudo nano /mnt/tank/apps/proxy/caddy.env    # DOMAIN=enoliking.duckdns.org, DUCKDNS_TOKEN=...
```
A token csak ebben a fájlban van, a repóba nem kerül. A `data/` és a `config/` mappa első indításkor jön létre.

### 5. App telepítése
Apps → Discover Apps → ⋮ → **Install via YAML**, Name: `proxy`, tartalom:
```yaml
include:
  - /mnt/tank/apps/homeflix/proxy/compose.yml
```
A Caddy image a NAS-on épül (a hivatalos image-ben nincs DuckDNS plugin), ezért az első
indítás és minden **Update / Redeploy** 1-2 percig tart. Közben a legfrissebb Caddy 2 épül be.
Az első tanúsítvány kb. 1 perc múlva lesz kész. Napló: Apps → proxy → Logs. A sikeres kérés
után ez jelenik meg: `certificate obtained successfully`.

A [Caddyfile](proxy/Caddyfile) szerkesztése után: `git pull`, majd az app **Redeploy**. Új
szolgáltatás felvételéhez a Caddyfile-ba kell egy új `@név host …` / `handle` blokk, a
routerbe pedig nem kell semmi (a wildcard mindent lefed).

Az arr szolgáltatások egymás közti kapcsolatai (`deluge:8112`, `radarr:7878` stb., a közös
`ix-arr_default` hálózaton) maradnak a régiek, a proxy csak a böngészőnek kell.

## Lokális futtatás
```bash
cp env.example .env   # útvonalak, PUID/PGID igazítása
docker compose up -d  # mindkét app (a gyökér compose.yml include-olja őket)
```

## Teendő
- A régi Jellyfin config átvitele a `media-server` alól a TrueNAS-ra
  (`/mnt/tank/apps/jellyfin/config`): felhasználók, megnézett részek.
  Nem kerül a gitbe.
- Gluetun VPN a Deluge elé (külön `arr/vpn.yml`, később).
