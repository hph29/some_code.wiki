# CS 498 Data Visualization Final
## Interface Design
- Task Analysis
  1. Study the way a person complete a task
  2. decompose task into individual user steps - action
  3. basic action may share among multiple tasks
- Dialog Design
  1. Determine how user and computer communicate
  2. choose display elements
  3. choose user interface widgets
  4. connect actions to widgets
## Narrative Visualization
- Elements of the Visual Narrative
  - Structure: Help navigate scene
  - Highlight: Directing user's attension in a scene
  - Transition: Keep user oriented between scenes
- Order: Linear, User-directed, Random-access
- Interactivity: Number of ways the user can maniputate visualization, how user learns to do that.
## Narrative Layouts
- Visual Ordering: Video, Magazine, Comic, Flow, Slide show, Partitined poster, annotated chart.
- A model for Narrative Visualization: Scenes, Annotation, Parameters, Triggers.
- Martini Glass: A slide show followed by free-form exploration
- Interative Slideshow Structure: - A slide show with the ability to drill down into the details in each slide
- Drill-down story: A single scene with the ability to initiate a slide show from select points in the scene
## Vega
- Reactive Vega
  - `,` And
  - `[]` Filter `[A][B]` Filter with condition "A" and "B"  
  - `[a,b] > c` creates a stream of "c" events but only the ones that occur between "a" and "b"
  - `mousemove{3ms,5ms}` mousemove events between 3ms and 5ms apart
- Vega Lite
  - The collection of data points are represented by a minimal number of "backing points" (boundary data points)
    - Single data points
    - Max/min pair of data points
    - Predicate function




