# Glass Shatter Particles

> 클릭할 때마다 유리에 금이 가고, 스페이스바를 누르면 금이 간 유리가 수백 개의 파편으로 갈라져 공중으로 흩어지는 인터랙티브 파티클 프로젝트.

---

## 1. 컨셉

유리창 한 장이 화면 중앙에 떠 있다. 마우스로 클릭하면 충격점을 중심으로 균열이 퍼지고 금이 누적되지만, 유리는 제자리에 그대로 남아 있다. 스페이스바를 누르는 순간, 미세하게 갈라져 있던 유리가 수백 개의 삼각 파편으로 분리되어 일제히 공중으로 솟구쳐 흩날리며 사라진다. 잠시 후 유리는 처음 상태로 복원되어 다시 시도할 수 있다.

- **장르**: 제너레이티브 비주얼 / 인터랙티브 파티클 데모
- **기술 스택**: Vanilla JavaScript + Canvas 2D (외부 라이브러리 없음)
- **핵심 감각**: 유리의 투명함과 날카로움, 금이 퍼지는 긴장감, 파편이 공기 중에 흩어지는 가벼움

---

## 2. 인터랙션

| 입력 | 상태 | 연출 |
| --- | --- | --- |
| **마우스 클릭** | `intact` 유지 | 클릭 지점에서 방사형 균열 + 동심원 균열 + 짧은 충격 플래시 + 미세한 화면 흔들림. **유리는 떨어지지 않고**, 금이 누적된다(최대 8회). |
| **스페이스바** | `intact` → `air` | 금이 간 유리가 수백 개의 파편으로 갈라져 위쪽으로 흩어지며 회전·페이드 아웃. 약 2초 뒤 유리가 원상 복구된다. |
| **클릭 (흩어진 뒤)** | `air` | 무시된다. 파편이 모두 사라지면 유리가 자동 복구되어 다시 클릭할 수 있다. |
| **리사이즈** | 전체 | 화면 크기에 맞춰 유리 패널과 파편을 재생성한다. |

### 상태 다이어그램

```
          click (self)
     ┌───────────────┐
     ▼               │
  intact ──space──▶ air ── all faded ──▶ intact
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
│      CLICK — 금 가기 · SPACE — 흩뿌리기   │
└──────────────────────────────────────────┘
```

- 유리 패널: 화면 너비의 62%(최대 820px), 높이의 54%(최대 520px), 중앙에서 약간 위
- 하단 중앙에 조작 안내 문구를 낮은 대비로 고정

---

## 4. 시각 설계

### 4.1 파편 (Shard)

- **가중 랜덤 그리드(12 × 8)** 를 사용한다. 각 열과 행의 폭에 0.5~1.8배의 가중치를 부여해 **파편 면적 편차를 크게** 만든다 → 큰 조각 몇 개와 잘게 부서진 조각이 섞인다
- 내부 정점은 인접 셀 크기의 ±30%만큼 지터를 주고, 테두리 정점은 고정한다
- 각 셀은 두 대각선 중 무작위로 하나를 선택해 두 개의 삼각형으로 분할한다 → 조각 모양의 방향성도 다양해진다
- 파편별 렌더링
  - 채움: `rgba(150, 200, 255, 0.10 ~ 0.20)` — 파편마다 밝기를 조금씩 다르게
  - 외곽선: `rgba(200, 234, 255, 0.75)`, 0.9px — 유리의 날카로운 모서리
  - 스펙큘러: 삼각형 한 변을 따라 흰색 1.1px 선 — 빛 반사
- 회전은 파편 중심(centroid) 기준이며, 정점 좌표를 중심 상대 좌표로 미리 저장해 둔다

### 4.2 크랙 (Crack)

