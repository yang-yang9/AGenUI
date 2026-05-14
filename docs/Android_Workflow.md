# AGenUI Android 工作流程图

## 整体架构概览

```mermaid
graph TB
    subgraph App["应用层 (Playground)"]
        Activity["Activity / Fragment"]
    end

    subgraph SDK["SDK 核心层 (Java)"]
        AGenUI["AGenUI\n(单例 · 引擎管理)"]
        SM["SurfaceManager\n(多实例管理器)"]
        NEB["NativeEventBridge\n(JNI 事件桥接)"]
        Surface["Surface\n(UI 画布 / 组件树)"]
        CR["ComponentRegistry\n(组件工厂注册表)"]
        PCR["ParentChildResolver\n(父子关系解析)"]
        CED["ComponentEventDispatcher\n(事件分发器)"]
        Comp["A2UIComponent\n(22 种组件实现)"]
    end

    subgraph Native["Native 层 (C++)"]
        Engine["IAGenUIEngine\n(全局引擎)"]
        NSM["ISurfaceManager\n(多实例上下文)"]
        Parser["TokenParser\nProtocolParser"]
        FCM["FunctionCallManager"]
    end

    Activity -->|"1. 初始化引擎"| AGenUI
    Activity -->|"2. new SurfaceManager(activity)"| SM
    SM -->|"构造时内部调用\nAGenUI.createSurfaceManager()\n获取 instanceId"| AGenUI
    AGenUI -->|JNI| Engine
    SM -->|JNI| NSM
    SM --> NEB
    NEB -->|管理| Surface
    Surface -->|包含| Comp
    CR -->|创建| Comp
    NEB -->|使用| PCR
    Comp -->|事件上报| CED
    CED -->|JNI| NSM
    NSM --> Parser
    NSM --> FCM
    Engine -->|"createSurfaceManager()\n返回 instanceId"| NSM

    style App fill:#1a2332,stroke:#4a9eff,color:#e0e0e0
    style SDK fill:#1a2e1a,stroke:#4caf50,color:#e0e0e0
    style Native fill:#2e2218,stroke:#ff9800,color:#e0e0e0
```

---

## 一、初始化流程

```mermaid
sequenceDiagram
    participant App as 应用层
    participant AG as AGenUI (单例)
    participant CR as ComponentRegistry
    participant SM as SurfaceManager
    participant NEB as NativeEventBridge
    participant CPP as C++ Engine

    Note over App,CPP: 第一阶段：SDK 初始化
    App->>AG: AGenUI.getInstance()
    AG->>AG: 双重检查锁定创建单例

    App->>AG: initialize(Context)
    AG->>CPP: nativeInitAGenUIEngine()
    CPP-->>AG: 引擎实例创建完成
    AG->>CPP: nativeSetWorkdir(path)
    AG->>AG: copyAssetsToSandbox() 复制模板资源
    AG->>CR: registerBuiltInComponents()
    CR->>CR: 注册 22 个内置组件工厂

    Note over App,CPP: 第二阶段：可选配置
    App->>AG: registerComponent(type, factory)
    App->>AG: registerFunction(IFunction)
    AG->>CPP: nativeRegisterFunction()
    App->>AG: registerImageLoader(ImageLoader)
    App->>AG: registerDefaultTheme(theme, designToken)
    AG->>CPP: nativeLoadThemeConfig() / nativeLoadDesignTokenConfig()

    Note over App,CPP: 第三阶段：创建 SurfaceManager
    App->>SM: new SurfaceManager(activity)
    SM->>AG: AGenUI.getInstance().createSurfaceManager()
    AG->>CPP: nativeCreateSurfaceManager()
    CPP-->>AG: 返回 instanceId (int)
    AG-->>SM: instanceId
    SM->>SM: 保存 instanceId
    SM->>NEB: new NativeEventBridge(this, instanceId)
    SM->>SM: addMessageListener(nativeEventBridge)
    SM->>CPP: nativeAddEventListener(instanceId, listener)
```

---

## 二、流式数据接收与渲染流程

> [!IMPORTANT]
> `receiveTextChunk()` 是**同步** JNI 调用，数据送入 C++ 后立即返回。
> C++ 在**子线程**解析完成后，通过 JNI **异步回调** `NativeEventBridge` 的方法。
> `NativeEventBridge` 再通过 `Handler.post()` 将所有 UI 操作**切回主线程**执行。

### 2.1 整体时序

