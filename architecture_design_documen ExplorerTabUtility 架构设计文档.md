---
name: Architecture Design Document
overview: ExplorerTabUtility 的完整架构设计文档，包含系统总览、分层架构、核心数据流、以及每个类的详细职责说明。
todos: []
isProject: false
---

# ExplorerTabUtility 架构设计文档

## 1. 项目概述

ExplorerTabUtility 是一款 Windows 11 文件资源管理器增强工具（v2.5.0），其核心功能是**将新打开的文件资源管理器窗口自动转换为现有窗口中的标签页（Tab）**，从而避免桌面上出现大量分散的窗口。

- **目标平台**: Windows 11 22H2+ (Build 22621+)
- **运行时**: .NET 9.0-windows / .NET Framework 4.8.1 (双目标)
- **UI 框架**: WPF (非 WinForms)
- **关键技术**: COM Interop (Shell32 / SHDocVw)、Win32 P/Invoke、低级键鼠钩子、系统托盘

---

## 2. 分层架构

```mermaid
graph TD
  subgraph UILayer ["UI 层 (WPF)"]
    App["App.xaml.cs"]
    MainWindow["MainWindow"]
    TabSearchPopup["TabSearchPopup"]
    SystemTrayIcon["SystemTrayIcon"]
    HotKeyProfileControl["HotKeyProfileControl"]
    AboutView["AboutView"]
    CustomMessageBox["CustomMessageBox"]
    NumericInput["NumericInputControl"]
  end

  subgraph ManagerLayer ["Manager 层 (业务编排)"]
    HookManager["HookManager"]
    ProfileManager["ProfileManager"]
    SettingsManager["SettingsManager"]
    RegistryManager["RegistryManager"]
    UpdateManager["UpdateManager"]
    ClipboardManager["ClipboardManager"]
  end

  subgraph HookLayer ["Hook 层 (系统监听)"]
    ExplorerWatcher["ExplorerWatcher"]
    Keyboard["Keyboard"]
    Mouse["Mouse"]
    ProcessWatcher["ProcessWatcher"]
  end

  subgraph InteropLayer ["Interop 层 (系统接口)"]
    WinApi["WinApi (P/Invoke)"]
    ShellPathComparer["ShellPathComparer"]
    IShellBrowser["IShellBrowser"]
    IShellFolder["IShellFolder"]
    IServiceProvider["IServiceProvider"]
    IAccessible["IAccessible"]
    KeyboardSimulator["KeyboardSimulator"]
  end

  subgraph ModelLayer ["Model 层 (数据模型)"]
    HotKeyProfile["HotKeyProfile"]
    HotKeyAction["HotKeyAction"]
    WindowInfo["WindowInfo"]
    WindowRecord["WindowRecord"]
    DualKeyDictionary["DualKeyDictionary"]
    HotKeyEventArgs["HotKeyEventArgs"]
  end

  App --> MainWindow
  MainWindow --> HookManager
  MainWindow --> ProfileManager
  MainWindow --> SystemTrayIcon
  HookManager --> ExplorerWatcher
  HookManager --> Keyboard
  HookManager --> Mouse
  ExplorerWatcher --> ProcessWatcher
  ExplorerWatcher --> ShellPathComparer
  ExplorerWatcher --> WinApi
  ExplorerWatcher --> DualKeyDictionary
  Keyboard --> HotKeyProfile
  Mouse --> HotKeyProfile
  ProfileManager --> SettingsManager
  HookManager --> TabSearchPopup
```



---

## 3. 核心数据流

### 3.1 窗口转标签页的流程

```mermaid
sequenceDiagram
  participant User as 用户
  participant OS as Windows Shell
  participant EW as ExplorerWatcher
  participant SW as ShellWindows COM
  participant WA as WinApi

  User->>OS: 打开新的文件资源管理器窗口
  OS->>SW: WindowRegistered 事件
  SW->>EW: OnShellWindowRegistered()
  EW->>EW: GetRecentlyCreatedWindow() 获取 InternetExplorer COM 对象
  EW->>WA: HideWindow() 隐藏新窗口 (移出屏幕/透明化)
  EW->>EW: 判断是否需要转为 Tab
  alt 需要转为 Tab
    EW->>WA: SendMessage(0xA21B) 在目标窗口创建新 Tab
    EW->>EW: ListenForNewExplorerTabAsync() 等待新 Tab 出现
    EW->>EW: NavigateToLocation() 导航到目标路径
    EW->>EW: window.Quit() 关闭原窗口
  else 保持为独立窗口
    EW->>WA: ShowWindow() 恢复显示
    EW->>EW: HookWindowEvents() 订阅生命周期事件
  end
```



