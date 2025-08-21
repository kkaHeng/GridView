[English](./README.md)

# Android 网格视图组件

一个高性能、灵活且可扩展的 Android 网格视图组件，专为处理海量数据集而设计，提供流畅的滚动和缩放体验。

## 特性

*   **海量数据渲染：** 优化的渲染机制确保即使面对成千上万行和列的数据，滚动和交互依然流畅。
*   **流畅缩放与滚动：** 内置捏合缩放和流畅滚动支持，均经过性能优化。
*   **高度可定制：** 每个单元格都是一个画布。你可以完全自由地在每个单元格内绘制任何内容（文本、图片、自定义图形）。
*   **灵活的适配器：** 强大的适配器模式将数据与呈现分离，使你可以轻松定义单元格类型、尺寸和行为。
*   **单元格交互：** 支持在单个单元格级别处理点击和长按事件。
*   **坐标控制：** 提供 API 以编程方式滚动或跳转到任何特定单元格。

## 演示

源代码中包含了一个示例应用 (`MainActivity.java`)，展示了一个 51x51 的数据网格。

![演示截图](./demo.jpg)

## 快速开始

### 1. 添加组件

将 `GridView.java` 文件以及 `cell` 包（包含 `Cell.java`, `TextCell.java`, `CellAdapter.java`）复制到你的项目中。

### 2. 实现你的适配器 (Adapter)

这个组件的核心是 `Adapter`（或其便利子类 `CellAdapter`）。你必须继承它来提供数据和定义外观。

**继承 `CellAdapter` (推荐):**

`CellAdapter` 通过处理单元格类型管理简化了流程。

```java
public class MyGridAdapter extends CellAdapter {

    private MyDataObject[][] myData; // 你的数据源 (例如，来自数据库、网络)

    @Override
    public int getColumnCount() {
        return myData.length; // 列数
    }

    @Override
    public int getRowCount() {
        return myData[0].length; // 行数
    }

    @Override
    public float getWidth(int column) {
        // 返回特定列的宽度（像素）
        return 150; // 固定宽度示例
    }

    @Override
    public float getHeight(int row) {
        // 返回特定行的高度（像素）
        return 50; // 固定高度示例
    }

    @Override
    public int getItemType(int column, int row) {
        // 返回 (column, row) 位置单元格的类型标识符。
        // 这有助于复用单元格样式。例如，表头单元格与数据单元格。
        if (row == 0) {
            return TYPE_HEADER;
        } else {
            return TYPE_NORMAL;
        }
    }

    @Override
    public Cell onCreateCell(int type) {
        // 根据类型创建并返回一个 Cell 对象。
        // 每种单元格类型只会调用一次。
        if (type == TYPE_HEADER) {
            TextCell headerCell = new TextCell();
            headerCell.setBackgroundColor(Color.LTGRAY);
            headerCell.setTextSize(16);
            headerCell.setGravity(Gravity.CENTER);
            return headerCell;
        } else {
            TextCell normalCell = new TextCell();
            normalCell.setBackgroundColor(Color.WHITE);
            normalCell.setTextSize(14);
            normalCell.setGravity(Gravity.START);
            return normalCell;
        }
    }

    @Override
    public Object getData(int column, int row) {
        // 返回 (column, row) 位置单元格的数据对象。
        // 这个对象将被传递给 Cell 的 draw 方法。
        return myData[column][row];
    }

    @Override
    public boolean isTouchable(int column, int row) {
        // 如果单元格应接收触摸事件，则返回 true
        return true;
    }

    @Override
    public void onClick(int column, int row) {
        // 处理单元格点击
        Toast.makeText(context, "点击了: " + getData(column, row), Toast.LENGTH_SHORT).show();
    }
    // ... 如果需要，也实现 onLongClick
}
```

**适配器核心方法:**

*   `getColumnCount()/getRowCount()`: 定义网格结构。
*   `getWidth(column)/getHeight(row)`: 定义每个单元格在*缩放前*的尺寸。这些是基础尺寸。
*   `getItemType(column, row)`: 标识单元格的类型。相同类型的单元格将共享同一个 `Cell` 对象，从而提高性能。
*   `onCreateCell(int type)`: 为特定单元格类型创建视觉表现。你可以返回 `Cell` 的子类，如 `TextCell`，或实现你自己的自定义绘制逻辑。
*   `getData(column, row)`: 提供绘制特定单元格所需的数据。
*   `isTouchable`, `onClick`, `onLongClick`: 处理单元格交互。

### 3. 在布局/活动中设置 GridView

```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        GridView gridView = new GridView(this);
        setContentView(gridView);

        MyGridAdapter adapter = new MyGridAdapter();
        gridView.setAdapter(adapter);

        // 启用功能
        gridView.setScrollable(true);
        gridView.setScalable(true);

        // 可选：设置缩放限制
        gridView.setMinScaleFactor(0.3f);
        gridView.setMaxScaleFactor(3.0f);
    }
}
```

## 高级用法

### 创建自定义单元格

继承 `Cell<T>` 类来创建你需要的任何视觉元素。重写 `onDraw` 方法来实现你的自定义绘制逻辑。

```java
public class ImageCell extends Cell<Bitmap> {
    @Override
    protected void onDraw(Bitmap data, Canvas canvas, int column, int row, float width, float height, float scaleFactor) {
        if (data != null) {
            // 绘制缩放以适应单元格的位图
            RectF destRect = new RectF(0, 0, width * scaleFactor, height * scaleFactor);
            canvas.drawBitmap(data, null, destRect, null);
        }
    }
    // ... 如果需要，也实现 measureWidth/Height 方法
}
// 记得在你的适配器的 onCreateCell 方法中为特定类型返回这个单元格。
```

### 以编程方式控制导航

```java
// 滚动使单元格 (5, 10) 可见
gridView.moveTo(5, 10);

// 更精细的控制（带像素偏移）
// gridView.moveTo(targetColumn, targetRow, offsetX, offsetY);
```

## 性能

这个组件为处理海量数据而从头构建：
*   **按需绘制：** 只绘制当前屏幕上可见的单元格。
*   **高效缩放：** 缩放和平移是在画布层面处理的，而不是通过重新创建视图。
*   **单元格复用：** `CellAdapter` 会复用相同类型的 `Cell` 对象，最大限度地减少滚动期间的对象分配。

## 许可证

Copyright (c) 2025 kkaheng

本项目基于 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 致谢

*本文档由项目开发者 阿恒 与 DeepSeek-V3 协同完成。DeepSeek-V3 为项目的结构设计和文档的清晰表述提供了支持。*
