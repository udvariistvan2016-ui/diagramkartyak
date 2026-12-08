# Diagramkártya 01 · Domborzati hőtérkép

> Egyetlen HTML-fájlban futó, forgatható 3D domborzat, amely torzításmentes 2D hőtérképpé lapul (sima vagy hagyományos cellás változatban). Kézzel írt WebGL 1, külső könyvtár nélkül. Ez az md a HTML-diagramkártya teljes információs csomagja: emberi leírás, specifikáció, adatszerződés, prompt és a teljes core-kód.
> Készítette: Udvari István, Data Analyst, Claude-dal (Fable 5.2 + Opus 5.5) · 2026. 11. 10. · Előzmény: „3D példák · Fable-változat”, 4. jelenet.

## 1. Mit mutat

- **Példa:** e-mail-nyitások a hét napja (sorok) × a nap órája (oszlopok) szerint, 3 hónap összesítve, helyi idő (Budapest). Kitalált mintaadat, kiküldések: kedd 10:00, csütörtök 18:00.
- **Magasság és szín = ugyanaz az érték.** Harmadik adatdimenzió nincs, a domborzat csak a mintázat alakját teszi láthatóvá.
- **Szintvonal:** 10 szint, minden ötödik erősebb (a csúcs 50%-a és 100%-a).
- **Három nézet:**
  1. *3D domborzat:* forgatható, a forma megértéséhez.
  2. *Sima hőtérkép:* felülnézet, interpolált átmenettel.
  3. *Cellás hőtérkép:* hagyományos, cellánként egy szín, a nyers értékből.
- **Számok kapcsoló:** a két 2D nézetben cellánként kiírja a nyers értéket, vagy eltünteti.

### Mikor jó
- Két rendezett vagy ciklikus tengely (nap × óra, hónap × nap, hét × óra) sűrűsége.
- Ha a mintázat alakja az üzenet: kiküldés utáni hullám, esti csúcs, hétvégi eltolódás.
- Nyitódia, workshop, riport címlapábra; élőben forgatva.

### Mikor nem
- Pontos összehasonlításhoz 3D-ben: a perspektíva torzít, a hátsó sorokat a csúcsok takarják. Ilyenkor a cellás nézet kell.
- Kategóriás tengelynél (kampány × csatorna): a sima átmenet ott hamis köztes értéket mutat. Csak a cellás nézetet használd.
- Kevés adatnál (cellánként < ~30 esemény): a zaj hegyeket rajzol.
- Nyomtatott, statikus anyagban: ott a cellás nézet képe kell.

## 2. Hogyan készül (6 lépés)

1. **Rács:** R × C cella (példa: 7 × 24), a maximumra normálva (0…1).
2. **Sima mező:** Catmull–Rom bikubikus interpoláció a 4 × 4 szomszéd cellából. Ciklikus tengelyen modulo-indexelés (23 óra → 0 óra, vasárnap → hétfő), clamp 0…1.
3. **Háló:** cellánként 6 × 6 alosztás. Csúcsonként: pozíció, érték, gradiens (a normálhoz), cellakoordináta. Talapzat-fal a 4 élen.
4. **Shader:**
   - A szín egy 256 × 1-es palettatextúrából jön. A cellás nézetben egy R × C-s adattextúrából (NEAREST), cellánként a nyers értékkel.
   - Fény: Lambert.
   - Szintvonal és cellarács `fwidth`-tel, képernyőn 1 px vastagon.
5. **Kamera és lapítás:** húzásra forog lendülettel, elengedve visszatér az alapnézetbe. 2D nézetben a magasság és a fény 0-ra animálódik, a kamera pontosan felülre áll. A cellás nézetbe a színforrás áttűnéssel vált.
6. **Feliratok:** tengely- és értékcímkék HTML-ként, 3D-ből vetítve. A tooltip a legközelebbi cellaközépet keresi, és mindig a nyers értéket írja.

## 3. Adatbemenet

```json
{
  "unit": "nyitás",
  "rows": ["Hétfő","Kedd","Szerda","Csütörtök","Péntek","Szombat","Vasárnap"],
  "rowsShort": ["H","K","Sze","Cs","P","Szo","V"],
  "cols": ["0","1","…","23"],
  "values": [[12, 8, "…"], "…"],
  "wrap": [true, true]
}
```
`values`: rows × cols mátrix, a hiányzó cella értéke 0. `wrap`: [sorok, oszlopok] ciklikusak-e. `rowsShort`: opcionális, 560 px alatt ez jelenik meg.