```mermaid
sequenceDiagram
    participant App as 应用层 (主线程)
    participant SM as SurfaceManager
    participant CPP as C++ 引擎 (子线程)
    participant NEB as NativeEventBridge

    Note over App,NEB: 阶段一：开始流式会话
    App->>SM: beginTextStream()
    SM->>CPP: nativeBeginTextStream(instanceId)
    Note over CPP: 清空缓冲区，重置解析状态

    Note over App,NEB: 阶段二：喂数据（可多次调用）
    loop 每收到一段 SSE 数据
        App->>SM: receiveTextChunk(chunk)
        SM->>CPP: nativeReceiveTextChunk(instanceId, chunk)
        Note over CPP: 追加到内部缓冲区<br/>尝试解析完整协议帧
        Note over App: ← 同步调用立即返回<br/>App 继续接收下一段
    end

    Note over CPP,NEB: C++ 解析出完整协议帧后<br/>在子线程异步回调 NativeEventBridge
    CPP-->>NEB: onCreateSurface() / onUpdateComponents() / onDeleteSurface()
    Note over NEB: Handler.post() 切到主线程<br/>执行实际的 UI 操作

    Note over App,NEB: 阶段三：结束会话
    App->>SM: endTextStream()
    SM->>CPP: nativeEndTextStream(instanceId)
    Note over CPP: 清理残余数据，重置状态
```

### 2.2 CreateSurface 回调详细流程

当 C++ 从数据流中解析出 `createSurface` 协议帧后：

```mermaid
sequenceDiagram
    participant CPP as C++ 子线程
    participant JNI as JNI 桥接
    participant NEB as NativeEventBridge
    participant MH as Handler (主线程)
    participant SM as SurfaceManager
    participant Surf as Surface
    participant Listener as ISurfaceManagerListener

    CPP->>JNI: 回调 listener.onCreateSurface(surfaceId, catalogId, theme, sendDataModel, animated)
    JNI->>NEB: onCreateSurface(surfaceId, ...)
    Note over NEB: 当前在 C++ 子线程<br/>不能直接操作 UI

    NEB->>MH: mainHandler.post(Runnable)
    Note over MH: ── 线程切换 ──

    MH->>SM: surfaceManager.createSurface(surfaceId)
    SM->>Surf: new Surface(surfaceId, context, eventDispatcher)
    Surf->>Surf: 内部创建 FrameLayout 根容器
    SM->>SM: surfaces.put(surfaceId, surface)
    SM->>Listener: notifyListenersOnCreate(surface)
    Listener->>Listener: onCreateSurface(surface)<br/>App 将 surface.getContainer()<br/>添加到自己的 ViewTree
```

### 2.3 UpdateComponents 回调详细流程

当 C++ 从数据流中解析出 `updateComponents` 协议帧后：

```mermaid
sequenceDiagram
    participant CPP as C++ 子线程
    participant JNI as JNI 桥接
    participant NEB as NativeEventBridge
    participant MH as Handler (主线程)
    participant PCR as ParentChildResolver
    participant SM as SurfaceManager
    participant Surf as Surface

    CPP->>JNI: 回调 listener.onUpdateComponents(surfaceId, String[] components)
    JNI->>NEB: onUpdateComponents(surfaceId, components)
    Note over NEB: 将 String[] 转为 JSONArray

    NEB->>MH: mainHandler.post(Runnable)
    Note over MH: ── 线程切换 ──

    MH->>SM: surfaceManager.getSurface(surfaceId)
    SM-->>MH: Surface 实例

    Note over MH,PCR: Step 1: 构建父子关系
    MH->>PCR: buildParentMap(components)
    PCR-->>MH: parentMap

    Note over MH,PCR: Step 2: 拓扑排序（保证父先于子）
    MH->>PCR: topologicalSort(components, parentMap)
    PCR-->>MH: sortedIds

    Note over MH,Surf: Step 3: 按拓扑序逐个处理
    loop 遍历 sortedIds
        MH->>MH: processComponent(surface, data, parentId)
        Note over MH: 1. ComponentRegistry 查工厂创建组件<br/>2. surface.addComponent(parentId, comp)<br/>3. 创建 View、应用样式、挂载到父容器
    end

    Note over MH,Surf: Step 4: 处理 Modal 等特殊组件
    MH->>Surf: linkModalComponents()
```

### 2.4 DeleteSurface 回调流程

```mermaid
sequenceDiagram
    participant CPP as C++ 子线程
    participant NEB as NativeEventBridge
    participant MH as Handler (主线程)
    participant SM as SurfaceManager

    CPP-->>NEB: onDeleteSurface(surfaceId)
    NEB->>MH: mainHandler.post(Runnable)
    MH->>SM: surfaceManager.destroySurface(surfaceId)
    SM->>SM: 移除 Surface、清理组件树和 View
```

---

## 三、组件创建详细流程

