# AutoJs6 自动化模块参考

## 模块概述

自动化模块 (automator) 是 AutoJs6 的核心功能，提供各种自动化操作方法。

## 主要子模块

### 1. 简易自动化 (SimpleActionAutomator)
提供基础的自动化操作，如点击、滑动、输入文本等。

常用方法：
- `click(x, y)` - 点击指定坐标
- `longClick(x, y)` - 长按指定坐标
- `swipe(x1, y1, x2, y2, duration)` - 滑动操作
- `setText(text)` - 设置文本输入

### 2. 高权限自动化 (RootAutomator)
需要 root 权限的高级自动化操作。

### 3. 控件选择器 (UiSelector)
用于查找和筛选 UI 控件。

常用选择器方法：
- `id(id)` - 通过控件 ID 查找
- `text(text)` - 通过文本内容查找
- `desc(description)` - 通过描述查找
- `className(className)` - 通过类名查找

### 4. 控件节点 (UiObject)
代表单个 UI 控件，提供操作方法：
- `click()` - 点击控件
- `longClick()` - 长按控件
- `setText(text)` - 设置文本
- `getText()` - 获取文本
- `bounds()` - 获取边界矩形

## 使用示例

### 基础点击操作
```javascript
// 点击屏幕坐标 (100, 200)
click(100, 200);

// 长按坐标
longClick(300, 400);
```

### 控件查找和操作
```javascript
// 通过 ID 查找控件并点击
var button = id("login_button").findOne();
if (button) {
    button.click();
}

// 通过文本查找
var textElement = text("确定").findOne();
textElement.click();
```

### 多条件查找
```javascript
// 组合多个条件
var widget = id("widget_id")
    .text("点击我")
    .findOne(2000); // 2秒超时

if (widget) {
    widget.click();
}
```

## 注意事项

1. **权限要求**：某些操作需要无障碍服务权限
2. **超时处理**：使用 `findOne(timeout)` 避免无限等待
3. **错误处理**：始终检查控件是否存在
4. **屏幕适配**：不同设备可能需要不同的坐标设置