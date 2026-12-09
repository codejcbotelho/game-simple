# Referência Prática: Arquitetura de Jogos Multiplataforma

> Complemento técnico de [`SKILL.md`](../SKILL.md) com templates prontos em TypeScript para Three.js, Vite, Electron e Socket.IO.

---

## 1. Fixed-Timestep Loop com Clamp Anti-Spiral-of-Death

```typescript
const FIXED_DT = 1 / 60;
const MAX_FRAME_DT = 0.1; // Evita saltos absurdos ao retornar de aba inativa

export class GameLoop {
  private accumulator = 0;
  private lastTime = 0;
  private rafId: number | null = null;
  private paused = false;

  constructor(
    private readonly onFixedUpdate: (dt: number) => void,
    private readonly onRender: (alpha: number) => void,
  ) {}

  start(): void {
    if (this.rafId !== null) return;
    this.lastTime = performance.now();
    const tick = (now: number) => {
      this.rafId = requestAnimationFrame(tick);
      const frameDt = Math.min((now - this.lastTime) / 1000, MAX_FRAME_DT);
      this.lastTime = now;

      if (this.paused) return;

      this.accumulator += frameDt;
      while (this.accumulator >= FIXED_DT) {
        this.onFixedUpdate(FIXED_DT);
        this.accumulator -= FIXED_DT;
      }
      this.onRender(this.accumulator / FIXED_DT);
    };
    this.rafId = requestAnimationFrame(tick);
  }

  setPaused(paused: boolean): void {
    this.paused = paused;
    if (!paused) this.lastTime = performance.now();
  }

  stop(): void {
    if (this.rafId !== null) {
      cancelAnimationFrame(this.rafId);
      this.rafId = null;
    }
  }
}
```

---

## 2. Helper de Limpeza Completa de VRAM (Three.js)

```typescript
import * as THREE from 'three';

export function disposeObject3D(root: THREE.Object3D): void {
  root.traverse((obj) => {
    const mesh = obj as THREE.Mesh;
    if (mesh.geometry) {
      mesh.geometry.dispose();
    }
    const materials = Array.isArray(mesh.material)
      ? mesh.material
      : mesh.material
        ? [mesh.material]
        : [];
    for (const mat of materials) {
      for (const value of Object.values(mat)) {
        if (value instanceof THREE.Texture) {
          value.dispose();
        }
      }
      mat.dispose();
    }
  });
}
```

---

## 3. Abstração de Input Unificada (Teclado + Gamepad com Deadzone)

```typescript
export interface InputFrame {
  moveX: number; // -1..1
  moveY: number; // -1..1
  jump: boolean;
  action: boolean;
}

const DEADZONE = 0.15;

function applyDeadzone(val: number): number {
  return Math.abs(val) < DEADZONE ? 0 : val;
}

export function pollUnifiedInput(keys: Set<string>): InputFrame {
  let moveX = (keys.has('KeyD') || keys.has('ArrowRight') ? 1 : 0) -
              (keys.has('KeyA') || keys.has('ArrowLeft') ? 1 : 0);
  let moveY = (keys.has('KeyS') || keys.has('ArrowDown') ? 1 : 0) -
              (keys.has('KeyW') || keys.has('ArrowUp') ? 1 : 0);
  let jump = keys.has('Space');
  let action = keys.has('KeyE');

  const pad = navigator.getGamepads?.()[0];
  if (pad) {
    const gx = applyDeadzone(pad.axes[0] ?? 0);
    const gy = applyDeadzone(pad.axes[1] ?? 0);
    if (gx !== 0 || gy !== 0) {
      moveX = gx;
      moveY = gy;
    }
    jump = jump || Boolean(pad.buttons[0]?.pressed);
    action = action || Boolean(pad.buttons[2]?.pressed);
  }

  // Normaliza diagonal para evitar andar 1.41x mais rápido
  const len = Math.hypot(moveX, moveY);
  if (len > 1) {
    moveX /= len;
    moveY /= len;
  }

  return { moveX, moveY, jump, action };
}
```

---

## 4. Validação de Input em Servidor Autoritativo (Socket.IO)

```typescript
export interface ClientInputPacket {
  seq: number;
  moveX: number;
  moveZ: number;
  yaw: number;
  throwAction: boolean;
}

export function sanitizeInputPacket(raw: unknown): ClientInputPacket | null {
  if (!raw || typeof raw !== 'object') return null;
  const p = raw as Record<string, unknown>;
  const moveX = Number(p.moveX);
  const moveZ = Number(p.moveZ);
  const yaw = Number(p.yaw);
  const seq = Number(p.seq);
  if (![moveX, moveZ, yaw, seq].every(Number.isFinite)) return null;

  // Clamp para impedir speed-hack via vetor > 1
  const mag = Math.hypot(moveX, moveZ);
  const scale = mag > 1 ? 1 / mag : 1;
  return {
    seq: Math.max(0, Math.floor(seq)),
    moveX: moveX * scale,
    moveZ: moveZ * scale,
    yaw,
    throwAction: Boolean(p.throwAction),
  };
}
```

---

## 5. Janela Electron Hardened para Jogos Desktop

```js
const win = new BrowserWindow({
  width: 1280,
  height: 720,
  backgroundColor: '#000000',
  autoHideMenuBar: true,
  webPreferences: {
    contextIsolation: true,
    nodeIntegration: false,
    sandbox: true,
    preload: path.join(__dirname, 'preload.cjs'),
  },
});
```