### 3.2 热键触发流程

```mermaid
sequenceDiagram
  participant User as 用户
  participant KB as Keyboard/Mouse Hook
  participant HM as HookManager
  participant EW as ExplorerWatcher

  User->>KB: 按下快捷键组合
  KB->>KB: 匹配 HotKeyProfile
  KB->>HM: OnHotKeyProfileTriggered(HotKeyEventArgs)
  HM->>HM: switch(profile.Action)
  alt Open
    HM->>EW: Open(path, asTab, window, delay)
  else Duplicate
    HM->>EW: DuplicateActiveTab(window, asTab)
  else ReopenClosed
    HM->>EW: ReopenClosedTab(asTab, window)
  else TabSearch
    HM->>HM: new TabSearchPopup().Show()
  else DetachTab / Snap / Navigate
    HM->>EW: 对应操作方法
  end
```



---

## 4. 各类详细说明

### 4.1 应用入口


| 类       | 文件                                            | 职责                                                                       |
| ------- | --------------------------------------------- | ------------------------------------------------------------------------ |
| **App** | [App.xaml.cs](ExplorerTabUtility/App.xaml.cs) | WPF 应用入口。通过 Mutex (`Constants.MutexId`) 保证单实例运行；加载主题资源字典；创建 `MainWindow` |


### 4.2 UI 层


| 类                                                   | 文件                                                                                              | 职责                                                                                                      |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **MainWindow**                                      | [MainWindow.xaml.cs](ExplorerTabUtility/UI/Views/MainWindow.xaml.cs)                            | 主设置窗口。创建并协调 `HookManager` 和 `ProfileManager`；管理 Window/Keyboard/Mouse Hook 的开关状态；处理窗口大小持久化、启动项注册、首次运行引导 |
| **TabSearchPopup**                                  | [TabSearchPopup.xaml.cs](ExplorerTabUtility/UI/Views/TabSearchPopup.xaml.cs)                    | 标签搜索/切换弹窗。列出所有打开的 Explorer 窗口/标签和最近关闭的窗口；支持模糊搜索、键盘导航；Shift 开新窗口、Ctrl 强制复制标签                             |
| **SystemTrayIcon**                                  | [SystemTrayIcon.xaml.cs](ExplorerTabUtility/UI/Views/Controls/SystemTrayIcon.xaml.cs)           | 系统托盘图标控件。使用 `Hardcodet.NotifyIcon.Wpf` 库；提供右键菜单（开关各 Hook、热键配置快捷开关、退出等）                                  |
| **HotKeyProfileControl**                            | [HotKeyProfileControl.xaml.cs](ExplorerTabUtility/UI/Views/HotKeyProfileControl.xaml.cs)        | 热键配置控件。每个实例对应一个 `HotKeyProfile`；支持键盘/鼠标按键捕获、Action 选择、Scope 选择、路径输入、延迟滑块等                               |
| **AboutView**                                       | [AboutView.xaml.cs](ExplorerTabUtility/UI/Views/AboutView.xaml.cs)                              | 关于页面。显示版本、开发者信息、赞助者列表                                                                                   |
| **CustomMessageBox**                                | [CustomMessageBox.xaml.cs](ExplorerTabUtility/UI/Views/CustomMessageBox.xaml.cs)                | 自定义消息对话框，替代系统默认 MessageBox                                                                              |
| **NumericInputControl**                             | [NumericInputControl.xaml.cs](ExplorerTabUtility/UI/Views/Controls/NumericInputControl.xaml.cs) | 数值输入控件，带增减按钮                                                                                            |
| **RelayCommand**                                    | [RelayCommand.cs](ExplorerTabUtility/UI/Commands/RelayCommand.cs)                               | ICommand 的标准 MVVM 实现                                                                                    |
| **HoverBrightness / HoverBorder / HoverBackground** | [UI/Behaviors/](ExplorerTabUtility/UI/Behaviors/)                                               | WPF 附加行为，为控件添加鼠标悬停动画效果                                                                                  |
| **Base64ImageConverter / EnumDescriptionConverter** | [UI/Converters/](ExplorerTabUtility/UI/Converters/)                                             | WPF 值转换器。Base64 字符串转 BitmapImage；枚举值转 Description 特性文本                                                  |


