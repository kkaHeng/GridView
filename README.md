[简体中文](./README_zh-CN.md)

# Android GridView Component

A high-performance, flexible, and scalable grid view component for Android, designed to handle massive datasets with smooth scrolling and zooming.

## Features

*   **Massive Data Rendering:** Optimized rendering mechanism ensures smooth scrolling and interaction even with thousands of rows and columns.
*   **Smooth Zooming & Scrolling:** Built-in support for pinch-to-zoom and fluent scrolling, all optimized for performance.
*   **High Customization:** Every cell is a canvas. You have complete freedom to draw any content (text, images, custom shapes) within each cell.
*   **Flexible Adapter:** A powerful adapter pattern separates data from presentation, allowing you to easily define cell types, sizes, and behaviors.
*   **Cell Interaction:** Supports click and long-press events at the individual cell level.
*   **Coordinate Control:** Provides APIs to programmatically scroll to or jump to any specific cell.

## Demo

A sample application is included in the source code (`MainActivity.java`), demonstrating a 51x51 data grid.

![Demo Screenshot](./demo.jpg)

## Quick Start

### 1. Add the Component

Copy the `GridView.java` file and the `cell` package (containing `Cell.java`, `TextCell.java`, `CellAdapter.java`) into your project.

### 2. Implement Your Adapter

The heart of this component is the `Adapter` (or its convenient subclass `CellAdapter`). You must extend it to provide data and define appearance.

**Extending `CellAdapter` (Recommended):**

`CellAdapter` simplifies the process by handling cell type management.

```java
public class MyGridAdapter extends CellAdapter {

    private MyDataObject[][] myData; // Your data source (e.g., from DB, network)

    @Override
    public int getColumnCount() {
        return myData.length; // Number of columns
    }

    @Override
    public int getRowCount() {
        return myData[0].length; // Number of rows
    }

    @Override
    public float getWidth(int column) {
        // Return the width (in pixels) for a specific column
        return 150; // Example fixed width
    }

    @Override
    public float getHeight(int row) {
        // Return the height (in pixels) for a specific row
        return 50; // Example fixed height
    }

    @Override
    public int getItemType(int column, int row) {
        // Return a type identifier for the cell at (column, row).
        // This helps in recycling cell styles. For example, header vs data cell.
        if (row == 0) {
            return TYPE_HEADER;
        } else {
            return TYPE_NORMAL;
        }
    }

    @Override
    public Cell onCreateCell(int type) {
        // Create and return a Cell object based on the type.
        // This is called once per cell type.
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
        // Return the data object for the cell at (column, row).
        // This will be passed to the Cell's draw method.
        return myData[column][row];
    }

    @Override
    public boolean isTouchable(int column, int row) {
        // Return true if the cell should receive touch events
        return true;
    }

    @Override
    public void onClick(int column, int row) {
        // Handle cell click
        Toast.makeText(context, "Clicked: " + getData(column, row), Toast.LENGTH_SHORT).show();
    }
    // ... also implement onLongClick if needed
}
```

**Key Adapter Methods:**

*   `getColumnCount()/getRowCount()`: Define the grid structure.
*   `getWidth(column)/getHeight(row)`: Define the size of each cell *before scaling*. These are the base dimensions.
*   `getItemType(column, row)`: Identify the type of a cell. Cells of the same type will share the same `Cell` object, improving performance.
*   `onCreateCell(int type)`: Creates the visual representation for a cell type. You can return subclasses of `Cell` like `TextCell` or your own custom drawing logic.
*   `getData(column, row)`: Provides the data needed to draw a specific cell.
*   `isTouchable`, `onClick`, `onLongClick`: Handle cell interactions.

### 3. Setup the GridView in your Layout/Activity

```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        GridView gridView = new GridView(this);
        setContentView(gridView);

        MyGridAdapter adapter = new MyGridAdapter();
        gridView.setAdapter(adapter);

        // Enable features
        gridView.setScrollable(true);
        gridView.setScalable(true);

        // Optional: Set scale limits
        gridView.setMinScaleFactor(0.3f);
        gridView.setMaxScaleFactor(3.0f);
    }
}
```

## Advanced Usage

### Creating Custom Cells

Extend the `Cell<T>` class to create any visual element you need. Override the `onDraw` method to implement your custom drawing logic.

```java
public class ImageCell extends Cell<Bitmap> {
    @Override
    protected void onDraw(Bitmap data, Canvas canvas, int column, int row, float width, float height, float scaleFactor) {
        if (data != null) {
            // Draw the bitmap scaled to fit the cell
            RectF destRect = new RectF(0, 0, width * scaleFactor, height * scaleFactor);
            canvas.drawBitmap(data, null, destRect, null);
        }
    }
    // ... also implement measureWidth/Height if needed
}
// Remember to return this cell in your adapter's onCreateCell method for a specific type.
```

### Programmatic Navigation

```java
// Scroll to make cell (5, 10) visible
gridView.moveTo(5, 10);

// Fine-grained control with pixel offsets
// gridView.moveTo(targetColumn, targetRow, offsetX, offsetY);
```

## Performance

This component is built from the ground up for performance with large datasets:
*   **On-Demand Drawing:** Only the cells currently visible on screen are drawn.
*   **Efficient Scaling:** Scaling and translation are handled at the canvas level, not by recreating views.
*   **Cell Reuse:** The `CellAdapter` reuses `Cell` objects for the same types, minimizing object allocation during scrolling.

## License

Copyright (c) 2025 kkaheng

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


## Acknowledgments

*This README and the initial project documentation were collaboratively crafted by kkaheng and DeepSeek-V3, who provided architectural insights and editorial support.*