```sql
-- T-SQL, példa táblanévvel
SET DATEFIRST 1;                       -- hétfő = 1
WITH e AS (
  SELECT CAST(OpenedAt AT TIME ZONE 'UTC'
         AT TIME ZONE 'Central Europe Standard Time' AS datetime2) AS t
  FROM   dbo.EmailOpenEvents
  WHERE  OpenedAt >= '2026-07-01' AND OpenedAt < '2026-10-01'
    AND  IsMachineOpen = 0               -- ha az ESP jelöli
)
SELECT DATEPART(weekday, t) AS nap, DATEPART(hour, t) AS ora, COUNT(*) AS db
FROM e GROUP BY DATEPART(weekday, t), DATEPART(hour, t);
```

## 4. Paletták

A paletta adat (`Terrain.PALETTES`): színpontok listája, egyenletes közzel. Az „Egyéni” paletta három tetszőleges színből épít skálát, például egy ügyfél arculatából.

| Paletta | Színpontok | Mikor |
|---|---|---|
| Nitro mélység | `#21406a` `#007899` `#fcaf17` | Nitro-anyag, sötét színpadon; ez a Fable-referencia skálája. |
| Nitro hő | `#ffffff` `#fcaf17` `#d84b13` | A Nitro Design System szekvenciális skálája; riportba, 2D nézethez. |
| Viridis | `#440154` `#3b528b` `#21918c` `#5ec962` `#fde725` | Semleges, egyenletes világosodás: pontos olvasáshoz, bármilyen arculatba. |
| Cividis | `#00224e` `#35456c` `#666970` `#948e77` `#c8b866` `#fee838` | Színtévesztő-barát; ha a közönség nem ismert. |
| Magma | `#000004` `#3b0f70` `#8c2981` `#de4968` `#fe9f6d` `#fcfdbf` | Drámai, sötét háttérre; prezentáció, nyitódia. |
| Terep | `#1b5e20` `#7cb342` `#f4e19c` `#a1662f` `#ffffff` | Klasszikus térkép-hatás (völgy zöld, csúcs havas); játékos anyagba. |
| Szürke | `#20242c` `#f2f2f2` | Fekete-fehér nyomtatás, vagy ha egy másik színes elem a hangsúly. |
| Egyéni | 3 tetszőleges szín | Ügyfél-arculat, kampányszín. Az alsó szín legyen a legsötétebb vagy a legvilágosabb. |

## 5. Specifikáció