### 4.3 Manager 层


| 类                    | 文件                                                                     | 职责                                                                                                                                                                                       |
| -------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HookManager**      | [HookManager.cs](ExplorerTabUtility/Managers/HookManager.cs)           | **核心编排器**。持有 `ExplorerWatcher`、`Keyboard`、`Mouse` 三个 Hook 实例；统一管理它们的启动/停止；接收热键触发事件并根据 `HotKeyAction` 路由到 `ExplorerWatcher` 的对应方法（Open/Duplicate/Reopen/Detach/Navigate/Snap 等）           |
| **ProfileManager**   | [ProfileManager.cs](ExplorerTabUtility/Managers/ProfileManager.cs)     | 热键配置管理。维护两层状态：`_savedProfiles`（持久化）和 `_tempProfiles`（编辑中）；同步 UI 面板中的 `HotKeyProfileControl`；支持导入/导出 JSON                                                                                 |
| **SettingsManager**  | [SettingsManager.cs](ExplorerTabUtility/Managers/SettingsManager.cs)   | 静态设置管理器。将 `AppSettings` 序列化为 JSON 存储在 `%APPDATA%\ExplorerTabUtility\settings.json`；包含所有全局设置（Hook 开关、ReuseTabs、FormSize、AutoUpdate、ClosedWindows 历史等）；属性变更自动保存并触发 `StaticPropertyChanged` |
| **RegistryManager**  | [RegistryManager.cs](ExplorerTabUtility/Managers/RegistryManager.cs)   | 注册表操作。管理开机自启（`HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` 和 `StartupApproved`）；检测 Explorer 默认打开位置                                                                                |
| **UpdateManager**    | [UpdateManager.cs](ExplorerTabUtility/Managers/UpdateManager.cs)       | 自动更新。使用 `AutoUpdater.NET` 库检查 GitHub Releases 的最新版本                                                                                                                                      |
| **ClipboardManager** | [ClipboardManager.cs](ExplorerTabUtility/Managers/ClipboardManager.cs) | 剪贴板操作封装，用于 WinAPI 级别的剪贴板读写                                                                                                                                                               |


### 4.4 Hook 层 (系统监听)


| 类                   | 文件                                                                | 职责                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **IHook**           | [IHook.cs](ExplorerTabUtility/Hooks/IHook.cs)                     | Hook 统一接口。定义 `StartHook()`、`StopHook()`、`IsHookActive` 属性。继承 `IDisposable`                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **ExplorerWatcher** | [ExplorerWatcher.cs](ExplorerTabUtility/Hooks/ExplorerWatcher.cs) | **最核心的类（~1000 行）**。职责如下：(1) 通过 `ShellWindows` COM 对象监听 Explorer 窗口的创建/注销事件；(2) 通过 `SetWinEventHook(EVENT_OBJECT_SHOW)` 拦截窗口显示事件，提前隐藏新窗口；(3) 使用 `DualKeyDictionary<InternetExplorer, nint?, WindowInfo>` 追踪所有 Explorer 窗口，主键为 COM 对象，可选键为 Tab 句柄；(4) 实现窗口转 Tab 的核心逻辑：隐藏新窗口 -> 在目标窗口发送 `WM_COMMAND(0xA21B)` 创建新 Tab -> 导航到目标路径 -> 关闭原窗口；(5) Tab 操作：创建、切换(`0xA221`)、复制、分离(`0xA021`)、重新打开已关闭 Tab；(6) 维护已关闭窗口历史(`_closedWindows`)用于重新打开；(7) 通过 `ProcessWatcher` 监控 explorer.exe 进程崩溃并自动恢复；(8) 支持路径重用（`_reuseTabs`），通过 `ShellPathComparer` 比对 PIDL 避免重复 Tab |
| **Keyboard**        | [Keyboard.cs](ExplorerTabUtility/Hooks/Keyboard.cs)               | 低级键盘钩子。使用 `H.Hooks.LowLevelKeyboardHook` 全局拦截键盘事件；持有 `HotKeyProfile` 列表，按下组合键时匹配 Profile 并触发 `OnHotKeyProfileTriggered` 事件；根据 Profile 的 `Scope` 判断是全局生效还是仅在 Explorer 中生效；通过 `IsHandled` 控制是否吞掉按键                                                                                                                                                                                                                                                                                                                                                      |
| **Mouse**           | [Mouse.cs](ExplorerTabUtility/Hooks/Mouse.cs)                     | 低级鼠标钩子。使用 `H.Hooks.LowLevelMouseHook` 拦截鼠标事件；支持单击和双击检测；持有鼠标类型的 `HotKeyProfile` 列表并匹配触发                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **ProcessWatcher**  | [ProcessWatcher.cs](ExplorerTabUtility/Helpers/ProcessWatcher.cs) | 进程监控器。通过定期轮询 `Process.GetProcessesByName("explorer")` 检测 Explorer 进程的启动和终止；当检测到进程终止时触发 `ProcessTerminated` 事件，`ExplorerWatcher` 据此重新初始化 Shell COM 对象                                                                                                                                                                                                                                                                                                                                                                                                  |