- 클릭할 때마다 충격점에서 바깥으로 뻗는 **11개의 방사형 균열**이 추가된다. 각 균열은 6구간으로 꺾이며 퍼진다
- 충격점 주변에 **2개의 동심원 균열**(22각형 지터)을 함께 그린다
- 균열은 **영구적으로 누적**되며, 최대 8개의 균열 묶음을 유지한다(초과 시 가장 오래된 것부터 제거). 오래된 균열일수록 조금 더 흐리게 그려 깊이감을 준다
- 균열은 유리 패널 영역으로 클리핑되어 화면 밖으로 뻗지 않는다
- 클릭 순간에만 짧은 방사형 플래시가 번지고 `shadowBlur` 발광으로 유리 단면의 빛을 표현한다

### 4.3 배경 / 유리 패널

- 배경: `#0d1522 → #04060a` 방사형 그라데이션
- 금이 가도 파편을 하나의 경로로 합쳐 **이음새 없는 한 장의 유리**로 유지한다
- 패널 위에 테두리 발광, 대각선 광택 띠, 좌상단 모서리 하이라이트를 덧그린다
- 균열이 누적될수록 패널 전체가 아주 옅게 뿌옇게 변한다
- 스페이스바를 누르는 순간 패널 오버레이와 균열이 사라지고 파편만 공중으로 흩어진다

---

## 5. 기술 설계

### 5.1 파편 생성

1. `axisCuts(count, size)`로 열/행 경계를 만든다. 각 칸의 가중치(0.5~1.8)를 누적해 전체 폭을 나누므로 칸 크기가 불규칙해진다.
2. 경계 위에 `(cols+1) × (rows+1)` 정점 그리드를 만들고, 내부 정점을 인접 셀 크기의 ±30%만큼 지터시킨다.
3. 각 셀에서 대각선을 무작위로 선택해 두 삼각형으로 분할한다(`a-b-e`/`a-e-d` 또는 `a-b-d`/`b-e-d`).
4. 삼각형마다 중심, 중심 기준 로컬 정점, 면적, 시드, 물리 상태를 가진 객체를 만든다.

### 5.2 물리 / 상태

| 상태 | 중력 | 감쇠 | 특징 |
| --- | --- | --- | --- |
| `fixed` | — | — | 유리 패널 위치에 고정. 클릭해도 이 상태를 유지한다 |
| `air` | 320 px/s² | 수평 0.985/프레임 | 위쪽 초기 속도 420~860 px/s + 좌우 분산, 회전, 1.1초 후 페이드 |

- 균열은 물리 상태와 무관하게 패널 위에 누적되는 별도 데이터(`cracks[]`)로 관리한다
- 모든 물리량은 `dt` 기반으로 계산해 프레임레이트에 독립적
- `dt`는 최대 33ms로 클램프해 탭 전환 후 파편이 순간이동하지 않게 한다

### 5.3 입력 / 렌더링

