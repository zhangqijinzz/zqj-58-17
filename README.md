# 触觉节拍游戏 - 核心技术链路文档

## 目录

1. [项目概述](#项目概述)
2. [数据流转总图](#数据流转总图)
3. [游戏状态生命周期](#游戏状态生命周期)
4. [判定精度窗口说明](#判定精度窗口说明)
5. [Canvas 渲染管线](#canvas-渲染管线)
6. [按键命中判定逻辑](#按键命中判定逻辑)
7. [计分与连击累积规则](#计分与连击累积规则)
8. [结算页评分计算](#结算页评分计算)
9. [震动反馈策略](#震动反馈策略)
10. [震动波形复盘展示](#震动波形复盘展示)

---

## 项目概述

**触觉节拍**是一款基于 Web 的多感官音乐节奏游戏，融合视觉、听觉和触觉反馈，为玩家提供沉浸式的节奏体验。项目采用 React + TypeScript + Vite 技术栈，使用 Zustand 进行状态管理，Canvas 2D 实现游戏渲染，Web Vibration API 提供触觉反馈。

**核心技术栈：**
- 前端框架：React 18 + TypeScript
- 构建工具：Vite 5
- 状态管理：Zustand
- 路由方案：React Router 6
- 游戏渲染：HTML5 Canvas 2D API
- 动画库：Framer Motion
- 样式方案：TailwindCSS 3

---

## 数据流转总图

### 完整游戏链路 Mermaid 图

```mermaid
graph TD
    %% 阶段1: 关卡选择
    A[玩家进入 /game] --> B[GameLandingPage 渲染]
    B --> C[从 Zustand Store 获取 levels 列表]
    C --> D[难度/风格筛选]
    D --> E[渲染 LevelCard 列表]
    E --> F[玩家点击关卡卡片]
    F --> G[setCurrentLevel(level) 存储选中关卡]
    G --> H[triggerVibration(30) 轻震动反馈]
    H --> I[导航至 /game/play/:levelId]

    %% 阶段2: 游戏准备
    I --> J[GamePlayPage 渲染]
    J --> K[从 Store 获取 currentLevel]
    K --> L[显示准备界面 - 展示歌曲信息和按键说明]
    L --> M[玩家点击"开始游戏"]
    M --> N[resetGameState() 重置游戏状态]
    N --> O[startGame() 设置 isPlaying=true]
    O --> P[记录 startTimeRef = performance.now()]
    P --> Q[启动 Canvas 渲染循环 requestAnimationFrame]

    %% 阶段3: 游戏核心循环
    Q --> R{游戏循环}
    R --> S[计算 currentTime = now - startTime - pausedTime]
    S --> T[updateGameTime(time) 更新 Store 时间]
    T --> U[检测超时: currentTime >= totalDuration ?]
    U -->|是| V[endGame() → 导航至 /game/result]
    U -->|否| W[检测 Miss: note.time - currentTime > MISS_WINDOW]
    W --> X[自动 registerHit({type:'miss', score:0})]
    X --> Y[绘制背景、轨道、判定线]
    Y --> Z[根据 FALL_DURATION 计算音符 Y 坐标]
    Z --> AA[绘制所有未命中音符]
    AA --> AB[更新并绘制粒子系统]
    AB --> AC[更新并绘制命中特效]
    AC --> AD[requestAnimationFrame 下一帧]
    AD --> R

    %% 阶段4: 按键交互
    AE[玩家按键 D/F/J/K] --> AF[handleKeyPress(lane)]
    AF --> AG[judgeHit(lane, currentTime) 判定]
    AG --> AH[计算 timeDiff = |note.time - currentTime|]
    AH --> AI[根据时间窗口返回 HitResult]
    AI --> AJ[registerHit(result) 更新 Store]
    AJ --> AK[addHitEffect(lane, type) 添加视觉特效]
    AK --> AL[triggerVibration(pattern) 触觉反馈]
    AL --> AM[createParticles(x, y, color, count) 粒子爆发]
    AM --> AN[检测连击里程碑: combo % 50 === 0]
    AN -->|是| AO[特殊震动 + COMBO 动画]

    %% 阶段5: 结算展示
    V --> AP[GameResultPage 渲染]
    AP --> AQ[从 Store 获取 gameState]
    AQ --> AR[计算 accuracy = 加权得分 / 满分]
    AR --> AS[根据 accuracy 计算 Rank (S/A/B/C/D)]
    AS --> AT[展示最终分数、最大连击、准确率]
    AT --> AU[展示判定统计 (Perfect/Great/Good/Miss)]
    AU --> AV[WaveformVisualizer 展示震动波形复盘]
    AV --> AW[玩家操作: 再玩一次 / 重新挑战 / 返回选曲]
    AW -->|再玩一次| AX[resetGameState() → /game/play]
    AW -->|返回选曲| AY[setCurrentLevel(null) → resetGameState() → /game]

    %% 暂停流程
    R --> BA[玩家按 ESC/空格]
    BA --> BB[togglePause()]
    BB -->|暂停中| BC[pauseGame() → isPaused=true]
    BC --> BD[记录暂停时间点]
    BD --> BE[显示暂停菜单]
    BE --> BF[继续/重开/退出]
    BF -->|继续| BG[resumeGame() → 累加 pausedTime → 恢复循环]
    BF -->|重开| BH[handleRestart() → 重置所有状态 → 重新开始]
    BF -->|退出| BI[handleExit() → endGame() → /game]
```

### 数据流状态变化表

| 阶段 | 触发动作 | Zustand 状态变化 | 关键函数 | 所在文件 |
|------|---------|-----------------|---------|---------|
| 选关 | 点击关卡卡片 | `currentLevel = level` | `setCurrentLevel(level)` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L61) |
| 准备 | 点击开始 | `gameState = {...initial, isPlaying: true}` | `startGame()` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L76-L79) |
| 游戏中 | 每帧更新 | `gameState.currentTime = time` | `updateGameTime(time)` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L96-L99) |
| 按键 | 命中判定 | `score`, `combo`, `maxCombo`, `hitCount` 更新 | `registerHit(result)` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L101-L116) |
| 超时 | 音符过判定线 | `hitCount.miss += 1`, `combo = 0` | `registerHit({type:'miss'})` | [GamePlayPage.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L287-L296) |
| 暂停 | ESC/空格 | `gameState.isPaused = true/false` | `pauseGame()` / `resumeGame()` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L81-L89) |
| 结束 | 歌曲结束 | `gameState.isPlaying = false` | `endGame()` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L91-L94) |
| 结算 | 页面加载 | 读取 `gameState` 计算结果 | `useMemo()` 计算 | [GameResultPage.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GameResultPage.tsx#L68-L82) |
| 重玩 | 再玩一次 | `gameState = initialGameState` | `resetGameState()` | [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L118) |

---

## 游戏状态生命周期

### Zustand 游戏状态定义

```typescript
// [types/index.ts:154-167](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/types/index.ts#L154-L167)
interface GameState {
  isPlaying: boolean;      // 是否正在游戏
  isPaused: boolean;       // 是否暂停
  currentTime: number;     // 当前游戏时间 (ms)
  score: number;           // 总分数
  combo: number;           // 当前连击数
  maxCombo: number;        // 最大连击数
  hitCount: {              // 各判定计数
    perfect: number;
    great: number;
    good: number;
    miss: number;
  };
}
```

### 状态生命周期流转图

```mermaid
stateDiagram-v2
    [*] --> IDLE: 初始状态
    IDLE --> READY: setCurrentLevel(level)
    READY --> PLAYING: startGame()
    
    state PLAYING {
        [*] --> RUNNING: 游戏进行中
        RUNNING --> PAUSED: pauseGame()
        PAUSED --> RUNNING: resumeGame()
        RUNNING --> ENDED: 歌曲结束 / endGame()
        PAUSED --> ENDED: 退出游戏 / endGame()
    }
    
    PLAYING --> RESULT: 导航至结算页
    RESULT --> IDLE: 返回选曲 / resetGameState()
    RESULT --> PLAYING: 再玩一次 / resetGameState() + startGame()
    
    note left of IDLE
     gameState = {
       isPlaying: false,
       isPaused: false,
       currentTime: 0,
       score: 0,
       combo: 0,
       maxCombo: 0,
       hitCount: { perfect:0, great:0, good:0, miss:0 }
     }
    end note
    
    note right of PLAYING
     每帧更新:
     - currentTime 递增
     - 音符过线自动 Miss
     - 按键触发 registerHit
     - combo 连击累积
     - score 分数累积
    end note
```

### 状态变化触发条件详解

#### 1. `startGame()` - 游戏开始

**触发时机：** 玩家在准备界面点击"开始游戏"按钮

**代码位置：** [store/index.ts:76-79](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L76-L79)

```typescript
startGame: () =>
  set({
    gameState: { ...initialGameState, isPlaying: true },
  }),
```

**状态变化：**
- `isPlaying`: `false` → `true`
- 其余字段重置为初始值

---

#### 2. `updateGameTime(time)` - 时间更新

**触发时机：** Canvas 渲染循环每帧调用

**代码位置：** [store/index.ts:96-99](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L96-L99)

```typescript
updateGameTime: (time) =>
  set((state) => ({
    gameState: { ...state.gameState, currentTime: time },
  })),
```

**状态变化：**
- `currentTime`: 更新为当前游戏时间（毫秒）
- 调用频率：约 60 次/秒（与显示器刷新率同步）

---

#### 3. `registerHit(result)` - 命中注册

**触发时机：** 
1. 玩家按键并成功判定
2. 音符超过判定线自动判定为 Miss

**代码位置：** [store/index.ts:101-116](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L101-L116)

```typescript
registerHit: (result) =>
  set((state) => {
    const newCombo = result.type === 'miss' ? 0 : state.gameState.combo + 1;
    return {
      gameState: {
        ...state.gameState,
        score: state.gameState.score + result.score * (1 + newCombo * 0.01),
        combo: newCombo,
        maxCombo: Math.max(state.gameState.maxCombo, newCombo),
        hitCount: {
          ...state.gameState.hitCount,
          [result.type]: state.gameState.hitCount[result.type] + 1,
        },
      },
    };
  }),
```

**状态变化：**
- `score`: 累加 `result.score * (1 + newCombo * 0.01)`（包含连击加成）
- `combo`: Miss 时归零，否则 +1
- `maxCombo`: 更新历史最大值
- `hitCount[type]`: 对应判定类型计数 +1

---

#### 4. `pauseGame()` / `resumeGame()` - 暂停恢复

**触发时机：** 玩家按下 ESC 或空格键

**代码位置：** [store/index.ts:81-89](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L81-L89)

```typescript
pauseGame: () =>
  set((state) => ({
    gameState: { ...state.gameState, isPaused: true },
  })),

resumeGame: () =>
  set((state) => ({
    gameState: { ...state.gameState, isPaused: false },
  })),
```

**状态变化：**
- `isPaused`: `true` / `false` 切换
- 暂停期间 `currentTime` 停止更新，恢复后通过 `pausedTimeRef` 补偿

---

#### 5. `endGame()` - 游戏结束

**触发时机：** 
1. 歌曲播放完毕（`currentTime >= totalDuration`）
2. 玩家主动退出

**代码位置：** [store/index.ts:91-94](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L91-L94)

```typescript
endGame: () =>
  set((state) => ({
    gameState: { ...state.gameState, isPlaying: false, isPaused: false },
  })),
```

**状态变化：**
- `isPlaying`: `true` → `false`
- `isPaused`: `true` → `false`
- 其余字段保持最终值用于结算展示

---

#### 6. `resetGameState()` - 状态重置

**触发时机：** 重新开始游戏或返回选曲

**代码位置：** [store/index.ts:118](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L118)

```typescript
resetGameState: () => set({ gameState: initialGameState }),
```

**状态变化：** 所有字段重置为初始值

---

## 判定精度窗口说明

### 时间窗口定义

游戏采用四档判定等级，基于按键时间与音符目标时间的差值（`timeDiff = |note.time - currentTime|`）进行判定。

**代码位置：** [GamePlayPage.tsx:32-35](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L32-L35)

```typescript
const PERFECT_WINDOW = 50;   // ±50ms
const GREAT_WINDOW = 100;    // ±100ms
const GOOD_WINDOW = 150;     // ±150ms
const MISS_WINDOW = 200;     // ±200ms
```

### 判定窗口可视化

```mermaid
graph LR
    subgraph "时间轴 (以 note.time 为中心)"
        A[-200ms] --> B[-150ms]
        B --> C[-100ms]
        C --> D[-50ms]
        D --> E[0ms]
        E --> F[50ms]
        F --> G[100ms]
        G --> H[150ms]
        H --> I[200ms]
    end
    
    subgraph "判定区间"
        MISS1( Miss<br/>≤ -150ms ) -.-> A
        B -.-> GOOD1( Good<br/>-150 ~ -100ms )
        C -.-> GREAT1( Great<br/>-100 ~ -50ms )
        D -.-> PERFECT( Perfect<br/>±50ms )
        F -.-> GREAT2( Great<br/>50 ~ 100ms )
        G -.-> GOOD2( Good<br/>100 ~ 150ms )
        H -.-> MISS2( Miss<br/>> 150ms )
    end
    
    style PERFECT fill:#FF00E5,stroke:#FF00E5,color:#fff
    style GREAT1 fill:#00F5FF,stroke:#00F5FF,color:#fff
    style GREAT2 fill:#00F5FF,stroke:#00F5FF,color:#fff
    style GOOD1 fill:#39FF14,stroke:#39FF14,color:#fff
    style GOOD2 fill:#39FF14,stroke:#39FF14,color:#fff
    style MISS1 fill:#FF6B35,stroke:#FF6B35,color:#fff
    style MISS2 fill:#FF6B35,stroke:#FF6B35,color:#fff
```

### 判定逻辑流程图

```mermaid
flowchart TD
    A[按键触发 handleKeyPress] --> B[获取 currentTime]
    B --> C[筛选该轨道未命中音符]
    C --> D{存在候选音符?}
    D -->|否| E[无判定 - 空按键震动]
    D -->|是| F[获取最近音符 note]
    F --> G[计算 timeDiff = |note.time - currentTime|]
    G --> H[标记音符已命中 activeNotes.add(index)]
    H --> I{timeDiff <= 50ms?}
    I -->|是| J[Perfect - 300分]
    I -->|否| K{timeDiff <= 100ms?}
    K -->|是| L[Great - 200分]
    K -->|否| M{timeDiff <= 150ms?}
    M -->|是| N[Good - 100分]
    M -->|否| O[Miss - 0分]
    
    J --> P[registerHit(result)]
    L --> P
    N --> P
    O --> P
    
    P --> Q[视觉特效 + 震动反馈 + 粒子系统]
```

### 判定参数表

| 判定等级 | 时间窗口 | 基础分数 | 颜色 | 震动模式 | 粒子数量 |
|---------|---------|---------|------|---------|---------|
| **Perfect** | ±50ms | 300 | `#FF00E5` (霓虹粉) | `[80, 20, 80, 20, 80]` | 40 + 3×10 |
| **Great** | ±100ms | 200 | `#00F5FF` (霓虹青) | `[60, 20, 60]` | 25 |
| **Good** | ±150ms | 100 | `#39FF14` (霓虹绿) | `[40, 30, 40]` | 12 |
| **Miss** | >150ms | 0 | `#FF6B35` (活力橙) | `[100, 50, 100]` | 0 |

### 自动 Miss 判定

当音符经过判定线后超过 MISS_WINDOW（200ms）仍未被玩家击中时，系统会自动判定为 Miss。

**代码位置：** [GamePlayPage.tsx:287-296](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L287-L296)

```typescript
notes.forEach((note, index) => {
  if (
    !activeNotesRef.current.has(index) &&
    currentTime - note.time > MISS_WINDOW
  ) {
    activeNotesRef.current.add(index);
    registerHit({ type: 'miss', score: 0 });
    addHitEffect(note.lane, 'miss');
  }
});
```

---

## Canvas 渲染管线

### 渲染架构图

```mermaid
graph TD
    A[requestAnimationFrame 触发] --> B[计算当前 currentTime]
    B --> C[更新游戏状态 updateGameTime]
    C --> D[检测自动 Miss]
    D --> E[清空画布 ctx.clearRect]
    
    subgraph "背景层"
        E --> F[绘制径向渐变背景]
        F --> G[绘制 4 条轨道渐变]
        G --> H[绘制轨道分隔线]
    end
    
    subgraph "判定线层"
        H --> I[绘制动态判定线<br/>带脉冲和发光效果]
        I --> J[绘制按键区域高亮<br/>响应按键状态]
    end
    
    subgraph "音符层"
        J --> K[遍历所有未命中音符]
        K --> L[计算音符 Y 坐标<br/>noteY = hitY - (currentTime - note.time)/FALL_DURATION * hitY]
        L --> M[绘制圆角矩形音符<br/>带渐变和阴影]
    end
    
    subgraph "特效层"
        M --> N[更新粒子位置<br/>重力 + 速度衰减]
        N --> O[绘制粒子<br/>alpha 渐变消失]
        O --> P[更新命中特效<br/>圆环扩散]
        P --> Q[绘制命中特效]
    end
    
    Q --> R[requestAnimationFrame 下一帧]
```

### 关键渲染参数

**代码位置：** [GamePlayPage.tsx:30-37](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L30-L37)

```typescript
const LANE_KEYS = ['d', 'f', 'j', 'k'] as const;
const LANE_COLORS = ['#00F5FF', '#A855F7', '#FF6B35', '#FF00E5'];
const FALL_DURATION = 2000;  // 音符下落时间 (ms)
const LANE_COUNT = 4;        // 轨道数量
```

### 音符渲染公式

音符的 Y 坐标基于线性插值计算，确保音符从顶部下落到判定线的时间恒为 `FALL_DURATION`（2秒）：

```
noteY = hitY - noteProgress * hitY
其中:
  noteProgress = (currentTime - note.time) / FALL_DURATION
  hitY = canvasHeight * 0.85  (判定线位置)
```

**代码位置：** [GamePlayPage.tsx:364-365](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L364-L365)

### 视觉特效系统

#### 1. 粒子系统

**数据结构：**
```typescript
interface Particle {
  id: number;
  x: number; y: number;      // 位置
  vx: number; vy: number;    // 速度
  life: number; maxLife: number;  // 生命值
  color: string;             // 颜色
  size: number;              // 大小
}
```

**更新规则：** [GamePlayPage.tsx:399-419](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L399-L419)
- 位置：`x += vx`, `y += vy`
- 重力：`vy += 0.15`
- 衰减：`life -= 0.02`
- 透明度：`alpha = life / maxLife`

#### 2. 命中特效环

**代码位置：** [GamePlayPage.tsx:421-457](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L421-L457)

```
圆环动画 (500ms 周期):
  - progress = elapsed / 500
  - scale = 1 + progress * 0.5
  - alpha = 1 - progress
  - radius = 40 * scale
```

---

## 按键命中判定逻辑

### 判定函数 `judgeHit`

**代码位置：** [GamePlayPage.tsx:104-132](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L104-L132)

```typescript
const judgeHit = useCallback((lane: number, currentTime: number): HitResult | null => {
  // 1. 筛选候选音符: 同轨道、未命中、时间差 < MISS_WINDOW
  const laneNotes = notes.filter(
    (note, index) =>
      note.lane === lane &&
      !activeNotesRef.current.has(index) &&
      Math.abs(note.time - currentTime) < MISS_WINDOW
  );

  if (laneNotes.length === 0) return null;

  // 2. 获取最近的音符
  const noteIndex = notes.indexOf(laneNotes[0]);
  const note = laneNotes[0];
  const timeDiff = Math.abs(note.time - currentTime);

  // 3. 标记为已处理（防止重复判定）
  activeNotesRef.current.add(noteIndex);

  // 4. 根据时间差返回判定结果
  let result: HitResult;
  if (timeDiff <= PERFECT_WINDOW) {
    result = { type: 'perfect', score: 300 };
  } else if (timeDiff <= GREAT_WINDOW) {
    result = { type: 'great', score: 200 };
  } else if (timeDiff <= GOOD_WINDOW) {
    result = { type: 'good', score: 100 };
  } else {
    result = { type: 'miss', score: 0 };
  }

  return result;
}, [notes]);
```

### 按键处理流程 `handleKeyPress`

**代码位置：** [GamePlayPage.tsx:134-195](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L134-L195)

```mermaid
flowchart TD
    A[按键事件触发] --> B{游戏暂停或准备中?}
    B -->|是| C[忽略]
    B -->|否| D[计算 currentTime]
    D --> E[调用 judgeHit(lane, currentTime)]
    E --> F{有判定结果?}
    
    F -->|否| G[触发轻震动 [30,20,30]]
    
    F -->|是| H[记录 prevCombo]
    H --> I[registerHit(result) 更新状态]
    I --> J[addHitEffect(lane, type) 视觉特效]
    J --> K[根据判定等级触发震动]
    K --> L[设置屏幕闪烁 screenFlash]
    L --> M[计算命中点坐标]
    M --> N[创建粒子爆发]
    N --> O{Perfect?}
    O -->|是| P[延迟创建 3 组额外粒子]
    O -->|否| Q
    P --> Q[检测连击里程碑]
    Q -->{combo % 50 === 0?}
    -->|是| R[显示 COMBO 动画 + 特殊震动]
    -->|否| S[结束]
```

### 按键监听

**代码位置：** [GamePlayPage.tsx:218-244](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L218-L244)

```typescript
// 支持键盘和触摸两种输入方式
// 键盘: D F J K 对应 4 个轨道
// 触摸: 点击底部按钮
```

---

## 计分与连击累积规则

### 计分公式

**代码位置：** [store/index.ts:107](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts#L107)

```typescript
score += result.score * (1 + newCombo * 0.01)
```

**公式详解：**
```
最终得分 = 基础分数 × (1 + 连击数 × 1%)

其中:
- 基础分数: Perfect=300, Great=200, Good=100, Miss=0
- 连击加成: 每 1 连击增加 1% 得分（无上限）
- newCombo: 本次命中后的新连击数
```

### 计分示例

| 连击数 | Perfect 得分 | Great 得分 | Good 得分 |
|-------|-------------|-----------|----------|
| 1 | 300 × 1.01 = 303 | 200 × 1.01 = 202 | 100 × 1.01 = 101 |
| 10 | 300 × 1.10 = 330 | 200 × 1.10 = 220 | 100 × 1.10 = 110 |
| 50 | 300 × 1.50 = 450 | 200 × 1.50 = 300 | 100 × 1.50 = 150 |
| 100 | 300 × 2.00 = 600 | 200 × 2.00 = 400 | 100 × 2.00 = 200 |
| 500 | 300 × 6.00 = 1800 | 200 × 6.00 = 1200 | 100 × 6.00 = 600 |

### 连击累积规则

```mermaid
graph TD
    A[按键判定] --> B{判定类型?}
    B -->|Miss| C[combo = 0]
    B -->|Perfect/Great/Good| D[combo += 1]
    D --> E{combo > maxCombo?}
    E -->|是| F[maxCombo = combo]
    E -->|否| G[保持 maxCombo]
    C --> H{combo % 50 === 0?}
    D --> H
    H -->|是| I[触发连击里程碑特效]
    H -->|否| J[无特殊处理]
    F --> J
    G --> J
    I --> J
```

### 连击里程碑

**代码位置：** [GamePlayPage.tsx:186-191](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L186-L191)

当连击数达到 50 的倍数时（50, 100, 150, ...），触发：
1. 屏幕中央显示 "XXX COMBO!" 动画
2. 特殊震动模式：`[100, 50, 100, 50, 100, 50, 100]`
3. 动画持续 1.5 秒

---

## 结算页评分计算

### 准确率计算

**代码位置：** [GameResultPage.tsx:68-82](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GameResultPage.tsx#L68-L82)

```typescript
const { accuracy, rank, totalNotes } = useMemo(() => {
  const { perfect, great, good, miss } = gameState.hitCount;
  const total = perfect + great + good + miss;
  
  // 加权得分: Perfect=100, Great=80, Good=50, Miss=0
  const weightedScore = perfect * 100 + great * 80 + good * 50;
  const maxScore = total * 100;  // 理论满分
  const acc = total > 0 ? (weightedScore / maxScore) * 100 : 0;

  // 评级
  let r: Rank = 'D';
  if (acc >= 95) r = 'S';
  else if (acc >= 90) r = 'A';
  else if (acc >= 80) r = 'B';
  else if (acc >= 70) r = 'C';

  return { accuracy: acc, rank: r, totalNotes: total };
}, [gameState.hitCount]);
```

### 评分权重表

| 判定 | 权重 |
|-----|------|
| Perfect | 100 |
| Great | 80 |
| Good | 50 |
| Miss | 0 |

### 评级标准

| 评级 | 准确率要求 | 星级 |
|-----|-----------|------|
| **S** | ≥ 95% | ★★★★★ |
| **A** | ≥ 90% | ★★★★☆ |
| **B** | ≥ 80% | ★★★☆☆ |
| **C** | ≥ 70% | ★★☆☆☆ |
| **D** | < 70% | ★☆☆☆☆ |

### 准确率计算示例

假设某局游戏判定统计：
- Perfect: 80
- Great: 15
- Good: 5
- Miss: 0

```
加权得分 = 80×100 + 15×80 + 5×50 + 0×0 = 8000 + 1200 + 250 = 9450
理论满分 = (80+15+5+0) × 100 = 10000
准确率 = 9450 / 10000 × 100% = 94.5%
评级 = A (94.5% < 95%)
```

---

## 震动反馈策略

### 震动 API 封装

**代码位置：** [utils/vibration.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/utils/vibration.ts)

```typescript
// 基础震动触发
export const triggerVibration = (pattern: number | number[]): void => {
  if ('vibrate' in navigator) {
    try {
      navigator.vibrate(pattern);
    } catch (e) {
      console.warn('Vibration not supported:', e);
    }
  }
};
```

### 判定等级震动模式

**代码位置：** [GamePlayPage.tsx:145-151](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L145-L151)

```typescript
const vibrationPatterns: Record<HitResult['type'], number[]> = {
  perfect: [80, 20, 80, 20, 80],    // 3次短脉冲 - 强烈反馈
  great: [60, 20, 60],              // 2次中脉冲 - 中等反馈
  good: [40, 30, 40],               // 2次轻脉冲 - 轻柔反馈
  miss: [100, 50, 100],             // 2次长脉冲 - 错误提醒
};
```

### 震动模式波形图

```mermaid
graph LR
    subgraph "Perfect: [80,20,80,20,80]"
        P1[80ms ON] --> P2[20ms OFF]
        P2 --> P3[80ms ON]
        P3 --> P4[20ms OFF]
        P4 --> P5[80ms ON]
    end
    
    subgraph "Great: [60,20,60]"
        G1[60ms ON] --> G2[20ms OFF]
        G2 --> G3[60ms ON]
    end
    
    subgraph "Good: [40,30,40]"
        O1[40ms ON] --> O2[30ms OFF]
        O2 --> O3[40ms ON]
    end
    
    subgraph "Miss: [100,50,100]"
        M1[100ms ON] --> M2[50ms OFF]
        M2 --> M3[100ms ON]
    end
    
    style P1 fill:#FF00E5
    style P3 fill:#FF00E5
    style P5 fill:#FF00E5
    style G1 fill:#00F5FF
    style G3 fill:#00F5FF
    style O1 fill:#39FF14
    style O3 fill:#39FF14
    style M1 fill:#FF6B35
    style M3 fill:#FF6B35
```

### 震动策略差异表

| 场景 | 触发时机 | 震动模式 | 强度说明 | 代码位置 |
|-----|---------|---------|---------|---------|
| **Perfect** | 完美命中 | `[80,20,80,20,80]` | 最强 - 3次短促有力的脉冲，节奏感强 | [GamePlayPage.tsx:146](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L146) |
| **Great** | 优秀命中 | `[60,20,60]` | 较强 - 2次中等脉冲 | [GamePlayPage.tsx:147](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L147) |
| **Good** | 良好命中 | `[40,30,40]` | 较弱 - 2次轻微脉冲，间隔稍长 | [GamePlayPage.tsx:148](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L148) |
| **Miss** | 错过或误触 | `[100,50,100]` | 长震动 - 持续时间长，提醒错误 | [GamePlayPage.tsx:149](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L149) |
| **空按键** | 无音符时按键 | `[30,20,30]` | 极弱 - 轻微反馈 | [GamePlayPage.tsx:193](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L193) |
| **连击里程碑** | 每 50 连击 | `[100,50,100,50,100,50,100]` | 庆典模式 - 7次脉冲，庆祝 | [GamePlayPage.tsx:189](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx#L189) |
| **UI 点击** | 按钮/筛选 | `20` 或 `30` | 轻微 - 基础触觉反馈 | 多处 |

### 震动序列播放器

**代码位置：** [utils/vibration.ts:23-50](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/utils/vibration.ts#L23-L50)

```typescript
// 支持播放完整的震动序列（用于歌曲预览等场景）
export const playVibrationSequence = (
  sequence: VibrationSequence,
  intensity: number = 1.0,
  onBeat?: (beat: VibrationBeat) => void
): () => void => {
  const timeouts: number[] = [];
  const startTime = performance.now();

  sequence.beats.forEach((beat) => {
    const timeout = window.setTimeout(() => {
      const adjustedDuration = beat.duration * intensity;
      const adjustedIntensity = beat.intensity * intensity;

      if (adjustedIntensity > 0.3) {
        triggerVibration(Math.floor(adjustedDuration));
      }

      onBeat?.(beat);
    }, beat.time);

    timeouts.push(timeout);
  });

  return () => {
    timeouts.forEach((t) => clearTimeout(t));
    stopVibration();
  };
};
```

### 波形转震动模式

**代码位置：** [utils/vibration.ts:52-65](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/utils/vibration.ts#L52-L65)

```typescript
// 根据波形类型生成不同的震动模式
export const beatToVibrationPattern = (beat: VibrationBeat, intensity: number = 1.0): number[] => {
  const duration = Math.floor(beat.duration * intensity);
  const gap = Math.floor(50 * intensity);

  switch (beat.waveform) {
    case 'square':      // 方波 - 均匀脉冲
      return [duration, gap, duration, gap, duration];
    case 'sawtooth':    // 锯齿波 - 渐强脉冲
      return [Math.floor(duration * 0.3), gap, Math.floor(duration * 0.6), gap, duration];
    case 'sine':        // 正弦波 - 单次震动
    default:
      return [duration];
  }
};
```

---

## 震动波形复盘展示

### WaveformVisualizer 组件

**代码位置：** [components/WaveformVisualizer.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/components/WaveformVisualizer.tsx)

### 组件属性

```typescript
interface WaveformVisualizerProps {
  sequence?: VibrationSequence;  // 震动序列数据
  isPlaying?: boolean;           // 是否播放动画
  currentTime?: number;          // 当前播放位置 (ms)
  height?: number;               // 组件高度
  barCount?: number;             // 柱状图数量
  color?: string;                // 主色调
}
```

### 渲染原理

```mermaid
graph TD
    A[接收 sequence 数据] --> B[将时间轴分 barCount 段]
    B --> C[每段查找最近的 beat]
    C --> D[有 beat 则使用 beat.intensity]
    C --> E[无 beat 则使用随机低强度]
    D --> F[生成 bars 强度数组]
    E --> F
    F --> G[Canvas 绘制循环]
    
    subgraph "每帧绘制"
        G --> H[清除画布]
        H --> I[遍历每根柱子]
        I --> J{isPlaying?}
        J -->|是| K[应用正弦波动画<br/>barHeight *= sin(phase + i*0.15) * 0.3 + 0.7]
        J -->|否| L{已播放过?}
        L -->|是| M[barHeight = h * intensity]
        L -->|否| N[barHeight = h * intensity * 0.3]
        K --> O[创建渐变色]
        M --> O
        N --> O
        O --> P[绘制圆角矩形 + 阴影]
    end
    
    P --> Q[绘制进度指示线]
    Q --> R[requestAnimationFrame 下一帧]
```

### 颜色规则

- **已播放区域**（`currentTime / totalDuration > i / barCount`）：
  - 渐变：`#A855F7` → `#FF6B35`（紫 → 橙）
- **未播放区域**：
  - 渐变：`color` → `color60`（主色 → 半透明主色）

### 进度指示器

**代码位置：** [WaveformVisualizer.tsx:91-97](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/components/WaveformVisualizer.tsx#L91-L97)

```typescript
if (sequence) {
  const progressX = (currentTime / sequence.totalDuration) * w;
  ctx.fillStyle = '#FF00E5';
  ctx.shadowColor = '#FF00E5';
  ctx.shadowBlur = 10;
  ctx.fillRect(progressX - 1, 0, 2, h);
}
```

### 复用场景

| 页面 | 用途 | 配置 |
|-----|------|------|
| **LevelCard** | 关卡卡片预览 | `height=36, barCount=40` |
| **GamePlayPage** | 游戏实时波形 | `height=200, barCount=24, isPlaying=true` |
| **GameResultPage** | 结算波形复盘 | `height=120, barCount=80, isPlaying=false` |

---

## 核心文件索引

| 文件路径 | 功能说明 |
|---------|---------|
| [store/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/store/index.ts) | Zustand 状态管理，游戏状态生命周期 |
| [types/index.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/types/index.ts) | TypeScript 类型定义 |
| [pages/GameLandingPage.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GameLandingPage.tsx) | 关卡选择页 |
| [pages/GamePlayPage.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GamePlayPage.tsx) | 游戏核心页 - Canvas 渲染、判定逻辑 |
| [pages/GameResultPage.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/pages/GameResultPage.tsx) | 结算页 - 评分计算、波形复盘 |
| [utils/vibration.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/utils/vibration.ts) | 震动反馈策略 |
| [components/WaveformVisualizer.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/components/WaveformVisualizer.tsx) | 波形可视化组件 |
| [components/LevelCard.tsx](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/components/LevelCard.tsx) | 关卡卡片组件 |
| [data/mockData.ts](file:///Users/zqj/Desktop/zqj-58/zqj-58-代码理解-17/zqj-58-17/src/data/mockData.ts) | 谱面生成逻辑和 Mock 数据 |