### 4.5 Interop 层 (系统接口)


| 类                                   | 文件                                                                      | 职责                                                                                                                                                                                                                                                                                      |
| ----------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **WinApi**                          | [WinApi.cs](ExplorerTabUtility/WinAPI/WinApi.cs)                        | Win32 API 的 P/Invoke 声明集合。包括窗口查找 (`FindWindow`/`FindWindowEx`)、消息发送 (`SendMessage`/`PostMessage`)、窗口定位 (`SetWindowPos`)、前台窗口管理 (`SetForegroundWindow`/`GetForegroundWindow`)、事件钩子 (`SetWinEventHook`)、输入模拟 (`SendInput`)、Shell 操作 (`SHOpenFolderAndSelectItems`/`SHGetDesktopFolder`) 等 |
| **KeyboardSimulator**               | [KeyboardSimulator.cs](ExplorerTabUtility/Helpers/KeyboardSimulator.cs) | 键盘输入模拟器。通过 `SendInput` API 生成键盘事件；支持修饰键组合（Ctrl/Alt/Shift/Win）；用于模拟 Ctrl+T、Alt+Left/Right 等操作发送给 Explorer                                                                                                                                                                                |
| **ShellPathComparer**               | [ShellPathComparer.cs](ExplorerTabUtility/Interop/ShellPathComparer.cs) | Shell 路径比较器。通过 `IShellFolder.ParseDisplayName` 将路径转为 PIDL（Pointer to Item ID List）进行比较；用于判断两个路径是否指向同一位置（处理环境变量、CLSID、符号链接等情况）                                                                                                                                                           |
| **IShellBrowser**                   | [IShellBrowser.cs](ExplorerTabUtility/Interop/IShellBrowser.cs)         | COM 接口声明。用于从 `InternetExplorer` 对象获取窗口句柄                                                                                                                                                                                                                                                |
| **IShellFolder**                    | [IShellFolder.cs](ExplorerTabUtility/Interop/IShellFolder.cs)           | COM 接口声明。提供 Shell 文件夹操作，主要用于路径解析和 PIDL 操作                                                                                                                                                                                                                                               |
| **IServiceProvider**                | [IServiceProvider.cs](ExplorerTabUtility/Interop/IServiceProvider.cs)   | COM 接口声明。用于从 `InternetExplorer` 查询 `IShellBrowser` 服务                                                                                                                                                                                                                                   |
| **IAccessible**                     | [IAccessible.cs](ExplorerTabUtility/Interop/IAccessible.cs)             | COM 辅助功能接口。用于检测鼠标点击是否落在 Explorer 的空白区域（用于鼠标导航功能）                                                                                                                                                                                                                                        |
| **WinEventDelegate**                | [WinEventDelegate.cs](ExplorerTabUtility/WinAPI/WinEventDelegate.cs)    | WinEvent 回调委托类型                                                                                                                                                                                                                                                                         |
| **VirtualKey**                      | [VirtualKey.cs](ExplorerTabUtility/WinAPI/VirtualKey.cs)                | Windows 虚拟键码枚举                                                                                                                                                                                                                                                                          |
| **INPUT / KEYBDINPUT / MOUSEINPUT** | [INPUT.cs](ExplorerTabUtility/WinAPI/INPUT.cs)                          | `SendInput` API 所需的输入结构体定义                                                                                                                                                                                                                                                              |
| **RECT**                            | [RECT.cs](ExplorerTabUtility/WinAPI/RECT.cs)                            | Windows RECT 结构体                                                                                                                                                                                                                                                                        |


