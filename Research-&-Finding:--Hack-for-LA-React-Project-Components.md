# Research Finding:

## Questions to Answer as Devs Go Through Each Project Codebase:

1. What are the in-house components in this codebase?
2. What in-house components are based on UI-component libraries like Material-UI
3. What Material UI components are used in the project

## Projects Findings
### 311 Data
1. 311 Data uses Material-UI components
**MUI components:**
   * Typography
   * Container
   * Chip
   * Card
   * Icons
   * AppBar
   * Button
   * Toolbar
   * Menu
   * MenuItem

In-house built on Material-UI
   * Searchbar
   * Footer 
   * Header
   * MultiSelect

2. Type checking with PropTypes
3. Styling with Material-UI styling

### Civic Tech Index
1. Civic Tech Index uses Material-UI components
**MUI components:**
   * Typography
   * Box
   * Grid
   * Icons
   * Container

In-house built on Material-UI
2. No type checking
3. Styling with Material-UI styling

### Engage
1. Engage uses Semantic-UI-React components
2. Type Checking with PropTypes

### Expunge Assist
1. Expunge Assist uses Material-UI components
   * Button
   * Checkbox
   * Container
   * Input
   * Popup
   * Progress Bar
   * Radio Buttons
   * Textfield

In-house built with Material-UI
   * Header
   * Navbar

2. Type checking with TypeScript
3. Styling with Material UI styling

### Food Oasis
1. Food Oasis uses Material-UI components
2. Type checking with PropTypes
3. Food Oasis Has Storybook for documentation

### Home Unite Us
1. Home Unite Us uses Material-UI components
   * Textfield
   * Divider
   * Button
   * Modal
   * Card
   * Checkbox
   * Radio Buttons
   * Styled Components
   * Button
   * Container
   * Link
   * Table
2. Type checking with TypeScript

### LA TDM Calculator
1. LA TDM Calculator creates in-house components
   * About
   * Errorpage
   * Footer
   * Header
   * Nav
   * Pagination
   * sidebar

2. Type checking with Proptypes
3. Uses react-jss(cssinjs) for all their styling & Uses clsx constructing className string conditionally

### Lucky Parking
Lucky Parking creates in-house components
   * sidebar
   * header
   * search bar
   * map

2. Type checking with PropTypes
3. Uses sass for all their styling


### VRMS
1. VRMS creates In-house Components:
   * Header
   * Footer
   * Form: new user forms 
   * Error
   * Dashboard
   * Buttons:
      * Check in button
      * Create new profile button

2. Uses SASS for all their styling

## Conclusion: 


 
### After we answer the previous questions, our next step is figuring out what would be the starter components for the design system repo. 

1. What components do the projects have?
2. Should we reinvent the wheel?
3. What is our next step in making a design system MVP?

### Component Research Findings Summary 

Current Hack for LA React projects use UI component libraries, such as Material-UI and Semantic-UI, to build their in-house components.

With our research, we have no need to create a full-fledged UI component library. We plan to document our Design System with tools like Storybook with a handful of simple components.

Our next steps in making the design system MVP is to finalize tech stack and explore various documentation tools with one in-house button component. 
