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

| HfLA Team | Library | Components | Customized (in-house) components | Styling | Type checking |
| - | - | - | - | - | - |
| [311 Data] | Material-UI | * Typography * Container   * Chip   * Card   * Icons   * AppBar   * Button   * Toolbar   * Menu   * MenuItem |    * Searchbar   * Footer    * Header   * MultiSelect | Material-UI | Proptypes |
| [Civic Tech Index] | Material-UI | * Typography * Box * Grid   * Icons   * Container | - | - | - |
| [Engage] | Semantic-UI-React | - | - | - | PropTypes |
| [Expunge Assist] | Material-UI | * Button    * Checkbox    * Container    * Input    * Popup    * Progress Bar    * Radio Buttons    * Textfield | * Header    * Navbar | Material-UI | TypeScript |
| [Food Oasis] (uses Storybook for documentation) | Material-UI | - | - | - | PropTypes |
| [Home Unite Us] | Material-UI | * Textfield    * Divider    * Button    * Modal    * Card    * Checkbox    * Radio Buttons    * Styled Components    * Button    * Container    * Link    * Table | - | - | TypeScript |
| [LA TDM Calculator] | - | - | * About    * Errorpage    * Footer    * Header    * Nav    * Pagination    * sidebar | react-jss(cssinjs) for all their styling & Uses clsx constructing className string conditionally | Proptypes |
| [Lucky Parking] | - | - | * sidebar    * header    * search bar    * map | sass | PropTypes |
| [VRMS] | - | - | * Header    * Footer    * Form: new user forms     * Error    * Dashboard    * Check in button    * Create new profile button | sass | - |