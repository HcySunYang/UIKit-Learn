# UIKit Architecture Guide

A comprehensive guide to understanding the core components of a UIKit iOS application.

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      iOS Application                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                  UIApplication                       │   │
│   │               (AppDelegate.swift)                    │   │
│   │         App-level lifecycle & configuration          │   │
│   └─────────────────────────────────────────────────────┘   │
│                            │                                 │
│              ┌─────────────┴─────────────┐                  │
│              ▼                           ▼                  │
│   ┌──────────────────┐        ┌──────────────────┐         │
│   │     Scene 1      │        │     Scene 2      │         │
│   │ (SceneDelegate)  │        │ (SceneDelegate)  │         │
│   └────────┬─────────┘        └────────┬─────────┘         │
│            │                           │                    │
│            ▼                           ▼                    │
│   ┌──────────────────┐        ┌──────────────────┐         │
│   │    UIWindow      │        │    UIWindow      │         │
│   └────────┬─────────┘        └────────┬─────────┘         │
│            │                           │                    │
│            ▼                           ▼                    │
│   ┌──────────────────┐        ┌──────────────────┐         │
│   │ UINavigation-    │        │ UITabBar-        │         │
│   │ Controller       │        │ Controller       │         │
│   └────────┬─────────┘        └────────┬─────────┘         │
│            │                           │                    │
│            ▼                           ▼                    │
│   ┌──────────────────┐        ┌──────────────────┐         │
│   │ UIViewController │        │ UIViewController │         │
│   │   (Your Screen)  │        │   (Your Screen)  │         │
│   └──────────────────┘        └──────────────────┘         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## AppDelegate

**File:** `AppDelegate.swift`

### What is it?
The `AppDelegate` is the entry point of your application. It handles **app-level** lifecycle events and configuration.

### Responsibilities

| Responsibility | Description |
|----------------|-------------|
| App Launch | `application(_:didFinishLaunchingWithOptions:)` - Initial setup |
| Push Notifications | Register and handle remote notifications |
| Deep Links / URL Handling | Handle URLs opened from other apps |
| Background Tasks | Configure background fetch, processing |
| App Termination | Clean up resources when app is killed |

### Lifecycle Methods

```swift
// App finished launching
func application(_ application: UIApplication, 
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool

// App is about to terminate
func applicationWillTerminate(_ application: UIApplication)

// Handle URL schemes
func application(_ app: UIApplication, 
                 open url: URL, 
                 options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool

// Push notification registration
func application(_ application: UIApplication, 
                 didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data)
```

### Key Points
- **One per app** - Only one AppDelegate instance exists
- Before iOS 13, AppDelegate also managed the window
- iOS 13+: Window management moved to SceneDelegate

---

## SceneDelegate

**File:** `SceneDelegate.swift`

### What is it?
The `SceneDelegate` manages the lifecycle of a **UI scene** (window). Introduced in iOS 13 to support multi-window apps (especially on iPad).

### Responsibilities

| Responsibility | Description |
|----------------|-------------|
| Window Setup | Create and configure `UIWindow` |
| UI Bootstrapping | Set the root view controller |
| Scene Lifecycle | Handle foreground/background transitions per window |
| State Restoration | Save and restore UI state |

### Lifecycle Methods

```swift
// Scene is being created - SET UP YOUR UI HERE
func scene(_ scene: UIScene, 
           willConnectTo session: UISceneSession, 
           options connectionOptions: UIScene.ConnectionOptions)

// Scene moved to foreground (active)
func sceneDidBecomeActive(_ scene: UIScene)

// Scene is about to move to background
func sceneWillResignActive(_ scene: UIScene)

// Scene transitioning from background to foreground
func sceneWillEnterForeground(_ scene: UIScene)

// Scene moved to background
func sceneDidEnterBackground(_ scene: UIScene)

// Scene is being destroyed
func sceneDidDisconnect(_ scene: UIScene)
```

### Typical Setup

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    guard let windowScene = (scene as? UIWindowScene) else { return }
    
    // 1. Create window
    window = UIWindow(windowScene: windowScene)
    
    // 2. Create root view controller
    let rootVC = ViewController()
    
    // 3. Wrap in navigation controller (optional)
    let navigationController = UINavigationController(rootViewController: rootVC)
    
    // 4. Set as root and display
    window?.rootViewController = navigationController
    window?.makeKeyAndVisible()
}
```

### Key Points
- **One per scene** - Each window has its own SceneDelegate
- iPad apps can have multiple scenes (Split View)
- iPhone apps typically have one scene

---

## UIWindow

### What is it?
`UIWindow` is the backdrop for your app's user interface. It's a container that holds all your views.

### Responsibilities
- Provides the area for displaying content
- Delivers touch events to views
- Works with view controllers to handle orientation changes

### Key Points
- Usually created in SceneDelegate
- Most apps have one window
- Must call `makeKeyAndVisible()` to display

---

## UIViewController

**File:** e.g., `ViewController.swift`, `DemoViewController.swift`

### What is it?
A `UIViewController` manages **a single screen** of content. It's the fundamental building block of your UI.

### Responsibilities

| Responsibility | Description |
|----------------|-------------|
| View Management | Create and layout UI elements |
| User Interaction | Handle touches, gestures, button taps |
| Data Presentation | Display data from models |
| Navigation | Coordinate with navigation controllers |
| Lifecycle | Respond to appearing/disappearing events |

### Lifecycle Methods

```swift
// View loaded into memory (called once)
override func viewDidLoad() {
    super.viewDidLoad()
    // Initial setup: add subviews, configure constraints
}

