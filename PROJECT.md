# Glass Shatter Particles

> 클릭으로 유리에 금을 내면 조각마다 스테인드글라스 색이 물들고, 스페이스바로 산산조각 흩뿌린 뒤, 엔터로 다시 한 장으로 맞추는 인터랙티브 파티클 프로젝트.

---

## 1. 컨셉

유리창 한 장이 화면 중앙에 떠 있다. 마우스로 클릭하면 충격점을 중심으로 방사형 균열과 미세 균열이 퍼진다. 이 균열은 단순한 그림이 아니라 **유리를 실제로 잘라내는 절단면**이라, 그 순간부터 유리는 크기가 제각각인 다각형 조각들의 집합이 된다. 균열이 생길 때마다 각 조각은 저마다 다른 스테인드글라스 색으로 물들고, 경계에는 짙은 납선이 두른다. 유리는 겉보기에는 한 장 그대로 붙어 있다. 스페이스바를 누르면 그 조각들이 **금이 간 모양 그대로** 하나씩 떨어져 나와 사방으로 중구난방 흩날린다. 아주 큰 판유리 조각부터 손톱만 한 칩까지 섞여 날아간다. 이때 **엔터를 누르면** 흩어진 파편들이 제자리로 빨려 들어가 금이 간 하나의 유리판으로 다시 합쳐진다. 잠시 기다리면 유리는 처음 상태로 자동 복원된다. **ESC를 누르면** 흩어지거나 재조립 중이어도 금이 하나도 없는 새 유리판으로 즉시 초기화된다.

- **장르**: 제너레이티브 비주얼 / 인터랙티브 파티클 데모
- **기술 스택**: Vanilla JavaScript + Canvas 2D (외부 라이브러리 없음)
- **핵심 감각**: 유리의 투명함과 날카로움, 조각마다 번지는 스테인드글라스 색, 금이 퍼지는 긴장감, 흩어졌다가 다시 맞춰지는 재조립의 쾌감

---

## 2. 인터랙션

| 입력 | 상태 | 연출 |
| --- | --- | --- |
| **마우스 클릭** | `intact` 유지 | 클릭 지점에서 방사형 균열 + 미세 칩 균열이 퍼지고, 그 선을 따라 유리가 실제로 분할된다. 짧은 충격 플래시 + 미세한 화면 흔들림. **유리는 떨어지지 않고**, 조각이 1,800개를 넘으면 이후 클릭은 무시된다. |
| **스페이스바** | `intact` → `air` | 지금까지 금이 간 모양 그대로 조각들이 분리되어 **사방으로 중구난방** 흩어지며 회전·페이드 아웃. 동시에 유리 사이에서 **알록달록한 풍선 10~16개가 하늘로 떠오른다**. 금이 하나도 없으면 중앙에서 한 번 갈라놓고 시작한다. |
| **엔터** | `air` → `gather` → `intact` | 흩어진 파편들이 각자의 원래 위치·각도로 빨려 들어가 0.8초 만에 한 장의 유리판으로 재조립된다. 금이 간 상태 그대로 복원되어 다시 깨뜨릴 수 있다. |
| **ESC** | 모든 상태 → `intact` | **금이 하나도 없는 새 유리판**으로 즉시 초기화된다. 흩어지거나 재조립 중이어도 바로 처음 상태로 돌아간다. |
| **클릭 (흩어진 뒤)** | `air`/`gather` | 무시된다. |
| **리사이즈** | 전체 | 화면 크기에 맞춰 유리 패널과 조각을 재생성한다. |

### 상태 다이어그램

```
          click (self)
     ┌───────────────┐
     ▼               │
  intact ──space──▶ air ── enter ──▶ gather ──▶ intact
     ▲               │
     └── all faded ──┘

  ESC (어느 상태에서든) ──▶ 금 없는 새 유리판
```

---

## 3. 화면 구성

```
┌──────────────────────────────────────────┐
│                                          │
│              (배경 그라데이션)            │
│          ┌────────────────────┐          │
│          │                    │          │
│          │   유리 패널 (16:10) │          │
│          │   반투명 + 테두리   │          │
│          │   대각선 하이라이트  │          │
│          └────────────────────┘          │
│                                          │
│  CLICK 금 · SPACE 깨기 · ENTER 합치기 · ESC 초기화  │
└──────────────────────────────────────────┘
```

- 유리 패널: 화면 너비의 66%(최대 860px), 높이의 58%(최대 540px), 중앙에서 약간 위
- 하단 중앙에 조작 안내 문구를 낮은 대비로 고정

---

## 4. 시각 설계

### 4.1 파편 (Shard)

- 파편을 미리 만들지 않는다. **클릭으로 생긴 균열선이 곧 파편의 경계**다
- 조각은 삼각형 격자가 아니라 **볼록 다각형**이며, 크기가 극단적으로 갈린다
  - 방사형 균열의 각도 간격을 0.35~2.1배 가중치로 흩뜨려 넓은 부채꼴(아주 큰 조각)과 좁은 부채꼴(가느다란 조각)을 함께 만든다
  - 충격점 주변에는 짧은 미세 균열을 3개 추가해 **아주 작은 유리 칩**을 만들어낸다
  - 클릭이 누적될수록 조각이 더 잘게 나뉘어 큰 판과 작은 칩이 공존한다
