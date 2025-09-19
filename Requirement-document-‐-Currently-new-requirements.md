## Dual Data Input

- [x] **Dual File Input**: The application must accept two separate CSV files: one for grain size data and another for GPS data.

- [x] **GPS File Format**: The GPS file is required to have three columns: sample name, latitude, and longitude. The client will ensure the file adheres to this format.

## Add help section

- [x] The application should provide a button on startup that, when clicked, displays an example of the required CSV format for both the GPS and grain size data files to help users prevent errors.

## Map View & Interaction

The primary and most critical feature of the new application is allowing users to rapidly and intuitively select data points on a map and instantly see the corresponding data graphs.

- **Map Point Selection**:

  - [x] **Multi-Selection select**: Users want to be able to select multiple points by holding `Option/Alt` while clicking, or by dragging the mouse to draw a rectangular selection box.

  - [x] **Selection Volume**: The typical number of points selected at once will be in the dozens, with a maximum of around 150, not thousands. Performance should be optimized for this scale.

- **Point Display**:

  - [x] **Display Group Number**: Each point marker on the map should directly display its assigned group number (e.g., a circle with the number "1") instead of a generic info icon.

  - [x] **Color Coding**: Points belonging to different groups should be marked with different colors. This is "very important" for quick visual pattern recognition.

- **Map Tools**:

  - [x] **Measurement Tool**: A tool to measure the distance between points on the map is required. This can be implemented as an icon (e.g., a measuring tape) in the toolbar.

  - [x] **Drawing Tools**: The arrow tool.

	- [x] Supports full-screen operation, synchronizing the small window and large window states.

# Data Analysis & Graphing

- **Number of Groups Selection**:
  - [ ] Users want to be able to click on a point in the R-entropy graph (which corresponds to a specific number of groups), and the application should immediately update the map colors/group numbers and the grain size distribution graphs accordingly.
- **Grain Size Graph Interaction**:
  - [ ] Users must be able to click on any individual curve within a graph to identify which sample it corresponds to. This feature is "very, very important."
  - [ ] **Coordinate Display**: When hovering over or clicking a point on a curve, the coordinates of that point (grain size and percentage) should be displayed.
- **Graph Formatting & Appearance**:
  - [ ] **Logarithmic Axis**: The X-axis (grain size) of the grain size distribution graphs must be logarithmic by default, with an option to switch to a linear scale.
  - [ ] **Uniform Axes**: When multiple group graphs are displayed simultaneously, they must all share the same X/Y axis limits, dimensions, and scale for easy comparison in publications. A "reset" or "synchronize axes" button would be useful.
  - [ ] **Font and Line Weight**: To meet publication standards, the font size of labels and the thickness of the curves must be adjustable.

## View Linking

- [ ] **Three-Way View Linking**: Seamless, multi-directional interaction must be established between the **Map View**, the **Data List View**, and the **Graph View**. An action in one view (e.g., selecting points on the map, a curve on a graph, or an item in the list) must be immediately reflected in the other two views.

- [ ] Selecting one or more curves in a graph should highlight the corresponding points on the map.

- [x] Clicking a point on the map should highlight its corresponding entry in the data list.

## **User Interface**

**Data List Functionality**:

- [x] The sample data list needs to be sortable by all columns (e.g., sample name, group number, lat/long).

- [ ] A search bar should be added to the data list to allow users to quickly find specific samples.

- [ ] A filter option to "show only selected points" should be provided.
- [x] **Full-Screen Option**: All independent windows (like graphs and the map) should have a full-screen option.

## **Data Exporting**

- [ ] **Map Export**: The map view must be exportable in two formats: as a static image file (e.g., PNG) and as a Google Earth file (KML), the latter being crucial for collaboration.
- [ ] **Graph Export**: Graphs should be exportable as image files. If possible, they should also be exportable in an editable format (e.g., a CSV file containing the plot data for use in Excel).
- [ ] **Data Export**: The final, processed data (with group assignments) should be exportable as a CSV file.

## **Non-Functional & Project Management Requirements**

- [ ] **Hardware Specifications**: Provide recommended baseline hardware specifications for running the application effectively.
- [ ] **Project Documentation**: Complete project documentation detailing the code and its functionality is required for future reference and for citation as supplementary material in academic publications.
- [ ] **Low Priority / Out of Scope**:
  - [ ] **Temporal/Depth Data Analysis**: Analyzing 3D or vertical data from cores (down-core data) is a "nice to have" feature but has a low priority and is not required for this project phase.