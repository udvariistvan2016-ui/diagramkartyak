# Diagramkártya 03 · 3D hálózat

> Hálózati ábra térben: pontok = termékkategóriák, vonalak = milyen gyakran kerülnek egy kosárba. Erőmodelles elrendezés, forgatható, kijelöléssel, címkeütközés-kezeléssel. Egy HTML-fájl, Canvas 2D saját 3D-vetítéssel, külső könyvtár nélkül. Ez az md a HTML-diagramkártya teljes információs csomagja.
> Készítette: Udvari István, Data Analyst, Claude-dal (Fable 5.2 + Opus 5.5) · 2026. 11. 10. · Előzmény: „Ábratípusok · haladó galéria v2 (Fable)”, 3. ábra.

## 1. Mit mutat

- **Példa:** 30 termékkategória 6 termékkörben (Reggeli, Édesség/üdítő, Friss, Bor és sajt, Tészta/szósz, Háztartás); él súlya = 1 000 kosárból hányban szerepelnek együtt. Kitalált adat.
- **Vonal:** vastagság = súly; csoporton belül csoportszínű, csoportok között világosszürke (keresztértékesítési lehetőség).
- **Gömb:** mérete az összes kapcsolat erejével nő, színe a termékkör.
- **Közelség = összetartozás**, de a távolság nem mérhető le pontosan; a tengelyeknek nincs jelentése.

### Mikor jó
- Kosárelemzés nagyobb választéknál (kb. 15–80 kategória); koalíciós partnerhálózat, kampányok közös célcsoportja, csatornák közötti átjárás.
- Workshop, nyitódia: élőben forgatva és kijelölve.

### Mikor nem
- 10–12 elemig síkbeli hálózat; egy termék párjaihoz rendezett sávdiagram; pontos összevetéshez mátrix vagy táblázat; ~150 pont fölött már térben is összefolyik.

### Eltérés a Fable-referenciától
Ugyanaz az erőmodell és adat. Újdonságok:
- címkeütközés-kezelés, sötét körvonalas felirat;
- koppintással rögzíthető kijelölés, termékválasztó, termékkör-szűrő, minimális erősség csúszka;
- paletta, pontossági sor;
- CSS-képpontos (mobilon is olvasható) rajz.

## 2. Hogyan készül (6 lépés)

1. **Gráf:** csomópontok + súlyozott élek; gömbsúly = élsúlyok összege.
2. **Erőmodell 3D-ben:**
   - taszítás `0.012 / (d² + 0.01)`;
   - rugó: nyugalmi hossz `0.75 − w/250`, merevség `0.012·(0.4 + w/80)`;
   - középre húzás 0,004, csillapítás 0,82;
   - 400 lépés előre, utána 1/képkocka, amíg a legnagyobb sebesség > 0,0004.
3. **Vetítés:** `rotX(pitch)·rotY(yaw)`, normálás a legtávolabbi pontra (1,55), `t = 5.2/(5.2 − z)`; a vetített befoglaló téglalap simítva (0,06/képkocka) kitölti a vásznat (margó 28/34 px).
4. **Rajz:** élek (mélységgel halványítva), gömbök hátulról előre, címkék a végén ütközéskezeléssel.
5. **Interakció:** húzás = forgatás; rámutatás/koppintás = fókusz (gömb + szomszédai); termékválasztó, csoportszűrő, min. erősség (csak megjelenítés).
6. **Ellenőrzés:** kapcsolt vs. nem kapcsolt párok átlagos távolságának aránya.

## 3. Adatbemenet

```json
{
  "weightLabel": "1 000 kosárból ennyiben együtt",
  "groups": ["Reggeli", "Édesség, üdítő", "Friss", "Bor és sajt", "Tészta, szósz", "Háztartás"],
  "nodes": [ { "label": "Kávé", "group": 0 }, { "label": "Tej", "group": 0 } ],
  "edges": [ { "a": 0, "b": 1, "w": 62 } ]
}
```

