# Autonomous Warehouse Robot Simulation System

## Group Members

| Name | Roll Number |
|---|---|
| Umar Abdullah | 70181291 |
| Muhammad Hadi | 70181147 |
| Junaid Aamer | 70181015 |

## Demo Video

A demo video is included in this repository as `demo.mp4` (or can be accessed from the repository root).

The demo video demonstrates the main project features:

- The 6 x 6 warehouse grid, five simulated robots, shelves, an obstacle, and the packing station.
- Creating normal and urgent orders.
- Stock reservation when an order is accepted.
- The priority system for urgent and normal orders.
- Cancelling a pending order and releasing its reserved stock.
- Robots moving to product shelves and then to the packing station.
- Choosing BFS or Dijkstra for pathfinding.
- Restocking products and adding a new product shelf.
- Saving and loading supported data through SQLite.

## 1. Project Overview

The Autonomous Warehouse Robot Simulation System is a C++17 project. It represents a small warehouse where products are stored on shelves and simulated robots move around to collect products and take them to a packing station.

The project has two ways to run:

- **3D GUI version:** A Windows desktop application that shows the warehouse through an isometric 3D view.
- **Console version:** A text-based application that runs in Command Prompt.

The 3D view is a software simulation. It is not a physical robot controller or a first-person video game.

## 2. Main Features

- A warehouse represented by a 6 x 6 grid.
- Five simulated robots with starting positions and battery values.
- Product records containing IDs, names, quantities, prices, and shelf positions.
- Normal and urgent customer orders.
- Automatic stock reservation for accepted orders.
- A circular queue for normal orders.
- A binary max-heap for urgent orders. Higher-priority urgent orders are handled first.
- Order cancellation for pending orders, with reserved stock released.
- Robot movement to product shelves and the packing station.
- BFS and Dijkstra pathfinding options.
- Product restocking and the option to add a product at a valid warehouse cell.
- Reachability checks when placing a new product shelf.
- Activity and simulation statistics.
- SQLite data storage when the database can be opened.

## 3. Technologies and Requirements

- C++17
- Windows 10 or Windows 11
- MinGW-w64 with `gcc` and `g++`
- OpenGL and Windows graphics libraries
- SQLite source files included in the project: `sqlite3.c` and `sqlite3.h`

Add the MinGW-w64 `bin` folder to the Windows PATH. This allows Command Prompt to find `gcc` and `g++`.

You do not need to install SQLite separately. The build scripts compile the SQLite source file included in the project.

## 4. Project Files

Keep all project files together in the repository root folder. The main files include:

| File | Purpose |
|---|---|
| `gui.cpp` | Windows GUI and OpenGL 3D warehouse view. |
| `main.cpp` | Console version of the application. |
| `build_gui.bat` | Builds and starts the 3D GUI version. |
| `build.bat` | Builds and starts the console version. |
| `run_tests.bat` | Builds and runs the included test programs. |
| `Graph.cpp`, `Graph.h` | Warehouse graph, BFS, and Dijkstra pathfinding. |
| `Warehouse.cpp`, `Warehouse.h` | Warehouse grid and cell management. |
| `Robot.cpp`, `Robot.h` | Robot information and movement. |
| `Simulation.cpp`, `Simulation.h` | Simulation, robot tasks, order processing, and statistics. |
| `Product.cpp`, `Product.h` | Product information. |
| `Inventory.cpp`, `Inventory.h` | Product inventory management. |
| `ProductHashTable.cpp`, `ProductHashTable.h` | Hash table used to find products by ID. |
| `OrderTask.cpp`, `OrderTask.h` | Orders, tasks, normal-order queue, and urgent-order heap. |
| `PositionStack.cpp`, `PositionStack.h` | Stack used to store robot position history. |
| `ActivityLog.h` | Linked-list activity log. |
| `SqliteDatabase.cpp`, `SqliteDatabase.h` | SQLite database operations. |
| `sqlite3.c`, `sqlite3.h` | Included SQLite implementation and header. |
| `AppCore.h`, `DatabaseManager.h`, `DbObservers.h`, `SimulationObserver.h` | Shared application, database, and observer support. |
| `Position.h` | Warehouse position data type. |
| `test_all.cpp`, `test_final.cpp`, `test_phase1_2.cpp`, `test_phase3.cpp` | Test and demonstration programs. |

## 5. How to Build and Run the 3D GUI

1. Make sure MinGW-w64 is installed and `gcc` and `g++` are available in Command Prompt.
2. Double-click `build_gui.bat` inside the project folder.

You can also open Command Prompt inside the project folder and run:

```bat
build_gui.bat