- 파편별 렌더링 — **스테인드글라스**
  - 채움: 12색 팔레트(적·주황·금·연두·청록·하늘·남색·보라·자주)에서 조각 위치로 결정되는 반투명 색 `hsla(h, 58~88%, 44~62%, 0.50~0.70)`
  - 색은 조각의 중심 좌표 해시로 정해지므로, 균열로 다시 잘려도 원래 조각의 색이 그대로 이어진다
  - 경계: 짙은 남색 납선 `rgba(14, 20, 32, 0.85)`, 1.6px — 스테인드글라스의 납 프레임
  - 스펙큘러: 가장 긴 변을 따라 흰색 1.1px 선 — 빛 반사
  - 패널 전체에 대각선 광택 띠를 덧그려 유리의 투명감을 유지한다
  - 금이 없는 새 유리판일 때만 은은한 무색 유리로 그려, 색은 균열과 함께 나타난다
- 회전은 다각형의 면적 중심(centroid) 기준이며, 정점 좌표를 중심 상대 좌표로 저장해 둔다

### 4.2 크랙 (Crack)

- 클릭할 때마다 **9개의 방사형 균열**이 생긴다. 각 균열은 충격점에서 유리 경계까지 뻗는 직선 절단면이다
- 충격점 근처 조각에는 **3개의 짧은 미세 균열**을 추가로 넣어 칩을 만든다. 이 균열은 실제로 잘린 조각의 내부 구간만 그려진다
- 균열선은 그림이 아니라 조각 경계 그 자체이므로, 스페이스바를 누르면 **보이는 그대로** 분리된다
- 균열은 **영구적으로 누적**되고, 최근 클릭일수록 선명하게 그린다
- 균열은 유리 패널 영역으로 클리핑되어 화면 밖으로 뻗지 않는다
- 균열선은 납선 위에 얇고 밝은 유리 단면 하이라이트로 겹쳐 그려, 최근 균열일수록 밝게 빛난다
- 클릭 순간에만 짧은 방사형 플래시가 번지고 `shadowBlur` 발광으로 유리 단면의 빛을 표현한다

### 4.3 배경 / 유리 패널

- 배경: `#0d1522 → #04060a` 방사형 그라데이션
- 금이 가면 패널은 **조각마다 색이 다른 스테인드글라스**가 되고, 조각 경계는 납선으로 보인다
- 패널 위에 테두리 발광, 대각선 광택 띠, 좌상단 모서리 하이라이트를 덧그린다
- 균열이 누적될수록 패널 전체가 아주 옅게 뿌옇게 변한다
- 스페이스바를 누르는 순간 패널 오버레이와 균열이 사라지고 조각들만 사방으로 흩어진다
- 엔터를 누르면 흩어진 파편이 원래 자리로 돌아와 다시 한 장의 유리판이 되고, 금이 간 상태도 그대로 복원된다
- ESC를 누르면 상태와 무관하게 금이 하나도 없는 새 유리판으로 초기화된다 (균열·파편·기록 모두 삭제)

### 4.4 풍선 (Balloon)

- 스페이스바로 유리가 깨지는 순간, 패널 안쪽에서 **10~16개의 풍선**이 함께 떠오른다
- 풍선은 파편보다 크고 둥근 실루엣이라, 각진 유리 조각과 대비되어 축제 같은 느낌을 만든다
- 색은 스테인드글라스 팔레트(`GLASS_HUES`)를 그대로 재사용해 유리 조각과 색이 어우러진다
- 몸통은 세로로 긴 타원 + 방사형 그라데이션 + 흰 하이라이트, 아래에는 작은 꼭지와 곡선 끈을 그린다
- 상승 속도는 −34~−74px/s로 제각각이며, 좌우로 느리게 흔들리며 위로 떠오른다 (`sin` 기반 흔들림 + 약한 수평 드리프트)
- 화면 위로 완전히 벗어나면 사라지며, ESC·자동 복원 시 풍선도 함께 정리된다

---

## 5. 기술 설계

### 5.1 파편 생성 (균열 기반 분할)

1. 유리 패널을 나타내는 사각형 하나를 `fragments` 배열에 넣고 시작한다.
2. 클릭 지점을 중심으로 9개의 균열 각도를 만든다. 각도 간격에 0.35~2.1배 가중치를 줘 부채꼴 크기를 불규칙하게 만든다.
3. 인접한 두 균열 사이의 부채꼴을 **두 개의 반평면 교집합**으로 표현하고, 기존의 모든 볼록 다각형을 `clipPoly`(Sutherland–Hodgman)로 잘라낸다. 이렇게 하면 유리가 빈틈없이 분할된다.
4. 충격점 주변(중심 거리 130px 이내, 최대 반경 300px 이내)의 조각에 짧은 직선 절단을 3회 적용해 작은 칩을 만든다. 잘린 구간(`lineChord`)은 균열선으로 기록한다.
5. 균열선은 `cracks[]`에 누적해 그리고, 조각이 1,800개를 넘으면 추가 클릭을 무시해 계산량을 제한한다. 일반적인 클릭 7~10회까지는 충분히 누적된다.
6. 스페이스바를 누르면 `fragments`의 각 다각형을 그대로 파편 객체로 변환한다(중심, 로컬 정점, 면적). 이때 원래 중심(`hx`,`hy`)과 균열(`savedCracks`)을 함께 보관한다.
7. 엔터를 누르면 각 파편을 원래 중심·회전 0·불투명도 1로 0.8초간 이징 보간해 다시 붙인다. 완료되면 `shards`를 비우고 `savedCracks`를 복원한다.
8. ESC를 누르면 `buildPane()`으로 조각·균열·파편 기록을 모두 버리고, 금이 없는 사각형 하나만 남긴다.

### 5.2 물리 / 상태

| 상태 | 중력 | 감쇠 | 특징 |
| --- | --- | --- | --- |
| `intact` | — | — | 균열로 잘린 조각들이 제자리에 붙어 있는 상태. 클릭해도 이 상태를 유지한다 |
| `air` | 110 px/s² | 수평 0.985/프레임 | 조각 크기 그대로 분리되어 **0~360° 임의 방향**으로 140~720 px/s로 퍼짐. 큰 조각은 회전이 느리다. 1.25초 후 페이드 |
| `gather` | — | — | 0.8초 동안 각 파편이 이즈인아웃 곡선으로 원래 위치·각도로 빨려 들어간다. 완료 시 유리판과 균열이 복원된다 |