```sql
-- T-SQL, példa táblanevekkel: kategóriapárok 1 000 kosárra
WITH k AS (
  SELECT DISTINCT i.BasketId, p.Category
  FROM dbo.BasketItems i JOIN dbo.Products p ON p.ProductId = i.ProductId
  WHERE i.TxDate >= '2026-07-01' AND i.TxDate < '2026-10-01'
), n AS (SELECT COUNT(DISTINCT BasketId) AS db FROM k)
SELECT a.Category AS a, b.Category AS b, 1000.0 * COUNT(*) / MAX(n.db) AS w
FROM k a JOIN k b ON b.BasketId = a.BasketId AND a.Category < b.Category
CROSS JOIN n
GROUP BY a.Category, b.Category
HAVING COUNT(*) >= 100;
```

## 4. Paletták

A színek sorban rendelődnek a csoportokhoz; az „Egyéni” csoportonként egy színválasztót ad.

| Paletta | Színek | Mikor |
|---|---|---|
| Nitro (Fable-referencia) | `#fcaf17` `#f0643c` `#7ccf8a` `#c79bdc` `#4db5dc` `#b8c2cf` | Nitro-anyag sötét színpadon; a Fable-galéria színei. |
| Nitro Design System | `#6cbbdd` `#fcaf17` `#e8eef2` `#f07a4a` `#8496ac` `#b8c2cf` | A Design System chart-1…6 sötét módú értékei; hat csoportnál az 5–6. már közel esik egymáshoz. |
| Okabe–Ito | `#e69f00` `#56b4e9` `#009e73` `#f0e442` `#0072b2` `#d55e00` `#cc79a7` | Színtévesztő-barát; ha a közönség nem ismert, vagy ügyfélnek megy. |
| Tableau 10 | `#4e79a7` `#f28e2b` `#e15759` `#76b7b2` `#59a14f` `#edc948` `#b07aa1` | Semleges, ismerős üzleti paletta; arculat nélküli anyagba. |
| Egyéni | csoportonként 1 szín | Ügyfél-arculat, kampányszín. |

## 5. Specifikáció

| Elem | Előírás |
|---|---|
| Technológia | Egy HTML-fájl, Canvas 2D saját 3D-vetítéssel, vanilla JS, nincs könyvtár/CDN/font-link. CSS-képpontos rajz, magasság `clamp(380px, 58vw, 600px)`, élesség `min(devicePixelRatio, 2)`. |
| Gömb | sugár `(4 + 0.6·√súly) · t · clamp(W/900, 0.6, 1.1) · clamp(s₀/230, 0.6, 1.2)`; gradiens fehér → csoportszín → 45%. |
| Él | csoporton belül csoportszín, között #E8EEF2; alfa `(0.2 + w/140)·mélység`, mélység `clamp(0.55 + 0.22·(z₁+z₂), 0.2, 1)`; vastagság `(0.6 + w/22)·s/s₀·méretszorzó`; halványítva 0,05. |
| Címkék | Kötelező ütközéskezelés: kiemelt → szomszédai → elölről hátra; fókuszban 4 helyjelölt (alul, felül, jobbra, balra), egyébként csak alul, átfedő kimarad; fókusz nélkül csak z > −0,9. Fehér, 3 px #141926 körvonal, 11–13 px. |
| Interakció | Húzás lendülettel (0,94); rámutatás sugár + 8 px; koppintás (< 4 px elmozdulás) rögzít, üres helyre töröl; fókuszon kívül 0,18 alfa; lassú forgás 0,0025 rad/képkocka. |
| Alapnézet | yaw 0,4, pitch 0,25; pitch ±1,3. |
| Ellenőrzés | kapcsolt ÷ nem kapcsolt párok átlagos távolsága, kiírva. |
| Elérhetőség | `prefers-reduced-motion`: nincs forgás és lendület; termékválasztó billentyűzettel; rajz csak láthatóan. |