- `pointerdown`으로 클릭과 터치를 동시에 처리
- `keydown`에서 `e.code === 'Space'`일 때 `preventDefault()`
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
  <div class="hint">CLICK — 유리에 금 가기 &nbsp;·&nbsp; SPACE — 공중으로 흩뿌리기</div>

  <script>
  (() => {
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');

    let W = 0, H = 0, DPR = 1;
    let shards = [];
    let pane = { x: 0, y: 0, w: 0, h: 0 };
    let cracks = [];       // 누적되는 균열 묶음
    let flash = null;      // 클릭 순간의 짧은 플래시
    let shake = 0;
    let mode = 'intact';   // intact | air
    let airElapsed = 0;
    let resetTimer = 0;

    const rand = (a, b) => a + Math.random() * (b - a);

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
      const w = Math.min(W * 0.62, 820);
      const h = Math.min(H * 0.54, 520);
      pane = { x: (W - w) / 2, y: (H - h) / 2 - 16, w, h };
      buildShards();
      mode = 'intact';
      cracks = [];
      flash = null;
      shake = 0;
      airElapsed = 0;
      resetTimer = 0;
    }

    function axisCuts(count, size) {
      const weights = [];
      let total = 0;
      for (let i = 0; i < count; i++) {
        const w = rand(0.5, 1.8);
        weights.push(w);
        total += w;
      }

      const cuts = [0];
      let acc = 0;
      for (let i = 0; i < count; i++) {
        acc += weights[i];
        cuts.push((acc / total) * size);
      }
      return cuts;
    }

    function buildShards() {
      const cols = 12, rows = 8;
      const { x, y, w, h } = pane;

      // 열/행 폭을 불규칙하게 나눠 파편 크기 편차를 만든다
      const xs = axisCuts(cols, w).map(v => x + v);
      const ys = axisCuts(rows, h).map(v => y + v);

      const grid = [];
      for (let r = 0; r <= rows; r++) {
        const row = [];
        for (let c = 0; c <= cols; c++) {
          const edge = c === 0 || c === cols || r === 0 || r === rows;
          const cw = c === 0 ? xs[1] - xs[0] : xs[c] - xs[c - 1];
          const ch = r === 0 ? ys[1] - ys[0] : ys[r] - ys[r - 1];
          const jx = edge ? 0 : rand(-0.3, 0.3) * cw;
          const jy = edge ? 0 : rand(-0.3, 0.3) * ch;
          row.push({ x: xs[c] + jx, y: ys[r] + jy });
        }
        grid.push(row);
      }

      shards = [];
      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          const a = grid[r][c];
          const b = grid[r][c + 1];
          const d = grid[r + 1][c];
          const e = grid[r + 1][c + 1];

          // 두 대각선 중 하나를 무작위로 선택해 조각 방향도 다양하게
          if (Math.random() < 0.5) {
            shards.push(makeShard(a, b, e));
            shards.push(makeShard(a, e, d));
          } else {
            shards.push(makeShard(a, b, d));
            shards.push(makeShard(b, e, d));
          }
        }
      }
    }

    function makeShard(a, b, c) {
      const cx = (a.x + b.x + c.x) / 3;
      const cy = (a.y + b.y + c.y) / 3;
      const local = [a, b, c].map(p => ({ x: p.x - cx, y: p.y - cy }));
      const area = Math.abs((b.x - a.x) * (c.y - a.y) - (c.x - a.x) * (b.y - a.y)) / 2;

      return {
        cx, cy, local, area,
        x: cx, y: cy,
        vx: 0, vy: 0,
        rot: 0, vr: 0,
        alpha: 1,
        state: 'fixed',
        life: 0,
        seed: Math.random()
      };
    }

    /* ---------- 인터랙션 ---------- */

    function crackAt(mx, my) {
      // 클릭 지점이 유리 밖이면 패널 안쪽으로 보정한다
      mx = Math.min(Math.max(mx, pane.x + 8), pane.x + pane.w - 8);
      my = Math.min(Math.max(my, pane.y + 8), pane.y + pane.h - 8);

      cracks.push({ x: mx, y: my, ...createCracks(mx, my) });
      if (cracks.length > 8) cracks.shift();

      flash = { x: mx, y: my, life: 1 };
      shake = 6;
    }

    function disperse() {
      if (mode === 'air') return;

      const cx = pane.x + pane.w / 2;
      const cy = pane.y + pane.h / 2;

      mode = 'air';
      cracks = [];
      flash = null;
      airElapsed = 0;
      shake = 20;

      for (const s of shards) {
        const dx = s.x - cx;
        const dy = s.y - cy;
        const d = Math.hypot(dx, dy) || 1;

        s.state = 'air';
        s.life = 0;
        s.alpha = 1;
        s.vx = (dx / d) * rand(60, 340) + rand(-120, 120);
        s.vy = -rand(420, 860) + (dy / d) * 60;
        s.vr = rand(-11, 11);
      }
    }

    // 충격점에서 패널 경계까지의 거리 (균열이 유리 밖으로 나가지 않게)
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

    function createCracks(x, y) {
      const rays = [];
      const count = 11;

      for (let i = 0; i < count; i++) {
        const angle = (i / count) * Math.PI * 2 + rand(-0.12, 0.12);
        const maxLen = edgeDistance(x, y, angle);
        const len = maxLen * rand(0.45, 1.0);
        const steps = 6;
        const pts = [{ x, y }];
        let px = x, py = y;

        for (let st = 1; st <= steps; st++) {
          const t = st / steps;
          const a = angle + rand(-0.16, 0.16) * (1 - t * 0.4);
          const seg = (len / steps) * rand(0.85, 1.15);
          px += Math.cos(a) * seg;
          py += Math.sin(a) * seg;
          pts.push({ x: px, y: py });
        }
        rays.push(pts);
      }

      const rings = [];
      for (let k = 0; k < 2; k++) {
        const base = 28 + k * 42;
        const segs = 22;
        const pts = [];
        for (let i = 0; i <= segs; i++) {
          const a = (i / segs) * Math.PI * 2;
          const r = base + rand(-7, 7);
          pts.push({ x: x + Math.cos(a) * r, y: y + Math.sin(a) * r });
        }
        rings.push(pts);
      }

      return { rays, rings };
    }

    /* ---------- 업데이트 ---------- */

    function update(dt) {
      if (shake > 0) shake = Math.max(0, shake - dt * 46);

      if (flash) {
        flash.life -= dt * 3.2;
        if (flash.life <= 0) flash = null;
      }

      for (const s of shards) {
        if (s.state !== 'air') continue;

        s.life += dt;
        s.vy += 320 * dt;
        s.x += s.vx * dt;
        s.y += s.vy * dt;
        s.rot += s.vr * dt;

        s.vx *= Math.pow(0.985, dt * 60);
        s.vr *= Math.pow(0.995, dt * 60);

        if (s.life > 1.1) s.alpha = Math.max(0, s.alpha - dt * 0.45);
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

      if (mode === 'intact') drawPaneGlow();
      drawFixedShards();

      for (const s of shards) {
        if (s.state !== 'fixed') drawShard(s);
      }

      if (mode === 'intact') drawPaneOverlay();
      if (cracks.length) drawCracks();
      if (flash) drawFlash();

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

    function drawFixedShards() {
      ctx.beginPath();
      for (const s of shards) {
        if (s.state !== 'fixed') continue;
        const p = s.local;
        ctx.moveTo(s.cx + p[0].x, s.cy + p[0].y);
        ctx.lineTo(s.cx + p[1].x, s.cy + p[1].y);
        ctx.lineTo(s.cx + p[2].x, s.cy + p[2].y);
        ctx.closePath();
      }

      const g = ctx.createLinearGradient(
        pane.x, pane.y,
        pane.x + pane.w, pane.y + pane.h
      );
      g.addColorStop(0.00, 'rgba(160, 205, 255, 0.16)');
      g.addColorStop(0.45, 'rgba(120, 170, 230, 0.06)');
      g.addColorStop(0.55, 'rgba(215, 240, 255, 0.13)');
      g.addColorStop(1.00, 'rgba(140, 190, 245, 0.09)');

      ctx.fillStyle = g;
      ctx.fill();

      // 균열이 쌓일수록 유리가 아주 옅게 뿌옇게 변한다
      if (cracks.length) {
        const haze = Math.min(0.06, cracks.length * 0.008);
        ctx.fillStyle = `rgba(210, 235, 255, ${haze.toFixed(3)})`;
        ctx.fill();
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
      ctx.lineTo(s.local[1].x, s.local[1].y);
      ctx.lineTo(s.local[2].x, s.local[2].y);
      ctx.closePath();

      const bright = 0.10 + 0.10 * s.seed;
      ctx.fillStyle = `rgba(150, 200, 255, ${bright.toFixed(3)})`;
      ctx.fill();

      ctx.lineWidth = 0.9;
      ctx.strokeStyle = 'rgba(200, 234, 255, 0.75)';
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(s.local[0].x, s.local[0].y);
      ctx.lineTo(s.local[1].x, s.local[1].y);
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.55)';
      ctx.lineWidth = 1.1;
      ctx.stroke();

      ctx.restore();
    }

    function drawCracks() {
      ctx.save();
      ctx.beginPath();
      ctx.rect(pane.x, pane.y, pane.w, pane.h);
      ctx.clip();

      ctx.lineCap = 'round';
      ctx.shadowColor = 'rgba(150, 210, 255, 0.9)';
      ctx.shadowBlur = 8;

      const n = cracks.length;
      cracks.forEach((burst, i) => {
        // 최근 균열일수록 선명하게
        ctx.globalAlpha = 0.45 + 0.45 * ((i + 1) / n);

        ctx.strokeStyle = 'rgba(225, 245, 255, 0.9)';
        ctx.lineWidth = 1.1;
        for (const ray of burst.rays) {
          ctx.beginPath();
          ray.forEach((p, k) => (k ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y)));
          ctx.stroke();
        }

        ctx.strokeStyle = 'rgba(200, 230, 255, 0.5)';
        ctx.lineWidth = 0.9;
        for (const ring of burst.rings) {
          ctx.beginPath();
          ring.forEach((p, k) => (k ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y)));
          ctx.stroke();
        }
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
      ctx.arc(flash.x, flash.y, r, 0, Math.PI * 2);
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
      if (e.code !== 'Space') return;
      e.preventDefault();
      if (mode !== 'air') disperse();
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
3. 화면을 클릭해 유리에 금을 내고(여러 번 가능), 스페이스바를 눌러 파편을 공중으로 흩뿌린다.

---

## 8. 튜닝 포인트

| 상수 | 위치 | 기본값 | 역할 |
| --- | --- | --- | --- |
| `cols`, `rows` | `buildShards` | 12, 8 | 파편 수의 기준 (늘리면 잘게 부서짐) |
| 가중치 범위 | `axisCuts` | 0.5 ~ 1.8 | 칸 크기 편차 — 클수록 큰 조각과 작은 조각이 공존 |
| 지터 계수 | `buildShards` | 0.3 | 파편 모양의 불규칙함 |
| `cracks.length > 8` | `crackAt` | 8 | 유지되는 최대 균열 묶음 수 |
| 방사형 균열 수 | `createCracks` | 11 | 클릭 1회당 생기는 균열 개수 |
| `-rand(420, 860)` | `disperse` | — | 스페이스바 상승 속도 |
| `320` | `update` (`air`) | 320 | 공중 흩어짐 단계의 낮은 중력 |
| `1.1` / `0.45` | `update` (`air`) | — | 페이드 시작 시점 / 속도 |

---

## 9. 확장 아이디어

- **WebGL / Three.js 전환**: 파편을 실제 3D 메쉬로 만들고 굴절·환경 반사(transmission)를 적용
- **사운드**: 클릭 시 유리에 금이 가는 소리, 스페이스바를 누를 때 유리가 부서지는 소리
- **Voronoi 파괴**: 그리드 대신 실제 Voronoi 분할로 더 자연스러운 유리 파편 생성
- **슬로 모션**: 스페이스바를 누른 직후 0.15초간 시간 스케일을 낮춰 파편이 퍼지는 과정 강조
- **색수차**: 파편이 흩어지는 순간 RGB 채널을 살짝 어긋나게 그려 충격감 강화
- **마우스 트래킹**: 유리가 마우스 위치에 따라 살짝 반사광을 이동
- **균열 전파**: 클릭한 균열이 몇 초에 걸쳐 스스로 조금씩 더 뻗어나가게

---

## 10. 완료 기준

- [ ] 클릭할 때마다 충격점에서 균열이 퍼지고 유리에 누적된다
- [ ] 클릭해도 유리가 떨어지거나 파편이 분리되지 않는다
- [ ] 파편 크기가 크게 다양해 큰 조각과 잘게 부서진 조각이 섞여 보인다
- [ ] 스페이스바를 누르면 모든 파편이 공중으로 흩어지며 페이드 아웃한다
- [ ] 파편이 모두 사라지면 유리가 자동으로 복구된다
- [ ] 창 크기를 바꿔도 레이아웃과 파편이 정상 재생성된다
- [ ] 외부 라이브러리 없이 단일 HTML 파일로 동작한다
