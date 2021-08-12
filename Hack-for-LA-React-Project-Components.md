<!-- README: Style Guide -->
<!-- 
This wiki is formatted into two main sections: the *metadata*, and the *content*. This README, and directly below, is the *metadata*. These are not seen by visitors, but is there to utilize Markdown's limited programatic abilities.

Directly below the README are the Markdown reference-links, which are key, value pairs. The keys follow Python's convention for variable names. The first word of every key is always the linked website, followed by one or two words related to the link's content. Values are always links.

If the links are ever dead, for any reason, please only replace it from the Markdown Reference-links below and not further into the document.

The image links are not made into reference-links. Images might require resizing, so putting them in HTML <img> tags is more convenient for code maintenance purposes.

After the metadata, is the *content* of the Wiki. The style of every section is as such:

---

<a name="Title">

### Title

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. 

[Return to top](#Top)

---

This pattern provides user-friendly navigation.

Likewise, most images are placed in dropdown using this format:

---

<details>
<summary>Title</summary>

<br>

> <img src="images/title-detail.png" width="" height="" />

<br>

</details>

---

This format prevents cluttering.

On the topic of images, the images lives in the 'images' directory, which is housed inside the wiki's repository. On Github's interface, the 'images' directory is invisible. To make changes to the directory, the wiki's repository must first be cloned locally.

When editing this wiki on the Github's interface, previews of the images are broken. This is normal, and is the result of using relative links as the source of the images. When not editing, the images should appear as normal.

The names of the images follow the format 'title of section'-'detail1'-'detail2'.

Also, images are marked using purple/orange rather than red because Github's green color scheme makes it hard for those with red-green blindness to discern the marks from Github's colors.

Note: The styles outlined in this README are not set in stone. They are only there to assist people who read and/or edit this Wiki. Should any of the styles no longer serve this purpose, feel free to perform edits as needed and update this README.

For more information on Markdown, visit: https://www.markdownguide.org/basic-syntax/ and https://guides.github.com/features/mastering-markdown/.
-->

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

<a name="Top"/>

| Table of Contents | 
| ------------- |
| [Research Questions](#ResearchQuestions) |
| [Projects Findings](#ProjectsFindings) |
| [Conclusion](#Conclusion) |
| [Next Steps](#NextSteps) |

**Specific Project Findings**
| [311 Data](#311Data) 
| [Civic Tech Index](#CivicTechIndex) 
| [Engage](#Engage) 
| [Expunge Assist](#ExpungeAssist) 
| [Food Oasis](#FoodOasis) 
| [Home Unite Us](#HomeUniteUs) 
| [LA TDM Calculator](#LATDMCalculator) 
| [Lucky Parking](#LuckyParking) 
| [VRMS](#VRMS) 



---

# Research, Findings & Conclusion:  Hack for LA React Project Components

<a name="ResearchQuestions"/>
## Research Questions to Answer as Devs Go Through Each Project Codebase:

1. What are the in-house components in this codebase?
2. What in-house components are based on UI-component libraries like Material-UI
3. What Material UI components are used in the project
4. What is the styling library?
5. Is there type checking library?


[Return to top](#Top)

<a name="ProjectsFindings"/>

## Projects Findings

<a name="311Data"/>

### [311 Data]
1. 311 Data uses Material-UI components
* **MUI components:**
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

* **In-house built on Material-UI**
   * Searchbar
   * Footer 
   * Header
   * MultiSelect

2. Styling with Material-UI styling
3. Type checking with PropTypes

[Return to top](#Top)

<a name="CivicTechIndex"/>

### [Civic Tech Index]
1. Civic Tech Index uses Material-UI components
* **MUI components:**
   * Typography
   * Box
   * Grid
   * Icons
   * Container

* **In-house built on Material-UI**
2. Styling with Material-UI styling
3. No type checking

[Return to top](#Top)

<a name="Engage"/>

### [Engage]
1. Engage uses Semantic-UI-React components
2. Type Checking with PropTypes

[Return to top](#Top)

<a name="ExpungeAssist"/>

### [Expunge Assist]
1. Expunge Assist uses Material-UI components
* **MUI components:**
   * Button
   * Checkbox
   * Container
   * Input
   * Popup
   * Progress Bar
   * Radio Buttons
   * Textfield

* **In-house built with Material-UI**
   * Header
   * Navbar

2. Styling with Material UI styling
3. Type checking with TypeScript

[Return to top](#Top)

<a name="FoodOasis"/>

### [Food Oasis]
1. Food Oasis uses Material-UI components
2. Type checking with PropTypes
3. Food Oasis Has Storybook for documentation

[Return to top](#Top)

<a name="HomeUniteUs"/>

### [Home Unite Us]
1. Home Unite Us uses Material-UI components
* **MUI components:**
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

[Return to top](#Top)

<a name="LATDMCalculator"/>

### [LA TDM Calculator]
1. LA TDM Calculator creates in-house components
* **In-house components**
   * About
   * Errorpage
   * Footer
   * Header
   * Nav
   * Pagination
   * sidebar

2. Uses react-jss(cssinjs) for all their styling & Uses clsx constructing className string conditionally
3. Type checking with Proptypes

[Return to top](#Top)

<a name="LuckyParking"/>

### [Lucky Parking]
Lucky Parking creates in-house components
* **In-house components**
   * sidebar
   * header
   * search bar
   * map

2. Uses sass for all their styling
3. Type checking with PropTypes

[Return to top](#Top)

<a name="VRMS"/>

### [VRMS]
1. VRMS creates In-house Components:
* **In-house components**
   * Header
   * Footer
   * Form: new user forms 
   * Error
   * Dashboard
   * Buttons:
      * Check in button
      * Create new profile button

2. Uses SASS for all their styling

[Return to top](#Top)

<a name="Conclusion"/>

## Conclusion: 
 
### After we answer the previous questions, our next step is figuring out what would be the starter components for the design system repo. 

1. What components do the projects have?
2. Should we reinvent the wheel?
3. What is our next step in making a design system MVP?

### Component Research Findings Summary 

Current Hack for LA React projects use UI component libraries, such as Material-UI and Semantic-UI, to build their in-house components.

With our research, we have no need to create a full-fledged UI component library. We plan to document our Design System with tools like Storybook with a handful of simple components.

[Return to top](#Top)

<a name="NextSteps"/>

## Next Steps
Our next steps in making the design system MVP is to finalize tech stack and explore various documentation tools with one in-house button component. 

[Return to top](#Top)