| Elem | Előírás |
|---|---|
| Technológia | Egy HTML-fájl, kézzel írt WebGL 1 + GLSL, vanilla JS. Nincs külső könyvtár, CDN vagy font-link. `OES_standard_derivatives`, ha elérhető. WebGL nélkül szöveges üzenet jelenik meg, az adattábla megmarad. |
| Bemenet | Lásd 3. pont. Magasság = szín = érték. |
| Interpoláció | Catmull–Rom, cellaközép = i + 0,5; ciklikus tengelyen modulo, egyébként a szélső cella ismétlése; clamp 0…1. |
| Geometria | Sík 6,4 × 3,0 egység, cellánként 6 alosztás. Max. magasság 1,7 × csúszka (0,3…2). Talapzat −0,06-ig, a palettaszín 42%-a. |
| Szín | Palettatextúra 256 × 1 (lineáris). Adattextúra R × C, LUMINANCE, NEAREST (a cellás nézethez). Áttűnés `mix(sima, cella, uCell)`. |
| Fény | Lambert, irány `normalize(-0.4, 0.8, 0.45)`, szorzó `0.55 + 0.6·dif`; 2D-ben 0. |
| Szintvonal, rács | 10 szint, minden 5. erősebb (alfa 0,6 / 0,3). Cellarács alfa 0,35, cellás nézetben 0,85, szín #0F1421. Szintvonal kikapcsolható; a cellás nézetben nincs. |
| Kamera | Perspektíva, fov 0,62 rad. Alapnézet: yaw −0,45, pitch 0,6. A távolság a sík befoglalójából számolódik. Húzás lendülettel, pitch 0,12…π/2. |
| 2D nézetek | Kötelező mindkettő. Pitch → π/2, yaw → 0, magasság → 0 (k = 0,09/képkocka, a végén pontos értékre ugrik). |
| Számok | Kapcsolóval ki- és bekapcsolható. Csak 2D-ben jelennek meg, ha a cella ≥ 30 px széles. A szín a palettaszín fényességéből adódik (< 140 → fehér). |
| Interakció | Hover/tap: cella-kiemelés + tooltip: „Nap, óra–óra+1 óra · érték · a csúcs X%-a”. Rajz csak látható állapotban. |
| Keret | Sötét színpad (#2B3552 → #141926) mindkét témában. Elemek: cím, alcím (egység, időzóna), adatból számolt megállapítás, forrássor. Ezres tagolás szóközzel, 4 jegyűnél is. |
| Elérhetőség | `prefers-reduced-motion` esetén nincs animáció. A teljes mátrix táblázatban is elérhető. |

### API
```js
const t = Terrain.mount(hostElem, data, { palette: 'nitroMelyseg', onPalette: (canvas, stops) => {} });
t.setView('3d' | '2d' | 'cells');  t.setLabels(true);  t.setPalette('viridis' | ['#…','#…','#…']);
t.setHeight(1.2);  t.setIso(false);  t.reset();
```
A host elemben egy `<canvas>` és egy `.tip` div legyen. A `.lb`, `.lb.val`, `.lb.val.w`, `.tip` és `.nogl` osztályok CSS-e a HTML-kártyában található.

### Elfogadási ellenőrzőlista
1. 2D-ben a sík pontos téglalap, a címkék a cellák közepén ülnek.
2. A cellás nézetben egy cellán belül egyetlen szín van, és ez egyezik a tooltip és a táblázat értékével.
3. A Számok kapcsoló mindkét 2D nézetben működik.
4. Palettaváltáskor a felület, a jelmagyarázat és a címkék színe együtt vált.
5. 360 px szélességen nincs vízszintes görgetés, függőleges húzásra a lap görgethető.
6. A konzol hibamentes; WebGL nélkül az üzenet jelenik meg.

### Buktatók
- **Időzóna:** az ESP-k UTC-ben naplóznak. Konvertálás nélkül a térkép 1–2 órával elcsúszik.
- **Gépi nyitások:** az Apple Mail Privacy Protection hamis csúcsot emel a kiküldési órára. Ha az ESP jelöli ezeket, szűrd ki.
- **Paletta:** a szivárvány-skála hamis határokat rajzol. Pontos olvasáshoz a viridis vagy a cividis a biztos.
- **Normálás:** több térkép csak közös maximummal hasonlítható össze.

## 6. Prompt (újragenerálás más adattal)

```text
Készíts egyetlen, önálló HTML-fájlt (külső könyvtár, CDN és font-link nélkül), világos és sötét móddal, egy „domborzati hőtérképpel” a mellékelt diagramkártya specifikációja és core-kódja (Terrain.mount) alapján. A core-t változtatás nélkül használd.

Adat: [ÍRD BE: pl. e-mail-nyitások / belépések / vásárlások], sorok: [hét napjai], oszlopok: [0–23 óra], egység: [db], ciklikus tengelyek: [igen/nem]. Az adat: [JSON vagy CSV ide, vagy: „találj ki következetes mintaadatot, és jelöld kitaláltnak”].
Paletta: [Nitro mélység / Nitro hő / Viridis / Cividis / Magma / Terep / Szürke / egyéni: #xxxxxx, #xxxxxx, #xxxxxx].
Arculat a lap többi részén: [Nitro / ügyfél neve és színei / semleges].

Elvárások:
- Forgatható 3D domborzat (magasság = szín = érték), szintvonalakkal, talapzattal, egér alatti tooltippel (nyers érték + a csúcs %-a).
- Három nézet: 3D domborzat, sima 2D hőtérkép, hagyományos cellás hőtérkép (cellánként egy szín); animált váltás, torzításmentes felülnézet.
- Számok kapcsoló a cellánkénti értékcímkékhez. Palettaválasztó és magasság-csúszka.
- Cím, alcím (egység, időzóna), az adatból számolt egymondatos megállapítás, forrássor. Számok szóközös ezres tagolással.
- Telefonon is működjön, prefers-reduced-motion esetén ne animáljon, rajzoljon csak, ha látszik.
```

## 7. Core-kód

```js
/* ===== Domborzati hőtérkép · core (WebGL 1, függőség nélkül) ===== */
const Terrain = (() => {
  'use strict';
  const PALETTES = {
    nitroMelyseg: { name: 'Nitro mélység', stops: ['#21406a', '#007899', '#fcaf17'], use: 'Nitro-anyag, sötét színpadon; ez a Fable-referencia skálája.' },
    nitroHo:      { name: 'Nitro hő', stops: ['#ffffff', '#fcaf17', '#d84b13'], use: 'A Nitro Design System szekvenciális skálája; riportba, 2D nézethez.' },
    viridis:      { name: 'Viridis', stops: ['#440154', '#3b528b', '#21918c', '#5ec962', '#fde725'], use: 'Semleges, egyenletes világosodás: pontos olvasáshoz, bármilyen arculatba.' },
    cividis:      { name: 'Cividis', stops: ['#00224e', '#35456c', '#666970', '#948e77', '#c8b866', '#fee838'], use: 'Színtévesztő-barát; ha a közönség nem ismert.' },
    magma:        { name: 'Magma', stops: ['#000004', '#3b0f70', '#8c2981', '#de4968', '#fe9f6d', '#fcfdbf'], use: 'Drámai, sötét háttérre; prezentáció, nyitódia.' },
    terep:        { name: 'Terep', stops: ['#1b5e20', '#7cb342', '#f4e19c', '#a1662f', '#ffffff'], use: 'Klasszikus térkép-hatás (völgy zöld, csúcs havas); játékos anyagba.' },
    szurke:       { name: 'Szürke', stops: ['#20242c', '#f2f2f2'], use: 'Fekete-fehér nyomtatás, vagy ha egy másik színes elem a hangsúly.' }
  };
  const fmt = n => String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, ' '); // szóközös ezres tagolás 4 jegyűnél is
  const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
  const calm = matchMedia('(prefers-reduced-motion:reduce)').matches;

  /* --- mátrixok (oszlopfolytonos, WebGL-konvenció) --- */
  const M4 = {
    persp(f, a, n, r) { const t = 1 / Math.tan(f / 2); return [t/a,0,0,0, 0,t,0,0, 0,0,(r+n)/(n-r),-1, 0,0,2*r*n/(n-r),0]; },
    mul(a, b) { const o = new Array(16); for (let c = 0; c < 4; c++) for (let r = 0; r < 4; r++) { let s = 0; for (let k = 0; k < 4; k++) s += a[k*4+r] * b[c*4+k]; o[c*4+r] = s; } return o; },
    rotX(a) { const c = Math.cos(a), s = Math.sin(a); return [1,0,0,0, 0,c,s,0, 0,-s,c,0, 0,0,0,1]; },
    rotY(a) { const c = Math.cos(a), s = Math.sin(a); return [c,0,-s,0, 0,1,0,0, s,0,c,0, 0,0,0,1]; },
    trans(x, y, z) { return [1,0,0,0, 0,1,0,0, 0,0,1,0, x,y,z,1]; },
    tp(m, p) { const [x, y, z] = p; return [m[0]*x+m[4]*y+m[8]*z+m[12], m[1]*x+m[5]*y+m[9]*z+m[13], m[2]*x+m[6]*y+m[10]*z+m[14], m[3]*x+m[7]*y+m[11]*z+m[15]]; }
  };

  /* --- sima mező: Catmull–Rom, ciklikus tengelyekkel --- */
  function field(values, wrap) {
    const R = values.length, C = values[0].length, max = Math.max(1, ...values.flat());
    const idx = (i, n, w) => w ? ((i % n) + n) % n : clamp(i, 0, n - 1);
    const at = (r, c) => values[idx(r, R, wrap[0])][idx(c, C, wrap[1])] / max;
    const cr = (p0, p1, p2, p3, t) => 0.5 * (2*p1 + (p2-p0)*t + (2*p0-5*p1+4*p2-p3)*t*t + (3*p1-p0-3*p2+p3)*t*t*t);
    // x: oszlop-koordináta 0…C, y: sor-koordináta 0…R (cellaközép = i+0,5)
    const f = (x, y) => {
      const u = x - .5, i = Math.floor(u), s = u - i, w = y - .5, j = Math.floor(w), t = w - j, row = [];
      for (let k = -1; k <= 2; k++) row.push(cr(at(j+k, i-1), at(j+k, i), at(j+k, i+1), at(j+k, i+2), s));
      return clamp(cr(row[0], row[1], row[2], row[3], t), 0, 1);
    };
    return { f, R, C, max };
  }

  /* --- háló: felület + talapzat; csúcs = [x, v, z, gx, gz, cx, cy, típus] --- */
  function mesh(fl, SX, SZ, sub) {
    const { f, R, C } = fl, nx = C*sub + 1, nz = R*sub + 1, V = [], I = [], e = .02;
    const X = cx => (cx / C - .5) * SX, Z = cy => (cy / R - .5) * SZ;
    for (let j = 0; j < nz; j++) for (let i = 0; i < nx; i++) {
      const cx = i / sub, cy = j / sub, v = f(cx, cy);
      const gx = (f(cx+e, cy) - f(cx-e, cy)) / (2*e) * C / SX, gz = (f(cx, cy+e) - f(cx, cy-e)) / (2*e) * R / SZ;
      V.push(X(cx), v, Z(cy), gx, gz, cx, cy, 0);
    }
    for (let j = 0; j < nz-1; j++) for (let i = 0; i < nx-1; i++) { const a = j*nx + i, b = a + nx; I.push(a, b, a+1, a+1, b, b+1); }
    const edge = pts => { const base = V.length / 8;
      pts.forEach(([cx, cy]) => { const v = f(cx, cy); V.push(X(cx), v, Z(cy), 0, 0, cx, cy, 1, X(cx), v, Z(cy), 0, 0, cx, cy, 2); });
      for (let k = 0; k < pts.length - 1; k++) { const a = base + k*2; I.push(a, a+1, a+2, a+2, a+1, a+3); } };
    const L = (n, fn) => Array.from({ length: n }, (_, k) => fn(k / sub));
    edge(L(nx, c => [c, R])); edge(L(nx, c => [c, 0])); edge(L(nz, r => [0, r])); edge(L(nz, r => [C, r]));
    return { V: new Float32Array(V), I: new Uint16Array(I) };
  }

  /* --- paletta → 256×1 vászon (textúra, jelmagyarázat, címkeszín) --- */
  function paletteCanvas(stops) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 1;
    const x = c.getContext('2d'), g = x.createLinearGradient(0, 0, 256, 0);
    stops.forEach((s, i) => g.addColorStop(i / (stops.length - 1), s)); x.fillStyle = g; x.fillRect(0, 0, 256, 1);
    c.px = x.getImageData(0, 0, 256, 1).data; return c;
  }
  const lumAt = (pc, v) => { const i = Math.round(clamp(v, 0, 1) * 255) * 4; return .2126*pc.px[i] + .7152*pc.px[i+1] + .0722*pc.px[i+2]; };

  const VS = `attribute vec3 aP;attribute vec2 aG,aC;attribute float aS;uniform mat4 uMVP;uniform float uH;
varying float vV,vS;varying vec3 vN;varying vec2 vC;
void main(){vV=aP.y;vC=aC;vS=aS;vN=normalize(vec3(-aG.x*uH,1.,-aG.y*uH));
float y=aS>1.5?-.06:aP.y*uH;gl_Position=uMVP*vec4(aP.x,y,aP.z,1.);}`;
  const FS = d => (d ? '#extension GL_OES_standard_derivatives : enable\n#define FW(x) fwidth(x)\n' : '#define FW(x) (x*0.+.03)\n') +
`precision mediump float;uniform sampler2D uPal,uDat;uniform float uLit,uIso,uCell;uniform vec2 uHi,uDim;
varying float vV,vS;varying vec3 vN;varying vec2 vC;
void main(){float cv=texture2D(uDat,(floor(clamp(vC,vec2(0.),uDim-.001))+.5)/uDim).r,v=mix(vV,cv,uCell);
vec3 c=texture2D(uPal,vec2(clamp(v,0.,1.)*.996+.002,.5)).rgb;
if(vS>.5){gl_FragColor=vec4(c*.42,1.);return;}
float dif=max(dot(normalize(vN),normalize(vec3(-.4,.8,.45))),0.);c*=mix(1.,.55+.6*dif,uLit);
vec3 ink=vec3(.06,.08,.13);
float f=vV*10.,d=abs(fract(f-.5)-.5)/max(FW(f),1e-4),l=floor(f+.5);
c=mix(c,ink,(1.-smoothstep(.5,1.5,d))*step(.5,l)*uIso*(mod(l,5.)<.5?.6:.3));
vec2 e=(.5-abs(fract(vC)-.5))/max(FW(vC),vec2(1e-4));c=mix(c,ink,mix(.35,.85,uCell)*(1.-smoothstep(0.,1.+.6*uCell,min(e.x,e.y))));
if(floor(vC)==uHi)c=mix(c,vec3(1.),.35);gl_FragColor=vec4(c,1.);}`;

  function mount(host, data, opt = {}) {
    const cv = host.querySelector('canvas'), tip = host.querySelector('.tip');
    let gl = null; try { gl = cv.getContext('webgl', { antialias: true, alpha: true }); } catch (_) {}
    if (!gl) { host.insertAdjacentHTML('beforeend', '<div class="nogl">Ez a böngésző vagy gép nem engedi a WebGL-t, ezért a domborzat nem jelenik meg. Az adatok a táblázatban elérhetők.</div>'); return null; }
    const deriv = gl.getExtension('OES_standard_derivatives');
    const prog = (() => { const p = gl.createProgram();
      [[gl.VERTEX_SHADER, VS], [gl.FRAGMENT_SHADER, FS(deriv)]].forEach(([t, s]) => { const sh = gl.createShader(t); gl.shaderSource(sh, s); gl.compileShader(sh);
        if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(sh)); gl.attachShader(p, sh); });
      gl.linkProgram(p); if (!gl.getProgramParameter(p, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(p)); return p; })();
    const U = n => gl.getUniformLocation(prog, n), A = n => gl.getAttribLocation(prog, n);
    const SX = 6.4, SZ = 3.0, HMAX = 1.7, V = data.values, R = V.length, C = V[0].length;
    const fl = field(V, data.wrap || [false, false]), m = mesh(fl, SX, SZ, 6);
    const bV = gl.createBuffer(); gl.bindBuffer(gl.ARRAY_BUFFER, bV); gl.bufferData(gl.ARRAY_BUFFER, m.V, gl.STATIC_DRAW);
    const bI = gl.createBuffer(); gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, bI); gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, m.I, gl.STATIC_DRAW);
    const dtex = gl.createTexture(), dat = new Uint8Array(R * C); V.forEach((r, j) => r.forEach((v, i) => dat[j*C + i] = Math.round(v / fl.max * 255)));
    gl.bindTexture(gl.TEXTURE_2D, dtex); gl.pixelStorei(gl.UNPACK_ALIGNMENT, 1);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.LUMINANCE, C, R, 0, gl.LUMINANCE, gl.UNSIGNED_BYTE, dat);
    [[gl.TEXTURE_MIN_FILTER, gl.NEAREST], [gl.TEXTURE_MAG_FILTER, gl.NEAREST], [gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE], [gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE]].forEach(([k, v]) => gl.texParameteri(gl.TEXTURE_2D, k, v));
    const tex = gl.createTexture(); let pal = null;
    const setPalette = p => { const stops = Array.isArray(p) ? p : PALETTES[p].stops; pal = paletteCanvas(stops);
      gl.bindTexture(gl.TEXTURE_2D, tex); gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, pal);
      [[gl.TEXTURE_MIN_FILTER, gl.LINEAR], [gl.TEXTURE_MAG_FILTER, gl.LINEAR], [gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE], [gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE]].forEach(([k, v]) => gl.texParameteri(gl.TEXTURE_2D, k, v));
      valDirty = true; opt.onPalette && opt.onPalette(pal, stops); };
    const st = { view: '3d', hK: 1, hS: 1, iso: 1, cell: 0, labels: true, yaw: -.45, pitch: .6, vy: 0, vp: 0, drag: false, touched: false, mx: -1, my: -1, hi: [-1, -1] };
    const DEF = { yaw: -.45, pitch: .6 };
    let valDirty = true;

    /* feliratok: tengely + érték (HTML, vetítve) */
    const mk = cls => { const d = document.createElement('div'); d.className = 'lb ' + cls; host.appendChild(d); return d; };
    const axis = data.rows.map((t, j) => ({ el: mk(''), t, s: (data.rowsShort || data.rows)[j], p: [-SX/2 - .14, 0, ((j + .5) / R - .5) * SZ], a: 'r' }))
      .concat([0, 6, 12, 18, 24].filter(h => h <= C).map(h => ({ el: mk(''), t: h + (h === 0 ? ' óra' : ''), p: [(h / C - .5) * SX, 0, SZ/2 + .2], a: 'c' })));
    let short = null;
    const vals = []; for (let j = 0; j < R; j++) for (let i = 0; i < C; i++) { const el = mk('val'); el.textContent = fmt(V[j][i]); vals.push({ el, i, j }); }
    const place = (el, q, W, H, a) => { el.style.transform = `translate(${((q[0]/q[3] + 1) / 2 * W).toFixed(1)}px,${((1 - q[1]/q[3]) / 2 * H).toFixed(1)}px) translate(${a === 'r' ? '-100%' : '-50%'},-50%)`; };

    /* egér: forgatás + kijelölés */
    host.addEventListener('pointerdown', e => { st.drag = true; st.lx = e.clientX; st.ly = e.clientY; st.moved = 0; try { host.setPointerCapture(e.pointerId); } catch (_) {} pos(e); });
    host.addEventListener('pointermove', e => { pos(e); if (!st.drag) return; const dx = e.clientX - st.lx, dy = e.clientY - st.ly; st.moved += Math.abs(dx) + Math.abs(dy);
      if (st.moved < 4) return; st.vy = dx * .006; st.vp = dy * .006; st.lx = e.clientX; st.ly = e.clientY;
      st.yaw += st.vy; st.pitch = clamp(st.pitch + st.vp, .12, Math.PI / 2); st.touched = true; });
    const up = () => st.drag = false; host.addEventListener('pointerup', up); host.addEventListener('pointercancel', up);
    host.addEventListener('pointerleave', () => { st.mx = -1; });
    const pos = e => { const r = host.getBoundingClientRect(); st.mx = e.clientX - r.left; st.my = e.clientY - r.top; };

    let vis = false; new IntersectionObserver(es => vis = es[0].isIntersecting, { rootMargin: '80px' }).observe(host);
    gl.enable(gl.DEPTH_TEST); gl.clearColor(0, 0, 0, 0);
    const near = (a, b, k) => { const n = a + (b - a) * (calm ? 1 : k); return Math.abs(n - b) < 1e-3 ? b : n; };

    function frame() {
      requestAnimationFrame(frame); if (!vis) return;
      const dpr = clamp(devicePixelRatio || 1, 1, 2), W = cv.clientWidth, H = cv.clientHeight, w = Math.round(W * dpr), h = Math.round(H * dpr);
      if (cv.width !== w || cv.height !== h) { cv.width = w; cv.height = h; } gl.viewport(0, 0, w, h);
      // állapot
      st.cell = near(st.cell, st.view === 'cells' ? 1 : 0, .12);
      if (st.view !== '3d') { if (!st.drag) { st.pitch = near(st.pitch, Math.PI / 2, .09); st.yaw = near(st.yaw, 0, .09); } st.hK = near(st.hK, 0, .09); }
      else { if (!st.touched && !st.drag) { st.pitch = near(st.pitch, DEF.pitch, .06); st.yaw = near(st.yaw, DEF.yaw, .06); }
        else if (!st.drag) { st.vy *= .94; st.vp *= .94; st.yaw += st.vy; st.pitch = clamp(st.pitch + st.vp, .12, Math.PI / 2); }
        st.hK = near(st.hK, 1, .07); }
      const uH = st.hK * st.hS * HMAX, fov = .62, asp = W / H, tf = Math.tan(fov / 2);
      const fit = Math.max((SX / 2 + .9) / (tf * asp), (SZ / 2 + .5) / tf) * (1 + .25 * st.hK);
      const mvp = M4.mul(M4.persp(fov, asp, .3, 80), M4.mul(M4.trans(.3 * (1 - st.hK), .1 * st.hK, -fit), M4.mul(M4.rotX(st.pitch), M4.rotY(st.yaw))));
      // legközelebbi cella az egérhez
      st.hi = [-1, -1];
      if (st.mx >= 0 && !(st.drag && st.moved >= 4)) { let best = 1600;
        for (let j = 0; j < R; j++) for (let i = 0; i < C; i++) { const q = M4.tp(mvp, [((i + .5) / C - .5) * SX, V[j][i] / fl.max * uH, ((j + .5) / R - .5) * SZ]);
          const x = (q[0]/q[3] + 1) / 2 * W - st.mx, y = (1 - q[1]/q[3]) / 2 * H - st.my, r = x*x + y*y; if (r < best) { best = r; st.hi = [i, j]; } } }
      if (st.hi[0] >= 0) { const [i, j] = st.hi, v = V[j][i];
        tip.innerHTML = `<b>${data.rows[j]}, ${data.cols[i]}–${+data.cols[i] + 1} óra</b>${fmt(v)} ${data.unit} · a csúcs ${Math.round(v / fl.max * 100)}%-a`;
        tip.style.display = 'block'; tip.style.transform = `translate(${clamp(st.mx + 14, 4, W - tip.offsetWidth - 4)}px,${clamp(st.my - 52, 4, H - 50)}px)`; }
      else tip.style.display = 'none';
      // rajz
      gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT); gl.useProgram(prog);
      gl.bindBuffer(gl.ARRAY_BUFFER, bV); gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, bI);
      [['aP', 3, 0], ['aG', 2, 12], ['aC', 2, 20], ['aS', 1, 28]].forEach(([n, s, o]) => { const l = A(n); if (l < 0) return; gl.enableVertexAttribArray(l); gl.vertexAttribPointer(l, s, gl.FLOAT, false, 32, o); });
      gl.uniformMatrix4fv(U('uMVP'), false, mvp); gl.uniform1f(U('uH'), uH); gl.uniform1f(U('uLit'), Math.min(st.hK * 1.2, 1));
      gl.uniform1f(U('uIso'), st.iso * st.hK * (1 - st.cell)); gl.uniform1f(U('uCell'), st.cell); gl.uniform2f(U('uDim'), C, R); gl.uniform2f(U('uHi'), st.hi[0], st.hi[1]);
      gl.activeTexture(gl.TEXTURE1); gl.bindTexture(gl.TEXTURE_2D, dtex); gl.uniform1i(U('uDat'), 1);
      gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, tex); gl.uniform1i(U('uPal'), 0);
      gl.drawElements(gl.TRIANGLES, m.I.length, gl.UNSIGNED_SHORT, 0);
      // feliratok
      if (short !== W < 560) { short = W < 560; axis.forEach(o => o.el.textContent = short && o.s ? o.s : o.t); }
      axis.forEach(o => place(o.el, M4.tp(mvp, o.p), W, H, o.a));
      const cellPx = (W - 2 * 60) / C, showVals = st.labels && st.hK < .03 && cellPx >= 30;
      vals.forEach(o => { o.el.style.display = showVals ? '' : 'none'; if (!showVals) return;
        if (valDirty) o.el.classList.toggle('w', lumAt(pal, V[o.j][o.i] / fl.max) < 140);
        place(o.el, M4.tp(mvp, [((o.i + .5) / C - .5) * SX, 0, ((o.j + .5) / R - .5) * SZ]), W, H, 'c'); });
      if (showVals) valDirty = false;
    }
    setPalette(opt.palette || 'nitroMelyseg'); requestAnimationFrame(frame);
    return {
      setView: v => { st.view = v; st.vy = st.vp = 0; st.touched = false; },
      setPalette, setHeight: k => st.hS = k, setIso: b => st.iso = b ? 1 : 0, setLabels: b => st.labels = !!b,
      reset: () => { st.touched = false; st.vy = st.vp = 0; }
    };
  }
  return { mount, PALETTES, paletteCanvas, fmt };
})();
```
