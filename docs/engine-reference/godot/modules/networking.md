# Godot 网络 — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.6 更改
- **破坏性更改中的网络部分**: 关于 4.5→4.6 级别的具体内容，请参阅官方迁移指南

### 4.5 更改
- **没有重大的网络 API 破坏性更改** — 核心多人游戏 API 保持稳定

## 当前 API 模式

### 高级多人游戏 (High-Level Multiplayer)
```gdscript
# 服务器
func host_game(port: int = 9999) -> void:
    var peer := ENetMultiplayerPeer.new()
    peer.create_server(port)
    multiplayer.multiplayer_peer = peer
    multiplayer.peer_connected.connect(_on_peer_connected)
    multiplayer.peer_disconnected.connect(_on_peer_disconnected)

# 客户端
func join_game(address: String, port: int = 9999) -> void:
    var peer := ENetMultiplayerPeer.new()
    peer.create_client(address, port)
    multiplayer.multiplayer_peer = peer
```

### RPCs (远程过程调用)
```gdscript
# 服务器权威模式
@rpc("any_peer", "call_local", "reliable")
func request_action(action_data: Dictionary) -> void:
    if not multiplayer.is_server():
        return
    # 在服务器上验证，然后广播
    _execute_action.rpc(action_data)

@rpc("authority", "call_local", "reliable")
func _execute_action(action_data: Dictionary) -> void:
    # 所有对等端(peers)执行已验证的操作
    pass
```

### MultiplayerSpawner 和 MultiplayerSynchronizer
```gdscript
# 使用 MultiplayerSpawner 进行自动节点复制
# 使用 MultiplayerSynchronizer 进行属性同步

# MultiplayerSynchronizer 设置:
# 1. 添加为要同步的节点的子节点
# 2. 在编辑器中配置要复制的属性
# 3. 设置可见性过滤器(visibility filters)以实现相关性(relevancy)控制
```

### SceneMultiplayer 配置
```gdscript
func _ready() -> void:
    var scene_mp := multiplayer as SceneMultiplayer
    scene_mp.auth_callback = _authenticate_peer
    scene_mp.server_relay = false  # 允许点对点直接连接

func _authenticate_peer(id: int, data: PackedByteArray) -> void:
    # 自定义身份验证逻辑
    pass
```

## 常见错误
- 对于客户端到服务器的 RPC，没有使用 `"any_peer"`（默认仅限权威端(authority)）
- 信任客户端数据而没有在服务器端进行验证
- 将 `"unreliable"` 用于游戏状态的更改（仅应用于位置更新）
- 没有在生成的节点上设置多人游戏权威端 (`set_multiplayer_authority()`)