### 4.6 Model 层 (数据模型)


| 类                     | 文件                                                                     | 职责                                                                                                                                                                                                                                                         |
| --------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HotKeyProfile**     | [HotKeyProfile.cs](ExplorerTabUtility/Models/HotKeyProfile.cs)         | 热键配置模型。包含：`Id`（GUID）、`Name`、`HotKeys`（按键数组）、`Scope`（Global/FileExplorer）、`Action`（HotKeyAction 枚举）、`Path`（目标路径）、`IsHandled`（是否吞掉按键）、`IsEnabled`、`IsAsTab`（作为 Tab 还是新窗口）、`IsMouse`（是否鼠标快捷方式）、`IsDoubleClick`、`Delay`（执行延迟）                                  |
| **HotKeyAction**      | [HotKeyAction.cs](ExplorerTabUtility/Models/HotKeyAction.cs)           | 热键动作枚举。16 个动作：`Open`（打开路径）、`Duplicate`（复制 Tab）、`ReopenClosed`（重新打开已关闭）、`TabSearch`（标签搜索）、`NavigateBack/Up/Forward`（导航）、`SetTargetWindow`（设置目标窗口）、`ToggleWinHook/ToggleReuseTabs/ToggleVisibility`（开关切换）、`DetachTab`（分离 Tab）、`SnapRight/Left/Up/Down`（窗口贴靠） |
| **HotkeyScope**       | [HotkeyScope.cs](ExplorerTabUtility/Models/HotkeyScope.cs)             | 热键作用域枚举：`Global`（全局）或 `FileExplorer`（仅文件管理器内）                                                                                                                                                                                                              |
| **HotKeyEventArgs**   | [HotKeyEventArgs.cs](ExplorerTabUtility/Models/HotKeyEventArgs.cs)     | 热键触发事件参数。包含 `Profile`、`ForegroundWindow`（前台窗口句柄）、`MousePosition`（鼠标位置，仅鼠标触发时）                                                                                                                                                                              |
| **WindowInfo**        | [WindowInfo.cs](ExplorerTabUtility/Models/WindowInfo.cs)               | Explorer 窗口运行时信息。存储 `Location`（当前路径）、`Name`（位置名称）、`CreatedAt`（创建时间戳）、`OnQuitHandler`（退出事件处理器）、`OnNavigateHandler`（导航事件处理器）                                                                                                                                 |
| **WindowRecord**      | [WindowRecord.cs](ExplorerTabUtility/Models/WindowRecord.cs)           | 窗口/标签状态记录。用于已关闭窗口历史和窗口恢复；存储 `Location`、`Handle`、`SelectedItems`（选中文件列表）、`Restore`（是否需要恢复）、`CreatedAt`                                                                                                                                                      |
| **DualKeyDictionary** | [DualKeyDictionary.cs](ExplorerTabUtility/Models/DualKeyDictionary.cs) | 双键字典数据结构。支持主键（`InternetExplorer` COM 对象）和可选键（Tab 窗口句柄 `nint?`）的双向查找。`ExplorerWatcher` 用它追踪 Explorer 窗口与 Tab 句柄的映射关系                                                                                                                                        |
| **DualKeyEntry**      | [DualKeyDictionary.cs](ExplorerTabUtility/Models/DualKeyDictionary.cs) | `DualKeyDictionary` 的条目结构体，包含 PrimaryKey、OptionalKey、Value                                                                                                                                                                                                 |
| **SupporterInfo**     | [SupporterInfo.cs](ExplorerTabUtility/Models/SupporterInfo.cs)         | 赞助者信息模型（名称、头像 URL、主页 URL）                                                                                                                                                                                                                                  |


