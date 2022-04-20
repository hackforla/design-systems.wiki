_Qiqi Zheng, Aug 12, 2021_

<!-- Markdown Reference-links -->

<!-- "Projects Findings" -->
[311 Data]: https://github.com/hackforla/311-data
[Civic Tech Index]: https://github.com/civictechindex/CTI-website-frontend
[Engage]: https://github.com/hackla-engage
[Expunge Assist]: https://github.com/hackforla/record-clearance/
[Food Oasis]: https://github.com/hackforla/food-oasis
[Home Unite Us]: https://github.com/hackforla/homeuniteus
[LA TDM Calculator]: https://github.com/hackforla/tdm-calculator
[Lucky Parking]: https://github.com/hackforla/lucky-parking
[VRMS]: https://github.com/hackforla/VRMS

# Research Questions

1. What are the in-house components in this codebase?
2. What in-house components are based on UI-component libraries like Material-UI
3. What Material UI components are used in the project
4. What is the styling library?
5. Is there type checking library?

# Findings

Current Hack for LA React projects use UI component libraries, such as Material-UI and Semantic-UI, to build their in-house components. With our research, we have no need to create a full-fledged UI component library. We plan to document our Design System with tools like Storybook with a handful of simple components.

Our next steps in making the design system MVP is to finalize tech stack and explore various documentation tools with one in-house button component. 

* What would be the starter components for the design system repo?
* What components do the projects have?
* Should we reinvent the wheel?
* What is our next step in making a design system MVP?

# Findings

### [311 Data]
* Material-UI components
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

* In-house built on Material-UI
   * Searchbar
   * Footer 
   * Header
   * MultiSelect

* Styling with Material-UI styling
* Type checking with PropTypes

### [Civic Tech Index]
* Material-UI components
   * Typography
   * Box
   * Grid
   * Icons
   * Container
* Styling with Material-UI styling
* No type checking

### [Engage]
* Engage uses Semantic-UI-React components
* Type Checking with PropTypes

### [Expunge Assist]
* Material-UI components
   * Button
   * Checkbox
   * Container
   * Input
   * Popup
   * Progress Bar
   * Radio Buttons
   * Textfield

* In-house built with Material-UI
   * Header
   * Navbar

* Styling with Material UI styling
* Type checking with TypeScript

### [Food Oasis]
* Material-UI components
* Type checking with PropTypes
* storybook for documentation

### [Home Unite Us]
* Material-UI components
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
* Type checking with TypeScript

### [LA TDM Calculator]
* creates in-house components
   * About
   * Errorpage
   * Footer
   * Header
   * Nav
   * Pagination
   * sidebar
* Uses react-jss(cssinjs) for all their styling & Uses clsx constructing className string conditionally
* Type checking with Proptypes

### [Lucky Parking]
* creates in-house components
   * sidebar
   * header
   * search bar
   * map
* Uses sass for all their styling
* Type checking with PropTypes

### [VRMS]
* creates In-house Components:
   * Header
   * Footer
   * Form: new user forms 
   * Error
   * Dashboard
   * Check in button
   * Create new profile button
* Uses SASS for all their styling