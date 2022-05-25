# List of design system resources 
* [A frequently updated collection of Design System examples, articles, tools and talks](https://designsystemsrepo.com)
* [A Figma publication for design systems creators, designers, developers, and managers](http://assets.runemadsen.com/classes/programming-design-systems/a-history-of-design-systems/index.html)
* [Design Systems Checklist](https://www.designsystemchecklist.com)
* [A repository of publicly available design systems and pattern libraries](https://adele.uxpin.com)
* [A list of design systems made in Figma](https://www.designsystemsforfigma.com)
* [Design System Survey](https://designsystemssurvey.seesparkbox.com/2021/)
* ["Reimagining Atlassian Design System" conference talk](https://www.youtube.com/watch?v=_pfyLVXTVSQ) and DS team members' [discussions on the video](https://github.com/hackforla/design-systems/discussions/170)
* [_Design Systems_ by Alla Kholmatova](https://www.smashingmagazine.com/provide/eBooks/design-systems.pdf)
* [Invision's Design Systems Handbook](https://www.designbetter.co/design-systems-handbook)
* [Defining Design Systems](https://medium.com/eightshapes-llc/defining-design-systems-6dd4b03e0ff6)
* [Design Systems podcast](https://podcast.clearleft.com/season01/episode01/) (15 min)
* [Picking Parts, Products & People](https://medium.com/eightshapes-llc/picking-parts-products-people-a06721e81742)

# Developer research findings

_Qiqi Zheng, August 2021_ 

## React project components

<!-- Markdown Reference-links -->

[311 Data]: https://github.com/hackforla/311-data
[Civic Tech Index]: https://github.com/civictechindex/CTI-website-frontend
[Engage]: https://github.com/hackla-engage
[Expunge Assist]: https://github.com/hackforla/record-clearance/
[Food Oasis]: https://github.com/hackforla/food-oasis
[Home Unite Us]: https://github.com/hackforla/homeuniteus
[LA TDM Calculator]: https://github.com/hackforla/tdm-calculator
[Lucky Parking]: https://github.com/hackforla/lucky-parking
[VRMS]: https://github.com/hackforla/VRMS

### Research Questions

1. What are the in-house components in this codebase?
2. What in-house components are based on UI-component libraries like Material-UI
3. What Material UI components are used in the project
4. What is the styling library?
5. Is there type checking library?

### Findings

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

## Documentation tools

<!-- Markdown Reference-links -->


[Storybook]: https://storybook.js.org/
[Styleguidist]: https://react-styleguidist.js.org/
[Fractal]: https://fractal.build/
[Pattern Lab]: https://patternlab.io/
[Docusaurus]: https://docusaurus.io/
[Cupper]: https://thepaciellogroup.github.io/cupper/
[Bit]: https://bit.dev/
[React DocGen]: https://github.com/reactjs/react-docgen

### Research Questions

to be answered as the developers figure out configuration & initial code:

- How long did exploring take, from research to base template? 
- Is the tool’s documentation easy to understand? Did you have to use other dev’s GitHub repo to understand the docs?
- What is the out of the box setting? 
- What add-ons are available?
- What are the pros? What do you like about this tool?
- What are the cons? What are your struggles with this tool?

### Findings

The documentation tools we researched use different methods to render the documentation:
* Fractal, Pattern Lab, Cupper use templating engine.
* Storybook, Styleguidist, Docusaurus and Cupper use md and/or mdx.
* Storybook and Styleguidist both support TypeScript and PropType.
* Bit have own ecosystem and use their cli.

All of the documentation tools have out of the box demo setting which provides the project base templates. All documentation are straightforward and easy to understand. All documentation tools are good for documenting source code and visual representation of the components. Depending on the project's needs, they may choose any of the documentation tools.

Styleguidist is the fastest to setup and integrate with the existing project.

Dev team is done with all research. User research findings and conclusion determine whether dev team is necessary for design systems project.

### Storybook
<img src="https://user-images.githubusercontent.com/68657634/136643123-42759c30-de9c-4c0f-99a7-8cccc128fb51.gif">

Exploring from research to base template took 40+ minutes. [Documentation and GitHub ReadMe](https://github.com/storybookjs/storybook/blob/master/app/react/README.md) are easy to understand. The out of the box setting is a boilerplate with button, header, introduction stories and page. [Addons](https://storybook.js.org/docs/react/addons/introduction) are available. 
#### Pros
* Easy to set up 
* lots of features
* good documentation
* clean interface
* lots of resources because people use this documentation tool

**Cons:** There are lots of resources, accidentally created a deprecated version of storybook.


### Styleguildist 
<img src="https://user-images.githubusercontent.com/68657634/136644168-f453cf80-4209-4438-9160-aa78ac5990ec.gif"> 

Exploring from research to base template took 30 minutes. Documentation is relatively easy to understand. All the steps are available to create this documentation tool for the existing components. Out of the box setting points directly to components. No addons available.
#### Pros
* Works with React out of the box.
* Styleguidist automatically find the component file.
* Easy to document components, putting components directly into md files. 
* Work with PropTypes and TypeScript.
* Minimalistic design.

**Cons:** Not interactive.

### Fractal

<img width="1473" alt="Screen Shot 2021-08-05 at 7 51 07 PM" src="https://user-images.githubusercontent.com/25972384/130392623-bc60938a-b97e-4d0e-8a94-5201094d589e.png">

5-10 mins to set up the base template. Need extra time to learn Handlebars. Easy to understand documentation. The basic folder structure and config was created by their cli tool. Not necessarily a con, but it uses a template engine. It comes with handlebars out of the box but they have [adapters](https://fractal.build/guide/customisation/template-engines.html#available-adapters) for other template engines. 

### Pattern Lab

<img src="https://user-images.githubusercontent.com/68657634/136642998-4713d519-4010-4793-9bd3-b647693058f2.gif">

5-10 minute to set up the base template. However need extra time to learn Handlebars or Twig. Documentation is easy to understand. Full pattern template is available out of the box. There are customizable templates. No addon is needed. Need time to learn templating language to use this tool.

### Docusaurus

<img src="https://user-images.githubusercontent.com/68657634/136681436-83f1b5e6-bb87-49e4-bbe8-96e7dbc6c94f.gif">

Exploring from research to base template took 40+ minutes. Documentation was very easy to understand and easy to get started with. Docs are very clear and there are example GitHub repos of bigger projects that use Docusaurus. Using example GitHub repos are not needed to get started. I'd say it would be if you needed to do more advanced styling. Out of the box we use normal react, markdown, and theming(light and dark theme). There are additional plugins that we can use, but I haven't checked those out yet. React Developers can easily get on board and use this tool. In terms of writing content for docs, anyone can come in and write using markdown as well.

### Cupper
5-10mins to set up the base template. However need extra time to learn Hugo.io. Easy to understand documentation. Out of the box, it created a copy of it's own [documentation page](https://thepaciellogroup.github.io/cupper/patterns/installation/). Not necessarily a con but it uses a template engine([hugo](https://gohugo.io/)).

#### Pros
* Available offline as a progressive web app.
* Output is a responsive, screen reader and keyboard accessible static site.
* Automated Github Pages deployment.
* Includes a single-page printable version suitable for PDF conversion.

### Bit

<img src="https://user-images.githubusercontent.com/68657634/136646136-3c364082-26f0-464f-b0f4-7a497b2eb116.gif">

Exploring from research to base template took 1 hour. Documentation was relatively easy to understand. This documentation tool has its own ecosystem. Bit has base template settings and UML dependencies visualization.
 
#### Pros

* It accommodates React, TypeScript and other npm packages.
* Base templates are thorough and organized.
* Creating components using Bit cli.
* Variety of components other people built to incorporate in project.
 
**Cons:** need to learn the Bit ecosystem.

### React DocGen

Exploring from research to base template took 10 minutes. Styleguidist uses react-docgen to parse source files (not transpiled). react-docgen finds exported React components and generates documentation based on PropTypes or Flow annotations.