- 조각의 회전 속도는 면적에 반비례(`160 / √area`)해 큰 판은 느리게, 작은 칩은 빠르게 돈다
- 모든 물리량은 `dt` 기반으로 계산해 프레임레이트에 독립적
- `dt`는 최대 33ms로 클램프해 탭 전환 후 파편이 순간이동하지 않게 한다

### 5.3 입력 / 렌더링

- `pointerdown`으로 클릭과 터치를 동시에 처리
- `keydown`에서 `Space`는 깨뜨리기, `Enter`/`NumpadEnter`는 재조립, `Escape`는 초기화. 각각 `preventDefault()`
- `requestAnimationFrame` 루프: `update(dt)` → `draw()`
- DPR(최대 2)을 반영해 고해상도 화면에서도 선명하게 렌더링
- 화면 흔들림은 전체 캔버스를 작은 난수 오프셋으로 이동시켜 표현하고 시간에 따라 감쇠

---

## 6. 전체 코드

아래 코드를 `index.html`로 저장하면 바로 실행된다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Glass Shatter Particles</title>
  <style>
    html, body { margin: 0; height: 100%; overflow: hidden; background: #04060a; }
    canvas { display: block; touch-action: none; }
    .hint {
      position: fixed; left: 50%; bottom: 24px; transform: translateX(-50%);
      color: rgba(200, 225, 255, 0.5);
      font: 12px/1.6 -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
      letter-spacing: 0.14em; white-space: nowrap;
      pointer-events: none; user-select: none;
    }
  </style>
</head>
<body>
  <canvas id="c"></canvas>
  <div class="hint">CLICK — 금 가기 &nbsp;·&nbsp; SPACE — 깨뜨리기 &nbsp;·&nbsp; ENTER — 합치기 &nbsp;·&nbsp; ESC — 초기화</div>

  <script>
  (() => {
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');
    const TAU = Math.PI * 2;

    let W = 0, H = 0, DPR = 1;
    let pane = { x: 0, y: 0, w: 0, h: 0 };

    let fragments = [];   // 균열로 잘린 유리 조각(볼록 다각형)
    let shards = [];      // 공중으로 흩어지는 파편
    let balloons = [];    // 깨질 때 함께 떠오르는 풍선
    let cracks = [];      // 화면에 그리는 균열선
    let savedCracks = []; // 흩어지기 직전의 균열 (재조립 시 복원)
    let flash = null;
    let shake = 0;
    let mode = 'intact';  // intact | air | gather
    let airElapsed = 0;
    let gatherElapsed = 0;
    let resetTimer = 0;

    const rand = (a, b) => a + Math.random() * (b - a);
    const randInt = (a, b) => Math.floor(rand(a, b + 1));
    const pick = (arr) => arr[(Math.random() * arr.length) | 0];
    const clamp = (v, a, b) => (v < a ? a : v > b ? b : v);

    // 스테인드글라스 팔레트 (hue)
    const GLASS_HUES = [352, 14, 38, 50, 96, 150, 172, 200, 224, 268, 300, 322];

    // 조각의 위치로부터 항상 같은 색을 뽑아낸다 (균열로 다시 잘려도 유지)
    function glassColor(poly) {
      if (poly._col) return poly._col;

      let cx = 0, cy = 0;
      for (const p of poly) { cx += p.x; cy += p.y; }
      cx /= poly.length;
      cy /= poly.length;

      let h = Math.imul((cx * 0.73) | 0, 374761393);
      h = (h + Math.imul((cy * 0.91) | 0, 668265263)) | 0;
      h = Math.imul(h ^ (h >>> 13), 1274126177);
      h ^= h >>> 16;

      const hue = GLASS_HUES[(h >>> 0) % GLASS_HUES.length] + (((h >>> 8) % 13) - 6);
      poly._col = {
        hue,
        sat: 58 + ((h >>> 4) % 30),
        light: 44 + ((h >>> 12) % 18),
        alpha: 0.5 + ((h >>> 16) % 20) / 100
      };
      return poly._col;
    }

    /* ---------- 초기화 ---------- */

    function resize() {
      DPR = Math.min(window.devicePixelRatio || 1, 2);
      W = window.innerWidth;
      H = window.innerHeight;
      canvas.width = Math.round(W * DPR);
      canvas.height = Math.round(H * DPR);
      canvas.style.width = W + 'px';
      canvas.style.height = H + 'px';
      ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
      buildPane();
    }

    function buildPane() {
      const w = Math.min(W * 0.66, 860);
      const h = Math.min(H * 0.58, 540);
      pane = { x: (W - w) / 2, y: (H - h) / 2 - 16, w, h };

      fragments = [[
        { x: pane.x, y: pane.y },
        { x: pane.x + pane.w, y: pane.y },
        { x: pane.x + pane.w, y: pane.y + pane.h },
        { x: pane.x, y: pane.y + pane.h }
      ]];

      shards = [];
      balloons = [];
      cracks = [];
      savedCracks = [];
      flash = null;
      shake = 0;
      airElapsed = 0;
      gatherElapsed = 0;
      resetTimer = 0;
      mode = 'intact';
    }

    /* ---------- 다각형 유틸 ---------- */

    function polyArea(poly) {
      let a = 0;
      for (let i = 0; i < poly.length; i++) {
        const p = poly[i];
        const q = poly[(i + 1) % poly.length];
        a += p.x * q.y - q.x * p.y;
      }
      return Math.abs(a) * 0.5;
    }

    function polyCentroid(poly) {
      let a = 0, cx = 0, cy = 0;
      for (let i = 0; i < poly.length; i++) {
        const p = poly[i];
        const q = poly[(i + 1) % poly.length];
        const cross = p.x * q.y - q.x * p.y;
        a += cross;
        cx += (p.x + q.x) * cross;
        cy += (p.y + q.y) * cross;
      }
      if (Math.abs(a) < 1e-6) {
        let sx = 0, sy = 0;
        for (const p of poly) { sx += p.x; sy += p.y; }
        return { x: sx / poly.length, y: sy / poly.length };
      }
      a *= 0.5;
      return { x: cx / (6 * a), y: cy / (6 * a) };
    }

    // f(p) >= 0 인 반평면만 남긴다 (Sutherland–Hodgman)
    function clipPoly(poly, f) {
      const out = [];
      for (let i = 0; i < poly.length; i++) {
        const a = poly[i];
        const b = poly[(i + 1) % poly.length];
        const fa = f(a);
        const fb = f(b);

        if (fa >= 0) out.push(a);
        if ((fa >= 0) !== (fb >= 0)) {
          const t = fa / (fa - fb);
          out.push({ x: a.x + (b.x - a.x) * t, y: a.y + (b.y - a.y) * t });
        }
      }
      return out;
    }

    // 무한 직선이 다각형을 가로지르는 구간
    function lineChord(poly, q, dir) {
      const pts = [];
      for (let i = 0; i < poly.length; i++) {
        const a = poly[i];
        const b = poly[(i + 1) % poly.length];
        const fa = dir.x * (a.y - q.y) - dir.y * (a.x - q.x);
        const fb = dir.x * (b.y - q.y) - dir.y * (b.x - q.x);
        if ((fa >= 0) !== (fb >= 0)) {
          const t = fa / (fa - fb);
          pts.push({ x: a.x + (b.x - a.x) * t, y: a.y + (b.y - a.y) * t });
        }
      }
      return pts.length >= 2 ? { x1: pts[0].x, y1: pts[0].y, x2: pts[1].x, y2: pts[1].y } : null;
    }

    // 충격점에서 패널 경계까지의 거리
    function edgeDistance(x, y, angle) {
      const dx = Math.cos(angle);
      const dy = Math.sin(angle);
      let t = Infinity;

      if (dx > 1e-4) t = Math.min(t, (pane.x + pane.w - x) / dx);
      else if (dx < -1e-4) t = Math.min(t, (pane.x - x) / dx);
      if (dy > 1e-4) t = Math.min(t, (pane.y + pane.h - y) / dy);
      else if (dy < -1e-4) t = Math.min(t, (pane.y - y) / dy);

      return Math.max(30, t);
    }

    /* ---------- 균열 = 실제 절단면 ---------- */

    function crackAt(mx, my) {
      if (fragments.length > 1800) return;

      mx = Math.min(Math.max(mx, pane.x + 6), pane.x + pane.w - 6);
      my = Math.min(Math.max(my, pane.y + 6), pane.y + pane.h - 6);

      const cutSegments = [];

      // 1) 방사형 균열: 각도 간격을 크게 불규칙하게 만들어
      //    아주 넓은 부채꼴과 아주 좁은 부채꼴을 동시에 만든다
      const count = 9;
      const weights = [];
      let total = 0;
      for (let i = 0; i < count; i++) {
        const w = rand(0.35, 2.1);
        weights.push(w);
        total += w;
      }

      const start = rand(0, TAU);
      const angles = [];
      let acc = 0;
      for (let i = 0; i < count; i++) {
        angles.push(start + (acc / total) * TAU);
        acc += weights[i];
      }

      const dirs = angles.map(a => ({ x: Math.cos(a), y: Math.sin(a) }));
      const next = [];

      for (let i = 0; i < count; i++) {
        const a = dirs[i];
        const b = dirs[(i + 1) % count];

        // 두 인접 균열 사이의 부채꼴
        const inA = p => a.x * (p.y - my) - a.y * (p.x - mx);
        const inB = p => -(b.x * (p.y - my) - b.y * (p.x - mx));

        for (const poly of fragments) {
          let piece = clipPoly(poly, inA);
          if (piece.length >= 3) piece = clipPoly(piece, inB);
          if (piece.length >= 3 && polyArea(piece) > 0.5) next.push(piece);
        }
      }

      if (next.length) fragments = next;

      for (let i = 0; i < count; i++) {
        const d = edgeDistance(mx, my, angles[i]);
        cutSegments.push({
          x1: mx,
          y1: my,
          x2: mx + Math.cos(angles[i]) * d,
          y2: my + Math.sin(angles[i]) * d
        });
      }

      // 2) 충격점 주변 미세 균열: 아주 작은 유리 칩을 만든다
      for (let k = 0; k < 3; k++) {
        const qx = mx + rand(-55, 55);
        const qy = my + rand(-55, 55);
        const dir = { x: Math.cos(rand(0, Math.PI)), y: Math.sin(rand(0, Math.PI)) };
        const f = p => dir.x * (p.y - qy) - dir.y * (p.x - qx);
        const near = [];
        const far = [];

        for (const poly of fragments) {
          const c = polyCentroid(poly);
          const cdist = Math.hypot(c.x - mx, c.y - my);
          let maxDist = 0;
          for (const p of poly) maxDist = Math.max(maxDist, Math.hypot(p.x - mx, p.y - my));

          if (cdist < 130 && maxDist < 300 && polyArea(poly) > 40) {
            const chord = lineChord(poly, { x: qx, y: qy }, dir);
            const plus = clipPoly(poly, f);
            const minus = clipPoly(poly, p => -f(p));

            if (plus.length >= 3 && minus.length >= 3) {
              if (polyArea(plus) > 0.5) near.push(plus);
              if (polyArea(minus) > 0.5) near.push(minus);
              if (chord) cutSegments.push(chord);
              continue;
            }
          }
          far.push(poly);
        }

        fragments = far.concat(near);
      }

      if (!cutSegments.length) return;

      cracks.push({ x: mx, y: my, segments: cutSegments });

      flash = { x: mx, y: my, life: 1 };
      shake = 6;
    }

    /* ---------- 파편화 / 공중 분산 ---------- */

    function disperse() {
      if (mode === 'air') return;

      // 아직 금이 없으면 중앙에서 한 번 갈라 놓는다
      if (!cracks.length) crackAt(pane.x + pane.w / 2, pane.y + pane.h / 2);

      const cx = pane.x + pane.w / 2;
      const cy = pane.y + pane.h / 2;

      shards = fragments.map(poly => {
        const c = polyCentroid(poly);
        const area = polyArea(poly);
        return {
          color: glassColor(poly),
          x: c.x, y: c.y,
          hx: c.x, hy: c.y,   // 재조립할 때 돌아갈 원래 자리
          local: poly.map(p => ({ x: p.x - c.x, y: p.y - c.y })),
          vx: 0, vy: 0,
          rot: 0,
          vr: rand(-7, 7) * Math.min(1, 160 / Math.sqrt(area + 1)),
          alpha: 1,
          life: 0,
          seed: Math.random()
        };
      });

      savedCracks = cracks;
      cracks = [];
      flash = null;
      mode = 'air';
      airElapsed = 0;
      shake = 22;

      for (const s of shards) {
        // 위쪽이 아니라 0~360° 임의 방향으로 중구난방 퍼진다
        const angle = rand(0, TAU);
        const speed = rand(140, 720);
        s.vx = Math.cos(angle) * speed + (s.x - cx) * 0.25;
        s.vy = Math.sin(angle) * speed + (s.y - cy) * 0.25;
      }

      // 깨지는 순간, 유리 사이로 풍선이 하나둘 떠오른다
      balloons = [];
      const n = randInt(10, 16);
      for (let i = 0; i < n; i++) {
        const bx = pane.x + rand(0.08, 0.92) * pane.w;
        const by = pane.y + rand(0.3, 1.0) * pane.h;
        balloons.push({
          baseX: bx,
          x: bx,
          y: by,
          vy: rand(-74, -34),
          drift: rand(-12, 12),
          size: rand(15, 33),
          hue: pick(GLASS_HUES),
          phase: rand(0, TAU),
          sway: rand(0.8, 1.7),
          amp: rand(7, 24),
          age: 0,
          alpha: 1
        });
      }
    }

    function gatherFromAir() {
      if (mode !== 'air') return;

      mode = 'gather';
      gatherElapsed = 0;

      for (const s of shards) {
        s.gx = s.x;
        s.gy = s.y;

        // 회전을 -π~π로 정규화해 되돌아갈 때 최단 경로로 돈다
        let r = s.rot % TAU;
        if (r > Math.PI) r -= TAU;
        if (r < -Math.PI) r += TAU;

        s.grot = r;
        s.galpha = s.alpha;
      }
    }

    /* ---------- 업데이트 ---------- */

    function update(dt) {
      if (shake > 0) shake = Math.max(0, shake - dt * 46);

      if (flash) {
        flash.life -= dt * 3.2;
        if (flash.life <= 0) flash = null;
      }

      // 풍선은 상태와 무관하게 계속 떠오른다
      for (let i = balloons.length - 1; i >= 0; i--) {
        const b = balloons[i];
        b.age += dt;
        b.y += b.vy * dt;
        b.baseX += b.drift * dt;
        b.x = b.baseX + Math.sin(b.phase + b.age * b.sway) * b.amp;
        b.alpha = clamp((b.y + b.size * 2) / (b.size * 5), 0, 1);

        if (b.y < -b.size * 3) balloons.splice(i, 1);
      }

      if (mode === 'gather') {
        gatherElapsed += dt;
        const t = Math.min(1, gatherElapsed / 0.8);
        const e = t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

        for (const s of shards) {
          s.x = s.gx + (s.hx - s.gx) * e;
          s.y = s.gy + (s.hy - s.gy) * e;
          s.rot = s.grot * (1 - e);
          s.alpha = s.galpha + (1 - s.galpha) * e;
        }

        if (t >= 1) {
          shards = [];
          cracks = savedCracks;
          savedCracks = [];
          mode = 'intact';
          airElapsed = 0;
          resetTimer = 0;
          shake = 4;
          flash = { x: pane.x + pane.w / 2, y: pane.y + pane.h / 2, life: 0.8 };
        }
        return;
      }

      for (const s of shards) {
        if (s.alpha <= 0) continue;

        s.life += dt;
        s.vy += 110 * dt;
        s.x += s.vx * dt;
        s.y += s.vy * dt;
        s.rot += s.vr * dt;

        s.vx *= Math.pow(0.985, dt * 60);
        s.vr *= Math.pow(0.995, dt * 60);

        if (s.life > 1.25) s.alpha = Math.max(0, s.alpha - dt * 0.5);
      }

      if (mode === 'air') {
        airElapsed += dt;
        const alive = shards.some(s => s.alpha > 0.01);
        if (!alive && airElapsed > 1.5) {
          resetTimer += dt;
          if (resetTimer > 0.7) buildPane();
        }
      }
    }

    /* ---------- 렌더링 ---------- */

    function draw() {
      const bg = ctx.createRadialGradient(
        W / 2, H / 2, 0,
        W / 2, H / 2, Math.max(W, H) * 0.75
      );
      bg.addColorStop(0, '#0d1522');
      bg.addColorStop(1, '#04060a');
      ctx.fillStyle = bg;
      ctx.fillRect(0, 0, W, H);

      ctx.save();
      if (shake > 0.2) {
        ctx.translate(rand(-shake, shake) * 0.5, rand(-shake, shake) * 0.5);
      }

      if (mode === 'intact') {
        drawPaneGlow();
        drawGlass();
        drawPaneOverlay();
        if (cracks.length) drawCracks();
        if (flash) drawFlash();
      } else {
        for (const s of shards) drawShard(s);
      }

      drawBalloons();

      ctx.restore();
    }

    function drawPaneGlow() {
      ctx.save();
      ctx.shadowColor = 'rgba(120, 185, 255, 0.45)';
      ctx.shadowBlur = 60;
      ctx.fillStyle = 'rgba(100, 165, 235, 0.10)';
      ctx.fillRect(pane.x, pane.y, pane.w, pane.h);
      ctx.restore();
    }

    function drawGlass() {
      // 금이 없는 새 유리판은 은은한 무색 유리로 그린다
      if (fragments.length === 1 && !cracks.length) {
        const g = ctx.createLinearGradient(
          pane.x, pane.y,
          pane.x + pane.w, pane.y + pane.h
        );
        g.addColorStop(0.00, 'rgba(160, 205, 255, 0.16)');
        g.addColorStop(0.45, 'rgba(120, 170, 230, 0.06)');
        g.addColorStop(0.55, 'rgba(215, 240, 255, 0.13)');
        g.addColorStop(1.00, 'rgba(140, 190, 245, 0.09)');
        ctx.fillStyle = g;
        ctx.fillRect(pane.x, pane.y, pane.w, pane.h);
        return;
      }

      // 조각마다 다른 스테인드글라스 색을 채운다
      for (const poly of fragments) {
        const col = glassColor(poly);
        ctx.beginPath();
        ctx.moveTo(poly[0].x, poly[0].y);
        for (let i = 1; i < poly.length; i++) ctx.lineTo(poly[i].x, poly[i].y);
        ctx.closePath();
        ctx.fillStyle = `hsla(${col.hue}, ${col.sat}%, ${col.light}%, ${col.alpha})`;
        ctx.fill();
      }

      // 패널 전체에 얹는 유리 광택
      const sheen = ctx.createLinearGradient(
        pane.x, pane.y + pane.h,
        pane.x + pane.w, pane.y
      );
      sheen.addColorStop(0.30, 'rgba(255, 255, 255, 0)');
      sheen.addColorStop(0.44, 'rgba(220, 240, 255, 0.10)');
      sheen.addColorStop(0.50, 'rgba(255, 255, 255, 0.20)');
      sheen.addColorStop(0.56, 'rgba(220, 240, 255, 0.09)');
      sheen.addColorStop(0.70, 'rgba(255, 255, 255, 0)');
      ctx.fillStyle = sheen;
      ctx.fillRect(pane.x, pane.y, pane.w, pane.h);

      // 조각 경계를 따라 납선(리드)을 두른다
      ctx.lineJoin = 'round';
      ctx.strokeStyle = 'rgba(14, 20, 32, 0.85)';
      ctx.lineWidth = 1.6;
      for (const poly of fragments) {
        ctx.beginPath();
        ctx.moveTo(poly[0].x, poly[0].y);
        for (let i = 1; i < poly.length; i++) ctx.lineTo(poly[i].x, poly[i].y);
        ctx.closePath();
        ctx.stroke();
      }

      if (cracks.length) {
        const haze = Math.min(0.04, cracks.length * 0.006);
        ctx.fillStyle = `rgba(210, 235, 255, ${haze.toFixed(3)})`;
        ctx.fillRect(pane.x, pane.y, pane.w, pane.h);
      }
    }

    function drawPaneOverlay() {
      const { x, y, w, h } = pane;
      ctx.save();

      ctx.strokeStyle = 'rgba(205, 235, 255, 0.55)';
      ctx.lineWidth = 1.2;
      ctx.shadowColor = 'rgba(140, 200, 255, 0.8)';
      ctx.shadowBlur = 18;
      ctx.strokeRect(x, y, w, h);
      ctx.shadowBlur = 0;

      const g = ctx.createLinearGradient(x, y + h, x + w, y);
      g.addColorStop(0.32, 'rgba(255, 255, 255, 0)');
      g.addColorStop(0.44, 'rgba(220, 245, 255, 0.16)');
      g.addColorStop(0.50, 'rgba(255, 255, 255, 0.28)');
      g.addColorStop(0.56, 'rgba(220, 245, 255, 0.12)');
      g.addColorStop(0.68, 'rgba(255, 255, 255, 0)');
      ctx.fillStyle = g;
      ctx.fillRect(x, y, w, h);

      ctx.strokeStyle = 'rgba(255, 255, 255, 0.5)';
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.moveTo(x + 2, y + h * 0.35);
      ctx.lineTo(x + 2, y + 2);
      ctx.lineTo(x + w * 0.3, y + 2);
      ctx.stroke();

      ctx.restore();
    }

    function drawShard(s) {
      if (s.alpha <= 0.01) return;

      ctx.save();
      ctx.translate(s.x, s.y);
      ctx.rotate(s.rot);
      ctx.globalAlpha = s.alpha;

      ctx.beginPath();
      ctx.moveTo(s.local[0].x, s.local[0].y);
      for (let i = 1; i < s.local.length; i++) {
        ctx.lineTo(s.local[i].x, s.local[i].y);
      }
      ctx.closePath();

      const col = s.color;
      ctx.fillStyle = `hsla(${col.hue}, ${col.sat}%, ${col.light}%, ${col.alpha})`;
      ctx.fill();

      // 납선 느낌의 짙은 테두리
      ctx.lineJoin = 'round';
      ctx.lineWidth = 1.3;
      ctx.strokeStyle = 'rgba(14, 20, 32, 0.9)';
      ctx.stroke();

      // 가장 긴 변을 따라 스펙큘러 하이라이트
      let best = 1, bestLen = 0;
      for (let i = 0; i < s.local.length; i++) {
        const a = s.local[i];
        const b = s.local[(i + 1) % s.local.length];
        const len = Math.hypot(b.x - a.x, b.y - a.y);
        if (len > bestLen) { bestLen = len; best = i; }
      }
      const p0 = s.local[best];
      const p1 = s.local[(best + 1) % s.local.length];
      ctx.beginPath();
      ctx.moveTo(p0.x, p0.y);
      ctx.lineTo(p1.x, p1.y);
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.5)';
      ctx.lineWidth = 1.1;
      ctx.stroke();

      ctx.restore();
    }

    function drawBalloons() {
      for (const b of balloons) {
        if (b.alpha <= 0.01) continue;

        const r = b.size;
        ctx.save();
        ctx.globalAlpha = b.alpha;
        ctx.translate(b.x, b.y);
        ctx.rotate(Math.sin(b.phase + b.age * b.sway) * 0.1);

        // 끈
        ctx.beginPath();
        ctx.moveTo(0, r * 1.18);
        ctx.quadraticCurveTo(r * 0.35, r * 2.1, -r * 0.15, r * 3.1);
        ctx.strokeStyle = 'rgba(220, 235, 255, 0.35)';
        ctx.lineWidth = 1;
        ctx.stroke();

        // 풍선 몸통
        ctx.beginPath();
        ctx.ellipse(0, 0, r * 0.78, r, 0, 0, TAU);
        const g = ctx.createRadialGradient(-r * 0.3, -r * 0.38, r * 0.08, 0, 0, r * 1.12);
        g.addColorStop(0, `hsla(${b.hue}, 100%, 84%, 0.95)`);
        g.addColorStop(0.45, `hsla(${b.hue}, 88%, 62%, 0.92)`);
        g.addColorStop(1, `hsla(${b.hue}, 82%, 42%, 0.9)`);
        ctx.fillStyle = g;
        ctx.fill();

        // 꼭지
        ctx.beginPath();
        ctx.moveTo(-r * 0.13, r * 0.95);
        ctx.lineTo(r * 0.13, r * 0.95);
        ctx.lineTo(0, r * 1.2);
        ctx.closePath();
        ctx.fillStyle = `hsla(${b.hue}, 85%, 48%, 0.95)`;
        ctx.fill();

        // 하이라이트
        ctx.beginPath();
        ctx.ellipse(-r * 0.3, -r * 0.4, r * 0.2, r * 0.32, -0.5, 0, TAU);
        ctx.fillStyle = 'rgba(255, 255, 255, 0.55)';
        ctx.fill();

        ctx.restore();
      }
    }

    function drawCracks() {
      ctx.save();
      ctx.beginPath();
      ctx.rect(pane.x, pane.y, pane.w, pane.h);
      ctx.clip();

      ctx.lineCap = 'round';
      ctx.shadowColor = 'rgba(150, 210, 255, 0.7)';
      ctx.shadowBlur = 6;

      const n = cracks.length;
      cracks.forEach((crack, i) => {
        ctx.globalAlpha = 0.40 + 0.40 * ((i + 1) / n);
        ctx.strokeStyle = 'rgba(225, 245, 255, 0.9)';
        ctx.lineWidth = 0.7;
        ctx.beginPath();
        for (const seg of crack.segments) {
          ctx.moveTo(seg.x1, seg.y1);
          ctx.lineTo(seg.x2, seg.y2);
        }
        ctx.stroke();
      });

      ctx.restore();
    }

    function drawFlash() {
      const a = Math.max(0, flash.life);
      const r = (1 - a) * 150 + 14;
      const g = ctx.createRadialGradient(flash.x, flash.y, 0, flash.x, flash.y, r);
      g.addColorStop(0, `rgba(235, 248, 255, ${0.55 * a})`);
      g.addColorStop(1, 'rgba(180, 220, 255, 0)');

      ctx.save();
      ctx.beginPath();
      ctx.rect(pane.x, pane.y, pane.w, pane.h);
      ctx.clip();
      ctx.fillStyle = g;
      ctx.beginPath();
      ctx.arc(flash.x, flash.y, r, 0, TAU);
      ctx.fill();
      ctx.restore();
    }

    /* ---------- 이벤트 / 루프 ---------- */

    window.addEventListener('resize', resize);

    window.addEventListener('pointerdown', (e) => {
      if (e.button !== undefined && e.button !== 0) return;
      if (mode !== 'intact') return;
      crackAt(e.clientX, e.clientY);
    });

    window.addEventListener('keydown', (e) => {
      if (e.code === 'Escape') {
        e.preventDefault();
        buildPane();
        return;
      }
      if (e.code === 'Enter' || e.code === 'NumpadEnter') {
        e.preventDefault();
        gatherFromAir();
        return;
      }
      if (e.code !== 'Space') return;
      e.preventDefault();
      if (mode === 'intact') disperse();
    });

    let last = performance.now();
    function frame(now) {
      const dt = Math.min((now - last) / 1000, 0.033);
      last = now;
      update(dt);
      draw();
      requestAnimationFrame(frame);
    }

    resize();
    requestAnimationFrame(frame);
  })();
  </script>