### API
```js
const n = Net3D.mount(canvas, data, { palette: 'nitro', tip: tipElem, onFocus: info => {}, onPalette: (colors, groups) => {} });
n.select(index | null);  n.setGroup(index | null);  n.setMinWeight(30);  n.setAuto(false);  n.setPalette('okabeIto' | ['#…', …]);  n.reset();
n.stats();   // { ratio, crossTop: [[a, b, w], …], hub: [index, súly] }
```
A canvas szülője `position: relative` legyen, benne a `.tip` elem. A CSS a HTML-kártyában található.

### Elfogadási ellenőrzőlista
1. Egyetlen címke sem fed át másikat, bármilyen forgatásnál.
2. Kijelöléskor az infósor a 4 legerősebb partnert sorolja, és ezek egyeznek az élekkel.
3. A min. erősség csúszka csak a vonalakat szűri, a pontok nem ugranak.
4. 360 px szélességen olvasható címkék, koppintással kijelölés, függőleges görgetés működik.
5. Palettaváltáskor gömbök, belső vonalak és szűrőgombok együtt váltanak; a konzol hibamentes.

### Buktatók
- **Népszerűségi torzítás:** gyakori termékek mindennel erősen kapcsolódnak; a „meglepő párokhoz” lift kell: `P(A és B) / (P(A)·P(B))`.
- **Ritka párok:** 100 kosár alatt zajos; szűrd.
- **Nem egyedi elrendezés:** rögzített mag; a tengelyeknek nincs jelentése.
- **Teljesítmény:** n² taszítás; ~300 pontig jó, fölötte Barnes–Hut vagy előre számolt elrendezés.

## 6. Prompt (újragenerálás más adattal)

```text
Készíts egyetlen, önálló HTML-fájlt (külső könyvtár, CDN és font-link nélkül), világos és sötét móddal, egy 3D hálózati ábrával a mellékelt diagramkártya specifikációja és core-kódja (Net3D.mount) alapján. A core-t változtatás nélkül használd.

Adat: [ÍRD BE: mi egy pont, pl. termékkategória / partner / kampány], csoportok: [pl. termékkörök], él: [mi köti össze, mértékegység; darabszám vagy lift]. Az adat: [JSON vagy CSV ide, vagy: „találj ki következetes mintaadatot, és jelöld kitaláltnak”].
Paletta: [Nitro / Nitro DS / Okabe–Ito / Tableau / egyéni: #xxxxxx, …].
Arculat a lap többi részén: [Nitro / ügyfél neve és színei / semleges].

Elvárások:
- Erőmodelles 3D elrendezés, egérrel forgatható; gömbméret = összes kapcsolat ereje, vonalvastagság = él súlya; csoporton belüli él csoportszínű, csoportok közötti világosszürke.
- Címkeütközés-kezelés: egy címke se fedjen át másikat.
- Rámutatás és koppintás: a pont és szomszédai maradnak kiemelve, infósor a 4 legerősebb partnerrel. Termékválasztó, csoportszűrő, minimális erősség csúszka, palettaválasztó, alapnézet gomb.
- Cím, alcím, az adatból számolt egymondatos megállapítás, pontossági sor (kapcsolt vs. nem kapcsolt párok távolsága), forrássor. Számok szóközös ezres tagolással.
- Telefonon is működjön (CSS-képpontos rajz), prefers-reduced-motion esetén ne forogjon magától, rajzoljon csak, ha látszik.
```

## 7. Core-kód

