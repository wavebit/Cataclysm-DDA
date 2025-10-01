# Cataclysm: Dark Days Ahead 架构图

## 系统架构层次

```
┌─────────────────────────────────────────────────────────────┐
│                    应用层 (Application Layer)                │
├─────────────────────────────────────────────────────────────┤
│  Main Entry Point → Game Controller → Main Menu/Game Loop   │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                   核心游戏层 (Core Game Layer)               │
├─────────────────────────────────────────────────────────────┤
│  Character System    │  Map System      │  Item System      │
│  ├─ Player Avatar    │  ├─ Overmap     │  ├─ Inventory     │
│  ├─ NPCs            │  ├─ Local Map    │  ├─ Crafting      │
│  └─ Monsters        │  └─ Field System │  └─ Equipment     │
│                                                             │
│  Combat System                                              │
│  ├─ Melee Combat    │  Ranged Combat   │  Magic System     │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                    数据层 (Data Layer)                      │
├─────────────────────────────────────────────────────────────┤
│  JSON Data Files → Item/Monster/Recipe/Map Definitions     │
│  ├─ Modular Content System                                 │
│  ├─ Version Control & Migration                            │
│  └─ Runtime Validation                                     │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                   渲染层 (Rendering Layer)                   │
├─────────────────────────────────────────────────────────────┤
│  Display System                                             │
│  ├─ Text Mode (ncurses)     │  Graphical Mode (SDL2)      │
│  │  └─ Terminal UI          │  │  ├─ Tileset Rendering    │
│  │                          │  │  └─ Sound System         │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                平台抽象层 (Platform Abstraction)              │
├─────────────────────────────────────────────────────────────┤
│  File System │ Input Handling │ Threading │ Localization   │
└─────────────────────────────────────────────────────────────┘
```

## 关键设计模式

### 1. 单例模式
- `game` 类作为全局游戏实例
- 确保游戏状态的唯一性

### 2. 工厂模式
- `item_factory` 用于创建物品实例
- 支持动态物品创建和类型安全

### 3. 观察者模式
- 事件总线系统 (`event_bus`)
- 解耦游戏组件间的通信

### 4. 策略模式
- 不同的游戏模式实现
- 可插拔的行为系统

### 5. 命令模式
- 玩家动作处理系统
- 支持撤销/重做操作

## 数据流架构

```
JSON Files → JSON Loader → Type System → Game Objects
     │              │           │            │
     │              │           │            │
     ▼              ▼           ▼            ▼
Content Data → Validation → Type Safety → Runtime Objects
```

## 模块依赖关系

```
main.cpp
    │
    ▼
game.h/cpp
    │
    ├── character.h/cpp
    ├── map.h/cpp
    ├── item.h/cpp
    └── display.h/cpp
        │
        ├── curses (text mode)
        └── sdl2 (graphical mode)
```