```mermaid
flowchart TD
    A["processComponent(surface, data, parentId)"] --> B{组件是否已存在?}
    B -->|是| C["返回 false, 跳过"]
    B -->|否| D["ComponentRegistry.createComponent(type, id, props)"]
    D --> E["工厂创建组件实例\ne.g. ButtonComponentFactory"]
    E --> F["设置 surfaceId\n设置 eventDispatcher"]
    F --> G["surface.addComponent(parentId, component)"]

    G --> H{parentId == null?}
    H -->|是: 根组件| I["handleRootComponent()"]
    I --> J["rootComponent = component"]
    J --> K["component.createView(context)"]
    K --> L["container.addView(rootView)"]

    H -->|否: 子组件| M["handleChildComponent()"]
    M --> N["parent.addChild(component)"]
    N --> O["component.createView(context, parentContainer)"]
    O --> P["onCreateView() — 子类实现"]
    P --> Q["applyCommonStyles()\n尺寸/间距/背景/边框"]
    Q --> R["setupClickListener()\n绑定 action 事件"]
    R --> S["parentContainer.addView(childView, index)"]
    S --> T["createChildrenViews()\n递归创建子组件"]

    style A fill:#E3F2FD,stroke:#1565C0
    style C fill:#FFCDD2,stroke:#C62828
    style L fill:#C8E6C9,stroke:#2E7D32
    style T fill:#C8E6C9,stroke:#2E7D32
```

---

## 四、用户交互事件流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant View as Android View
    participant Comp as A2UIComponent
    participant CED as ComponentEventDispatcher
    participant SM as SurfaceManager
    participant CPP as C++ ISurfaceManager
    participant FCM as FunctionCallManager
    participant PF as PlatformFunction
    participant Func as IFunction (业务)

    User->>View: 点击/输入/滑动
    View->>Comp: onClick / onTextChanged / etc.
    Comp->>CED: submitUIAction(surfaceId, componentId, context)
    CED->>SM: submitUIAction(...)
    SM->>CPP: nativeSubmitUIAction(instanceId, surfaceId, componentId, context)
    CPP->>FCM: 路由到功能管理器
    FCM->>PF: IPlatformFunction.callSync(params)
    PF->>Func: IFunction.execute(params)
    Func->>Func: 执行业务逻辑\n(如: Toast, 导航, 网络请求)
    Func-->>PF: FunctionResult
    PF-->>CPP: 返回结果

    Note over CPP,SM: Action 事件路由回调
    CPP->>SM: NativeEventBridge.onActionEventRouted(event)
    SM->>SM: notifyActionEvent(event)
    SM-->>User: ISurfaceManagerListener.onReceiveActionEvent()
```

---

## 五、数据同步流程（UI → 数据模型）

```mermaid
sequenceDiagram
    participant User as 用户
    participant TF as TextFieldComponent
    participant CED as ComponentEventDispatcher
    participant SM as SurfaceManager
    participant CPP as C++ 引擎

    User->>TF: 输入文字
    TF->>TF: onTextChanged(newText)
    TF->>CED: submitUIDataModel(surfaceId, componentId, dataJson)
    CED->>SM: submitUIDataModel(...)
    SM->>CPP: nativeSubmitUIDataModel(instanceId, surfaceId, componentId, dataJson)
    CPP->>CPP: 更新内部数据模型
    Note over CPP: 保持 UI 状态与数据模型同步
```

---

## 六、生命周期管理

```mermaid
stateDiagram-v2
    [*] --> Uninitialized: App 启动

    Uninitialized --> Initialized: AGenUI.initialize()
    note right of Initialized: C++ 引擎创建完成\n内置组件注册完成\n模板资源就绪

    Initialized --> Configured: 注册组件/功能/主题
    note right of Configured: 可选步骤\n注册自定义组件\n注册功能函数\n设置主题

    Configured --> Active: new SurfaceManager(activity)
    note right of Active: 构造时内部调用\nAGenUI.createSurfaceManager()\n获取 instanceId 并创建\nNativeEventBridge

    Active --> Streaming: beginTextStream()
    Streaming --> Streaming: receiveTextChunk() 循环
    Streaming --> Active: endTextStream()

    Active --> Destroying: surfaceManager.destroy()
    Destroying --> Initialized: 内部调用\nAGenUI.destroySurfaceManager(instanceId)

    Initialized --> [*]: AGenUI.destroy()\nnativeDestroyAGenUIEngine()