### 4.7 辅助工具类


| 类                             | 文件                                                                                      | 职责                                                                                                                                                                                                                                                                                                                              |
| ----------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Helper**                    | [Helper.cs](ExplorerTabUtility/Helpers/Helper.cs)                                       | 静态工具方法集（~530 行）。包括：Explorer 窗口/Tab 检测（`IsFileExplorerWindow`/`IsFileExplorerTab`/`GetAllExplorerTabs`）；窗口隐藏/显示（`HideWindow`/`ShowWindow`/`UpdateWindowLayered`）；路径规范化 (`NormalizeLocation`)；前台窗口限制绕过 (`BypassWinForegroundRestrictions`)；空白区域检测 (`IsExplorerEmptySpace`)；轮询辅助 (`DoUntilCondition`/`DoUntilNotDefault`)；热键字符串格式化 |
| **Constants**                 | [Constants.cs](ExplorerTabUtility/Helpers/Constants.cs)                                 | 应用常量。`AppName`、`MutexId`、`SettingsFileName`、`UpdateUrl`、默认热键配置 JSON                                                                                                                                                                                                                                                             |
| **StaTaskScheduler**          | [StaTaskScheduler.cs](ExplorerTabUtility/Helpers/StaTaskScheduler.cs)                   | STA 线程任务调度器。为 COM 操作提供单线程 Apartment 线程，确保 COM 对象在正确的线程模型下工作                                                                                                                                                                                                                                                                     |
| **HotKeyActionJsonConverter** | [HotKeyActionJsonConverter.cs](ExplorerTabUtility/Helpers/HotKeyActionJsonConverter.cs) | `HotKeyAction` 枚举的 JSON 序列化转换器，支持旧版名称映射（兼容性）                                                                                                                                                                                                                                                                                    |
| **IntPtrConverter**           | [IntPtrConverter.cs](ExplorerTabUtility/Helpers/IntPtrConverter.cs)                     | `IntPtr`/`nint` 的 JSON 序列化转换器                                                                                                                                                                                                                                                                                                   |


---

## 5. 关键设计决策

- **Explorer Tab 操控的魔数命令**: Windows 11 的 Explorer 没有公开的 Tab API，项目通过 `WM_COMMAND` 消息和逆向工程获得的魔数来控制 Tab 操作：`0xA21B`（新建 Tab，等同 Ctrl+T）、`0xA221 + index`（切换 Tab，等同 Ctrl+1~9）、`0xA021`（关闭 Tab，等同 Ctrl+W）
- **窗口隐藏策略**: 新窗口在被转为 Tab 之前需要先隐藏，提供两种策略：默认方式（`WS_EX_LAYERED` 透明化 + 移出屏幕）和主题兼容模式（仅移出屏幕），后者用于解决第三方 Explorer 主题的兼容性问题
- **双键字典**: `DualKeyDictionary` 让 `ExplorerWatcher` 既能通过 COM 对象查找 Tab 句柄，也能反向通过 Tab 句柄找到 COM 对象，是窗口追踪的核心数据结构
- **COM 线程模型**: 使用 `StaTaskScheduler` 确保 Shell COM 对象在 STA 线程上操作，避免跨线程 COM 调用问题
- **进程恢复**: `ProcessWatcher` 检测到 explorer.exe 崩溃/重启时，`ExplorerWatcher` 会重新初始化所有 Shell COM 对象并恢复监听

---

## 6. 依赖关系

- **H.Hooks (1.7.0)**: 低级键盘/鼠标钩子实现
- **Hardcodet.NotifyIcon.Wpf (2.0.1)**: WPF 系统托盘图标
- **AutoUpdater.NET.Extended.Markdown (1.9.5.2)**: 自动更新功能
- **ConfigureAwait.Fody (3.3.2) + Fody (6.9.2)**: 编译时自动插入 `ConfigureAwait(false)`
- **COM 引用**: `SHDocVw`（Explorer 窗口管理）、`Shell32`（Shell 操作）