// View is about to appear on screen
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    // Update data, start animations
}

// View appeared on screen
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    // Start timers, analytics tracking
}

// View is about to disappear
override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    // Save data, pause media
}

// View disappeared
override func viewDidDisappear(_ animated: Bool) {
    super.viewDidDisappear(animated)
    // Stop timers, clean up
}
```

### Lifecycle Diagram

```
            viewDidLoad()
                 │
                 ▼
         viewWillAppear()
                 │
                 ▼
         viewDidAppear()
                 │
    ┌────────────┴────────────┐
    │    Screen is Visible    │
    └────────────┬────────────┘
                 │
                 ▼
        viewWillDisappear()
                 │
                 ▼
        viewDidDisappear()
                 │
        (may cycle back to viewWillAppear)
```

---

## UINavigationController

### What is it?
A **container view controller** that manages a stack of view controllers, providing a drill-down navigation interface.

### How it Works

```
┌─────────────────────────────────┐
│     Navigation Stack            │
├─────────────────────────────────┤
│  DetailViewController    ← top (visible)
│  ListViewController      
│  HomeViewController      ← root
└─────────────────────────────────┘
```

### Key Methods

```swift
// Push a new screen onto the stack
navigationController?.pushViewController(detailVC, animated: true)

// Pop back to previous screen
navigationController?.popViewController(animated: true)

// Pop to root
navigationController?.popToRootViewController(animated: true)
```

### Properties
- `viewControllers` - Array of all view controllers in stack
- `topViewController` - Currently visible controller
- `navigationBar` - The navigation bar at the top

---

## UITabBarController

### What is it?
A container that manages multiple child view controllers with a tab bar at the bottom.

### Example

```swift
let tabBarController = UITabBarController()

let homeVC = HomeViewController()
homeVC.tabBarItem = UITabBarItem(title: "Home", image: UIImage(systemName: "house"), tag: 0)

let settingsVC = SettingsViewController()
settingsVC.tabBarItem = UITabBarItem(title: "Settings", image: UIImage(systemName: "gear"), tag: 1)

tabBarController.viewControllers = [homeVC, settingsVC]
```

---

## Navigation Patterns Summary

| Pattern | Use Case | Method |
|---------|----------|--------|
| **Push** | Drill-down navigation | `navigationController?.pushViewController()` |
| **Pop** | Go back | `navigationController?.popViewController()` |
| **Present Modal** | Overlay screen (alerts, forms) | `present(vc, animated: true)` |
| **Dismiss** | Close modal | `dismiss(animated: true)` |
| **Tab Switch** | Switch between main sections | `tabBarController.selectedIndex = 1` |

---

## AppDelegate vs SceneDelegate Comparison

| Aspect | AppDelegate | SceneDelegate |
|--------|-------------|---------------|
| **Scope** | Entire app | Per window/scene |
| **Instances** | One | One per scene |
| **Window Management** | Pre-iOS 13 | iOS 13+ |
| **Use For** | App-wide setup, notifications | UI setup, window lifecycle |
| **Lifecycle** | App launch/terminate | Scene connect/disconnect |

---

## File Structure Example

```
YourApp/
├── AppDelegate.swift        # App-level lifecycle
├── SceneDelegate.swift      # Window/UI setup
├── Info.plist               # App configuration
│
├── Controllers/
│   ├── ViewController.swift      # Main screen
│   ├── DemoViewController.swift  # Another screen
│   └── SettingsViewController.swift
│
├── Views/
│   └── CustomButton.swift   # Reusable UI components
│
├── Models/
│   └── User.swift           # Data models
│
└── Assets.xcassets/         # Images, colors
```

---

## Quick Reference

### Creating a New Screen

1. Create a new `UIViewController` subclass
2. Override `viewDidLoad()` to set up UI
3. Navigate to it using push or present

### Programmatic UI Setup Checklist

- [ ] Remove storyboard references from Info.plist
- [ ] Set up window in SceneDelegate
- [ ] Create root view controller
- [ ] Wrap in UINavigationController (if needed)
- [ ] Set `view.backgroundColor` in each view controller
- [ ] Use Auto Layout for positioning views