```

---

## 七、线程模型

```mermaid
flowchart LR
    subgraph MainThread["主线程 (UI Thread)"]
        A["View 创建/更新"]
        B["组件树管理"]
        C["样式应用"]
        D["用户事件触发"]
    end

    subgraph WorkerThread["C++ 子线程"]
        E["协议解析"]
        F["Token 分析"]
        G["数据模型处理"]
    end

    subgraph JNI["JNI 桥接"]
        H["NativeEventBridge"]
    end

    WorkerThread -->|"回调"| H
    H -->|"Handler.post()\n切换到主线程"| MainThread
    MainThread -->|"native 方法调用"| WorkerThread

    style MainThread fill:#E8F5E9,stroke:#2E7D32
    style WorkerThread fill:#FFF3E0,stroke:#E65100
    style JNI fill:#E3F2FD,stroke:#1565C0
```

---

## 八、核心类关系图

```mermaid
classDiagram
    class AGenUI {
        -static instance: AGenUI
        -nativePtr: long
        +initialize(Context)
        +createSurfaceManager(): int
        +destroySurfaceManager(int)
        +registerComponent(String, IComponentFactory)
        +registerFunction(IFunction)
        +registerImageLoader(ImageLoader)
        +registerDefaultTheme(String, String)
        +destroy()
    }

    class SurfaceManager {
        -instanceId: int
        -contextRef: WeakReference~Context~
        -surfaces: Map~String, Surface~
        -listeners: List~ISurfaceManagerListener~
        +SurfaceManager(Activity)
        +beginTextStream()
        +receiveTextChunk(String)
        +endTextStream()
        +destroy()
    }

    class NativeEventBridge {
        <<IAGenUIMessageListener>>
        +onCreateSurface(String, String)
        +onUpdateComponents(String, String)
        +onDeleteSurface(String)
        +onActionEventRouted(String)
    }

    class Surface {
        -surfaceId: String
        -componentTree: Map~String, A2UIComponent~
        -rootComponent: A2UIComponent
        +addComponent(String, A2UIComponent)
        +updateComponent(String, JSONObject)
        +removeComponent(String)
        +getView(): View
    }

    class A2UIComponent {
        <<abstract>>
        #componentId: String
        #type: String
        #properties: JSONObject
        +createView(Context): View
        +updateProperties(JSONObject)
        +addChild(A2UIComponent)
        #onCreateView()*: View
    }

    class ComponentRegistry {
        -factories: Map~String, IComponentFactory~
        +registerBuiltInComponents()$
        +registerComponent(String, IComponentFactory)$
        +createComponent(Context, String, String, JSONObject)$: A2UIComponent
    }

    class ParentChildResolver {
        +buildParentMap(JSONArray)$: Map
        +topologicalSort(JSONArray, Map)$: List
    }

    class ComponentEventDispatcher {
        <<interface>>
        +submitUIAction(String, String, String)
        +submitUIDataModel(String, String, String)
    }

    AGenUI "1" --> "*" SurfaceManager: 创建管理
    SurfaceManager "1" --> "1" NativeEventBridge: 持有
    SurfaceManager "1" --> "*" Surface: 管理
    NativeEventBridge ..> ParentChildResolver: 使用
    NativeEventBridge ..> ComponentRegistry: 使用
    Surface "1" --> "*" A2UIComponent: 组件树
    A2UIComponent --> ComponentEventDispatcher: 事件上报
    ComponentEventDispatcher <|.. SurfaceManager: 实现
```

---

## 九、组件体系

```mermaid
graph TD
    Base["A2UIComponent\n(抽象基类)"]

    subgraph Display["展示组件"]
        Text["TextComponent"]
        Image["ImageComponent"]
        Icon["IconComponent"]
        Divider["DividerComponent"]
        Video["VideoComponent"]
        Audio["AudioPlayerComponent"]
        RichText["RichTextComponent"]
    end

    subgraph Layout["布局组件"]
        LayoutBase["A2UILayoutComponent"]
        Row["RowComponent"]
        Column["ColumnComponent"]
        Card["CardComponent"]
        ListC["ListComponent"]
        Tabs["TabsComponent"]
        Modal["ModalComponent"]
        Carousel["CarouselComponent"]
        Table["TableComponent"]
    end

    subgraph Input["交互组件"]
        Button["ButtonComponent"]
        TextField["TextFieldComponent"]
        CheckBox["CheckBoxComponent"]
        Slider["SliderComponent"]
        Choice["ChoicePickerComponent"]
        DateTime["DateTimeInputComponent"]
    end

    subgraph Other["其他"]
        Web["WebComponent"]
    end

    Base --> Display
    Base --> LayoutBase
    LayoutBase --> Layout
    Base --> Input
    Base --> Other

    style Base fill:#E3F2FD,stroke:#1565C0
    style Display fill:#E8F5E9,stroke:#2E7D32
    style Layout fill:#FFF3E0,stroke:#E65100
    style Input fill:#F3E5F5,stroke:#6A1B9A
    style Other fill:#ECEFF1,stroke:#37474F
```
