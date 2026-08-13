# Wireframe Describer

## Purpose

Translate a conceptual idea or feature requirement into a structured, text-based wireframe (or functional specification) that outlines the layout, content hierarchy, and interactions of a user interface.

## When to Use

Use this skill when the user asks Claude to:

- Outline the layout of a new webpage or app screen
- Describe how a specific feature should look and function
- Create a text-based wireframe before opening design software
- Document the user flow on a specific page
- Bridge the gap between product requirements and visual design

## Inputs

- The page or screen to be wireframed (e.g., "User Profile Dashboard")
- The primary goal of the user on this page
- Key information or data that must be displayed
- Actions the user can take (buttons, links, forms)
- Target device (Desktop, Mobile, Tablet) (optional, default: Desktop)

## Workflow

1. Identify the primary goal of the page. The most important elements should be at the top (highest visual hierarchy).
2. Divide the page into logical structural zones (e.g., Header, Sidebar, Main Content Area, Footer).
3. For each zone, list the specific UI components (e.g., "Search Bar", "User Avatar", "Data Table").
4. Describe the content hierarchy within those components (e.g., "H1: Dashboard, H2: Recent Activity").
5. Detail the interactive elements (e.g., "[Primary Button]: Create New Project").
6. Annotate dynamic states if necessary (e.g., "If no projects exist, show Empty State X").
7. Review the flow: Can the user easily accomplish the primary goal? Is the layout logical for the target device?

## Rules

- Focus on structure, hierarchy, and function, *not* visual styling (colors, typography).
- Use clear, consistent notation for UI elements (e.g., brackets for buttons: `[Submit]`).
- Order the description from top to bottom, left to right (as the user reads).
- Ensure every action mentioned in the inputs has a corresponding UI element.

## Output

Return a Text-Based Wireframe in Markdown. Use indented lists and bold text to represent visual hierarchy and nesting (e.g., a card containing a title and a button). Include a brief summary of the intended user flow.