```js
/* ===== 3D hálózat · core (Canvas 2D + saját 3D-vetítés, függőség nélkül) ===== */
const Net3D = (() => {
  'use strict';
  const PALETTES = {
    nitro:    { name: 'Nitro (Fable-referencia)', colors: ['#fcaf17', '#f0643c', '#7ccf8a', '#c79bdc', '#4db5dc', '#b8c2cf'], use: 'Nitro-anyag sötét színpadon; a Fable-galéria színei.' },
    nitroDS:  { name: 'Nitro Design System', colors: ['#6cbbdd', '#fcaf17', '#e8eef2', '#f07a4a', '#8496ac', '#b8c2cf'], use: 'A Design System chart-1…6 sötét módú értékei; hat csoportnál az 5–6. már közel esik egymáshoz.' },
    okabeIto: { name: 'Okabe–Ito', colors: ['#e69f00', '#56b4e9', '#009e73', '#f0e442', '#0072b2', '#d55e00', '#cc79a7'], use: 'Színtévesztő-barát; ha a közönség nem ismert, vagy ügyfélnek megy.' },
    tableau:  { name: 'Tableau 10', colors: ['#4e79a7', '#f28e2b', '#e15759', '#76b7b2', '#59a14f', '#edc948', '#b07aa1'], use: 'Semleges, ismerős üzleti paletta; arculat nélküli anyagba.' }
  };
  const TAU = Math.PI * 2, clamp = (v, a, b) => Math.max(a, Math.min(b, v));
  const calm = matchMedia('(prefers-reduced-motion:reduce)').matches;
  const fmtInt = n => String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, ' ');
  const hex = h => [1, 3, 5].map(i => parseInt(h.slice(i, i + 2), 16));
  const rgb = a => 'rgb(' + a.map(v => Math.round(v)).join(',') + ')';
  function rng(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
  // forgatás: rotX(pitch)·rotY(yaw), 3×3
  const rot = (yaw, pitch) => { const cy = Math.cos(yaw), sy = Math.sin(yaw), cp = Math.cos(pitch), sp = Math.sin(pitch);
    return p => { const x = cy * p[0] + sy * p[2], z = -sy * p[0] + cy * p[2]; return [x, cp * p[1] - sp * z, sp * p[1] + cp * z]; }; };

  // ERŐMODELL: egy lépés; visszaadja a legnagyobb sebességet
  function relax(N, E) {
    for (let a = 0; a < N.length; a++) for (let b = a + 1; b < N.length; b++) { const p = N[a], q = N[b], dx = q.x - p.x, dy = q.y - p.y, dz = q.z - p.z, d2 = dx * dx + dy * dy + dz * dz + .01, f = .012 / d2, d = Math.sqrt(d2);
      p.vx -= dx / d * f; p.vy -= dy / d * f; p.vz -= dz / d * f; q.vx += dx / d * f; q.vy += dy / d * f; q.vz += dz / d * f; }
    for (const e of E) { const p = N[e.a], q = N[e.b], dx = q.x - p.x, dy = q.y - p.y, dz = q.z - p.z, d = Math.hypot(dx, dy, dz) + .001, f = (d - (.75 - e.w / 250)) * .012 * (.4 + e.w / 80);
      p.vx += dx / d * f; p.vy += dy / d * f; p.vz += dz / d * f; q.vx -= dx / d * f; q.vy -= dy / d * f; q.vz -= dz / d * f; }
    let vmax = 0;
    for (const p of N) { p.vx -= p.x * .004; p.vy -= p.y * .004; p.vz -= p.z * .004; p.vx *= .82; p.vy *= .82; p.vz *= .82; p.x += p.vx; p.y += p.vy; p.z += p.vz; vmax = Math.max(vmax, Math.abs(p.vx), Math.abs(p.vy), Math.abs(p.vz)); }
    return vmax;
  }

  function mount(cv, data, opt = {}) {
    const c = cv.getContext('2d'), FONT = getComputedStyle(cv).fontFamily || 'Verdana,sans-serif', R = rng(opt.seed ?? 3);
    const N = data.nodes.map(n => ({ ...n, x: R() * 2 - 1, y: R() * 2 - 1, z: R() * 2 - 1, vx: 0, vy: 0, vz: 0, w: 0, nb: [] }));
    const E = data.edges; E.forEach(e => { N[e.a].w += e.w; N[e.b].w += e.w; N[e.a].nb.push([e.b, e.w]); N[e.b].nb.push([e.a, e.w]); });
    N.forEach(n => n.nb.sort((x, y) => y[1] - x[1]));
    for (let i = 0; i < 400; i++) relax(N, E);
    let moving = true, colors = null, sel = null, hov = null, grp = null, minW = 0, auto = !calm;
    const o = { yaw: .4, pitch: .25, vy: 0, vp: 0, drag: false };
    let mx = -1, my = -1, down = null;

    const setPalette = p => { const base = Array.isArray(p) ? p : PALETTES[p].colors; colors = data.groups.map((_, i) => base[i % base.length]); opt.onPalette && opt.onPalette(colors, data.groups); };
    const pos = e => { const r = cv.getBoundingClientRect(); mx = e.clientX - r.left; my = e.clientY - r.top; };
    cv.addEventListener('pointerdown', e => { pos(e); down = [e.clientX, e.clientY, 0]; o.drag = true; o.lx = e.clientX; o.ly = e.clientY; try { cv.setPointerCapture(e.pointerId); } catch (_) {} });
    cv.addEventListener('pointermove', e => { pos(e); if (!o.drag) return; const dx = e.clientX - o.lx, dy = e.clientY - o.ly; down[2] += Math.abs(dx) + Math.abs(dy);
      if (down[2] < 4) return; o.vy = dx * .006; o.vp = dy * .006; o.lx = e.clientX; o.ly = e.clientY; o.yaw += o.vy; o.pitch = clamp(o.pitch + o.vp, -1.3, 1.3); });
    const up = e => { if (o.drag && down && down[2] < 4) { pos(e); const h = pick(); select(h); } o.drag = false; down = null; };
    cv.addEventListener('pointerup', up); cv.addEventListener('pointercancel', () => { o.drag = false; down = null; });
    cv.addEventListener('pointerleave', () => { mx = -1; hov = null; });
    let vis = false; new IntersectionObserver(es => vis = es[0].isIntersecting, { rootMargin: '80px' }).observe(cv);

    let PR = [], W = 0, H = 0, s0 = 0, cx = 0, cy = 0, mScale = 1;
    // vetítés + illesztés: a vetített befoglaló téglalap simítva tölti ki a vásznat (margó 28 px, alul 40 a címkéknek)
    function project() {
      const f = rot(o.yaw, o.pitch), ext = Math.max(...N.map(p => Math.hypot(p.x, p.y, p.z))), k = 1.55 / ext;
      mScale = clamp(W / 900, .6, 1.1);
      const Q = N.map(p => { const q = f([p.x * k, p.y * k, p.z * k]), t = 5.2 / (5.2 - q[2]); return [q[0] * t, -q[1] * t, q[2], t]; });
      const xs = Q.map(q => q[0]), ys = Q.map(q => q[1]), x0 = Math.min(...xs), x1 = Math.max(...xs), y0 = Math.min(...ys), y1 = Math.max(...ys);
      const ts = Math.min((W - 56) / (x1 - x0), (H - 68) / (y1 - y0)), tcx = (x0 + x1) / 2, tcy = (y0 + y1) / 2, a = s0 ? .06 : 1;
      s0 += (ts - s0) * a; cx += (tcx - cx) * a; cy += (tcy - cy) * a;
      PR = Q.map((q, i) => ({ x: W / 2 + (q[0] - cx) * s0, y: (H - 12) / 2 + (q[1] - cy) * s0, z: q[2], s: q[3], r: (4 + .6 * Math.sqrt(N[i].w)) * q[3] * mScale * clamp(s0 / 230, .6, 1.2) }));
    }
    function pick() { if (mx < 0) return null; let b = 1e9, h = null; PR.forEach((p, i) => { const d = Math.hypot(p.x - mx, p.y - my); if (d < p.r + 8 && d < b && (grp == null || N[i].group === grp)) { b = d; h = i; } }); return h; }
    function select(i) { sel = i; opt.onFocus && opt.onFocus(info(i)); }
    function info(i) { if (i == null) return null; const n = N[i]; return { index: i, label: n.label, group: data.groups[n.group], weight: n.w, top: n.nb.slice(0, 4).map(([j, w]) => ({ label: N[j].label, w })) }; }

    function frame() {
      requestAnimationFrame(frame); if (!vis) return;
      const d = Math.min(devicePixelRatio || 1, 2); W = cv.clientWidth; H = cv.clientHeight;
      if (cv.width !== Math.round(W * d) || cv.height !== Math.round(H * d)) { cv.width = Math.round(W * d); cv.height = Math.round(H * d); }
      c.setTransform(d, 0, 0, d, 0, 0);
      if (moving) moving = relax(N, E) > .0004;
      if (!o.drag) { const k = calm ? 0 : .94; o.vy *= k; o.vp *= k; o.yaw += o.vy; o.pitch = clamp(o.pitch + o.vp, -1.3, 1.3); }
      project();
      const nh = o.drag ? null : pick(); if (nh !== hov) { hov = nh; opt.onFocus && opt.onFocus(info(hov ?? sel)); }
      const focus = hov ?? sel;
      if (auto && focus == null && !o.drag) o.yaw += .0025;
      // aktív halmaz
      const act = new Set();
      if (focus != null) { act.add(focus); N[focus].nb.forEach(([j, w]) => { if (w >= minW) act.add(j); }); }
      else N.forEach((n, i) => { if (grp == null || n.group === grp) act.add(i); });
      const on = i => act.has(i);
      // háttér
      const bg = c.createRadialGradient(W / 2, H * .45, 30, W / 2, H / 2, Math.max(W, H) * .7); bg.addColorStop(0, '#2b3552'); bg.addColorStop(1, '#141926'); c.fillStyle = bg; c.fillRect(0, 0, W, H);
      // élek
      c.lineCap = 'round';
      for (const e of E) { if (e.w < minW) continue; const a = PR[e.a], b = PR[e.b], lit = focus != null ? (e.a === focus || e.b === focus) : on(e.a) && on(e.b);
        const depth = clamp(.55 + (a.z + b.z) * .22, .2, 1), same = N[e.a].group === N[e.b].group;
        c.globalAlpha = (lit ? .2 + e.w / 140 : .05) * depth; c.strokeStyle = same ? colors[N[e.a].group] : '#e8eef2';
        c.lineWidth = (.6 + e.w / 22) * (a.s + b.s) / 2 * mScale * clamp(s0 / 230, .6, 1.2); c.beginPath(); c.moveTo(a.x, a.y); c.lineTo(b.x, b.y); c.stroke(); }
      // gömbök hátulról előre
      const order = N.map((_, i) => i).sort((a, b) => PR[a].z - PR[b].z);
      for (const i of order) { const p = PR[i], col = colors[N[i].group], cc = hex(col);
        c.globalAlpha = on(i) ? 1 : .18;
        const gr = c.createRadialGradient(p.x - p.r * .35, p.y - p.r * .4, p.r * .1, p.x, p.y, p.r); gr.addColorStop(0, '#fff'); gr.addColorStop(.25, col); gr.addColorStop(1, rgb(cc.map(v => v * .45)));
        c.fillStyle = gr; c.beginPath(); c.arc(p.x, p.y, p.r, 0, TAU); c.fill();
        if (i === focus) { c.globalAlpha = 1; c.strokeStyle = '#fff'; c.lineWidth = 2; c.stroke(); } }
      // címkék ütközéskezeléssel
      c.globalAlpha = 1; c.textAlign = 'center'; c.textBaseline = 'top'; c.lineJoin = 'round';
      const cand = [...order].reverse().filter(i => on(i) && (focus != null || grp != null || PR[i].z > -.9));
      if (focus != null) { cand.splice(cand.indexOf(focus), 1); cand.unshift(focus); }
      const boxes = [], fs = W < 560 ? 11 : 12;
      const hit = bx => bx[0] < 2 || bx[0] + bx[2] > W - 2 || bx[1] < 2 || bx[1] + bx[3] > H - 2 || boxes.some(b => bx[0] < b[0] + b[2] && b[0] < bx[0] + bx[2] && bx[1] < b[1] + b[3] && b[1] < bx[1] + bx[3]);
      for (const i of cand) { const p = PR[i], big = i === focus, f = (big ? 13 : fs), must = focus != null;
        c.font = (big ? '700 ' : '') + f + 'px ' + FONT; const tw = c.measureText(N[i].label).width, bw = tw + 4, bh = f + 3;
        // helyjelöltek: alul, felül, jobbra, balra (fókuszban mind a négyet kipróbálja, egyébként csak az alsót)
        const opts = [[p.x - bw / 2, p.y + p.r + 2], [p.x - bw / 2, p.y - p.r - 2 - bh], [p.x + p.r + 4, p.y - bh / 2], [p.x - p.r - 4 - bw, p.y - bh / 2]].slice(0, must ? 4 : 1);
        const at = opts.map(q => [q[0], q[1], bw, bh]).find(bx => !hit(bx)); if (!at) continue;
        boxes.push(at); c.textAlign = 'left'; c.strokeStyle = '#141926'; c.lineWidth = 3; c.strokeText(N[i].label, at[0] + 2, at[1] + 1);
        c.fillStyle = focus == null && grp == null ? (p.z > 0 ? '#fff' : '#b8c2cf') : '#fff'; c.fillText(N[i].label, at[0] + 2, at[1] + 1); }
      // tooltip
      const tip = opt.tip;
      if (tip) { if (hov != null) { const n = N[hov], p = PR[hov];
          tip.innerHTML = '<b>' + n.label + '</b>' + data.groups[n.group] + ' · összes kapcsolat ereje: ' + fmtInt(n.w);
          tip.style.display = 'block'; tip.style.transform = 'translate(' + clamp(p.x + p.r + 10, 4, W - tip.offsetWidth - 4) + 'px,' + clamp(p.y - 44, 4, H - 50) + 'px)'; }
        else tip.style.display = 'none'; }
    }
    function stats() {
      const L = new Set(E.map(e => Math.min(e.a, e.b) + '_' + Math.max(e.a, e.b))); let sl = 0, nl = 0, su = 0, nu = 0;
      for (let a = 0; a < N.length; a++) for (let b = a + 1; b < N.length; b++) { const d = Math.hypot(N[a].x - N[b].x, N[a].y - N[b].y, N[a].z - N[b].z); if (L.has(a + '_' + b)) { sl += d; nl++; } else { su += d; nu++; } }
      const cross = E.filter(e => N[e.a].group !== N[e.b].group).sort((x, y) => y.w - x.w).slice(0, 3).map(e => [N[e.a].label, N[e.b].label, e.w]);
      const hub = N.reduce((b, n, i) => n.w > N[b].w ? i : b, 0);
      return { ratio: (su / nu) / (sl / nl), crossTop: cross, hub: [N[hub].label, N[hub].w] };
    }
    setPalette(opt.palette || 'nitro'); requestAnimationFrame(frame);
    return { select, setGroup: g => { grp = g; sel = null; opt.onFocus && opt.onFocus(null); }, setMinWeight: w => minW = w, setAuto: b => auto = b && !calm,
      setPalette, reset: () => { o.yaw = .4; o.pitch = .25; o.vy = o.vp = 0; select(null); grp = null; }, stats };
  }
  return { mount, PALETTES, fmtInt };
})();
```