</body>
</html>
```

---

## 7. 실행 방법

1. 위 전체 코드를 `index.html`로 저장한다.
2. 브라우저에서 파일을 연다. (별도 서버·빌드 불필요)
3. 화면을 클릭해 유리에 금을 내고(여러 번 가능), 스페이스바를 눌러 **금이 간 그 모양대로** 조각을 사방으로 흩뿌린다.
4. 엔터를 누르면 흩어진 파편이 제자리로 돌아가 금이 간 유리판으로 다시 합쳐진다.
5. ESC를 누르면 금이 없는 새 유리판으로 초기화된다.

---

## 8. 튜닝 포인트

| 상수 | 위치 | 기본값 | 역할 |
| --- | --- | --- | --- |
| 방사형 균열 수 `count` | `crackAt` | 9 | 클릭 1회당 생기는 방사형 절단면 수 |
| 각도 가중치 | `crackAt` | 0.35 ~ 2.1 | 부채꼴 크기 편차 — 클수록 큰 조각과 작은 조각이 극단적으로 갈림 |
| 미세 균열 횟수 | `crackAt` | 3 | 충격점 주변에 만드는 작은 칩 수 |
| 칩 반경 조건 | `crackAt` | 130 / 300 | 미세 균열을 적용할 조각의 중심 거리 / 최대 반경 |
| 조각 수 상한 | `crackAt` | 1800 | 넘으면 추가 클릭 무시 (7~10회 이상 클릭 가능하게 여유 있게 설정) |
| `rand(140, 720)` | `disperse` | — | 스페이스바를 눌렀을 때 사방으로 퍼지는 속도 |
| `rand(0, TAU)` | `disperse` | — | 0~360° 임의 방향으로 중구난방 분산 |
| `160 / √area` | `disperse` | 160 | 큰 조각일수록 회전이 느려지는 계수 |
| `110` | `update` (`air`) | 110 | 흩어진 파편에 걸리는 낮은 중력 |
| `1.25` / `0.5` | `update` (`air`) | — | 페이드 시작 시점 / 속도 |
| `gatherElapsed / 0.8` | `update` (`gather`) | 0.8초 | 재조립에 걸리는 시간 (이즈인아웃) |
| `GLASS_HUES` | 상단 | 12색 | 스테인드글라스 색상 팔레트 — 색을 더하거나 빼서 분위기 조절 |
| 풍선 개수 `randInt(10, 16)` | `disperse` | 10~16 | 한 번 깨질 때 떠오르는 풍선 수 |
| 풍선 상승 `rand(-74, -34)` | `disperse` | −34~−74px/s | 풍선이 위로 떠오르는 속도 |
| 풍선 크기 `rand(15, 33)` | `disperse` | 15~33px | 풍선 반지름 — 클수록 가까이 있는 느낌 |
| 흔들림 `rand(7, 24)` / `rand(0.8, 1.7)` | `disperse` | — | 풍선의 좌우 진폭과 흔들림 주기 |
| 채도 `58 + h%30` | `glassColor` | 58~88% | 조각 색의 채도 범위 — 높을수록 화려하고 낮을수록 차분하다 |
| 명도 `44 + h%18` | `glassColor` | 44~62% | 조각 색의 명도 범위 — 어두운 배경과의 대비를 조절 |
| `0.5 + h%20/100` | `glassColor` | 0.50~0.70 | 조각 채움의 불투명도 — 낮을수록 유리처럼 투명하다 |
| 납선 `1.6` / `rgba(14,20,32,0.85)` | `drawGlass` | — | 조각 경계의 납 프레임 두께와 색 |

---

## 9. 확장 아이디어

- **WebGL / Three.js 전환**: 파편을 실제 3D 메쉬로 만들고 굴절·환경 반사(transmission)를 적용
- **사운드**: 클릭 시 유리에 금이 가는 소리, 스페이스바를 누를 때 유리가 부서지는 소리
- **곡선 균열**: 직선 대신 베지어 곡선으로 절단해 더 자연스러운 유리 파편 생성
- **슬로 모션**: 스페이스바를 누른 직후 0.15초간 시간 스케일을 낮춰 파편이 퍼지는 과정 강조
- **색수차**: 파편이 흩어지는 순간 RGB 채널을 살짝 어긋나게 그려 충격감 강화
- **마우스 트래킹**: 유리가 마우스 위치에 따라 살짝 반사광을 이동
- **균열 전파**: 클릭한 균열이 몇 초에 걸쳐 스스로 조금씩 더 뻗어나가게

---

## 10. 완료 기준

- [ ] 클릭할 때마다 충격점에서 균열이 퍼지고 유리에 누적된다
- [ ] 클릭해도 유리가 떨어지거나 파편이 분리되지 않는다
- [ ] 7회 이상 클릭해도 계속 금이 간다
- [ ] 클릭으로 생긴 균열선이 실제 조각 경계와 정확히 일치한다
- [ ] 아주 큰 판 조각과 아주 작은 칩이 함께 존재한다
- [ ] 금이 갈수록 유리가 조각마다 다른 스테인드글라스 색으로 물들고, 납선 경계가 보인다
- [ ] 흩어지는 파편과 재조립 중인 파편도 각자의 색을 유지한다
- [ ] 스페이스바를 누르면 금이 간 모양 그대로 조각이 분리되어 사방으로 중구난방 퍼진다
- [ ] 유리가 깨지는 순간 알록달록한 풍선들이 유리 사이로 떠올라 위로 흔들리며 사라진다
- [ ] 엔터를 누르면 흩어진 파편이 제자리로 돌아가 하나의 유리판으로 재조립된다
- [ ] 재조립 후에도 금이 간 상태가 그대로 남아 다시 깨뜨릴 수 있다
- [ ] ESC를 누르면 금이 없는 새 유리판으로 초기화된다
- [ ] 파편이 모두 사라지면 유리가 자동으로 복구된다
- [ ] 창 크기를 바꿔도 레이아웃과 조각이 정상 재생성된다
- [ ] 외부 라이브러리 없이 단일 HTML 파일로 동작한다
