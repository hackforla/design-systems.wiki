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

<!-- "Documentation Tool Findings" -->
[Storybook]: https://storybook.js.org/
[Styleguidist]: https://react-styleguidist.js.org/
[Fractal]: https://fractal.build/
[Pattern Lab]: https://patternlab.io/
[Docusaurus]: https://docusaurus.io/
[Cupper]: https://thepaciellogroup.github.io/cupper/
[Bit]: https://bit.dev/
[React DocGen]: https://github.com/reactjs/react-docgen

<a name="Top"/>

| Table of Contents | 
| ------------- |
| [Research Questions](#ResearchQuestions) |
| [Documentation Tool Findings](#DocumentationToolFindings) |
| [Conclusion](#Conclusion) |
| [Next Steps](#NextSteps) |

**Specific Documentation Tool Findings**
| [Storybook](#Storybook) 
| [Styleguidist](#Styleguidist) 
| [Fractal](#Fractal) 
| [Pattern Lab](#PatternLab) 
| [Docusaurus](#Docusaurus) 
| [Cupper](#Cupper) 
| [Bit](#Bit) 
| [React DocGen](#ReactDocGen) 




---

# Research, Findings & Conclusion:  Documentation Tools

<a name="ResearchQuestions"/>

## Research Questions to Answer as Devs figure out configuration & initial code:

- How long did exploring take, from research to base template? 
   * Log time
- Is the tool’s documentation easy to understand? 
   * Did you have to use other dev’s GitHub repo to understand the docs
- Figure out settings:
   * What is the out of the box setting? 
   * What add-ons are available?
- What are the pros?
   * What do you like about this tool?
- What are the cons? 
   * What are your struggles with this tool?

[Return to top](#Top)

<a name="DocumentationToolFindings"/>

<a name="Storybook"/>

### Storybook

<details>
<summary>Click to View Screen Captures of Storybook</summary>
<img src="https://user-images.githubusercontent.com/68657634/136643123-42759c30-de9c-4c0f-99a7-8cccc128fb51.gif">
</details>

 How long did exploring take, from research to base template?
* 40+ min.

 Is the tool’s documentation easy to understand?
* Storybook's documentation and GitHub ReadMe are easy to understand.
* Storybook setup guide: [Storybook readme](https://github.com/storybookjs/storybook/blob/master/app/react/README.md).

 Figure out settings:
* The out of the box setting is a boilerplate with button, header, introduction stories and page.
* [Addons](https://storybook.js.org/docs/react/addons/introduction) are available.

 What are the pros?
* Easy to set up.
* Lots of features.
* Good documentation.
* Clean interface.
* Lots of resources because people use this documentation tool. 

 What are the cons?
 * There are lots of resources, accidentally created a deprecated version of storybook.


[Return to top](#Top)

<a name="Styleguidist"/>

### Styleguildist

<details>
<summary>Click to View Screen Captures of Styleguidist</summary>
<img src="https://user-images.githubusercontent.com/68657634/136644168-f453cf80-4209-4438-9160-aa78ac5990ec.gif">
</details>

#### How long did exploring take, from research to base template? 
* 30 min.

#### Is the tool’s documentation easy to understand?
* Relatively easy. All the steps are available to create this documentation tool for the existing components.

#### Figure out settings:
* Out of the box setting points directly to components.

#### What addons are available?
* No addon available.

#### What are the pros?
* Works with React out of the box.
* Styleguidist automatically find the component file.
* Easy to document components, putting components directly into md files. 
* Work with PropTypes and TypeScript.
* Minimalistic design.

#### What are the cons?
* Not interactive.

[Return to top](#Top)

<a name="Fractal"/>

### Fractal

<details>
<summary>Click to View Fractal User Interface Sample</summary>
<img width="1473" alt="Screen Shot 2021-08-05 at 7 51 07 PM" src="https://user-images.githubusercontent.com/25972384/130392623-bc60938a-b97e-4d0e-8a94-5201094d589e.png">
</details>

#### How long did exploring take, from research to base template? 
* 5-10 mins to set up the base template. However need extra time to learn Handlebars.

#### Is the tool’s documentation easy to understand? 
* Yes.

#### Did you have to use other dev’s GitHub repo to understand the docs?
* No.

#### What is the out of the box setting? 
* The basic folder structure and config was created by their cli tool.

#### What are the pros? What do you like about this tool?
* Easy to setup.

#### What are the cons?
* Not necessarily a con, but it uses a template engine. It comes with handlebars out of the box but they have [adapters](https://fractal.build/guide/customisation/template-engines.html#available-adapters) for other template engines. 


[Return to top](#Top)

<a name="PatternLab"/>

### Pattern Lab

<details>
<summary>Click to View Screen Captures of Pattern Lab</summary>
<img src="https://user-images.githubusercontent.com/68657634/136642998-4713d519-4010-4793-9bd3-b647693058f2.gif">
</details>

#### How long did exploring take, from research to base template?
 * 5-10 minute to set up the base template. However need extra time to learn Handlebars or Twig.

#### Is the tool’s documentation easy to understand?
 * Documentation is easy to understand and easy to follow.

#### Figure out settings:
 * Full pattern template is available out of the box.
 * There are customizable templates.

#### What addons are available?
* No addons is needed.

#### What are the pros?
* Documentation is clean and well written.

#### What are the cons?
* Need time to learn templating language to use this tool.


[Return to top](#Top)

<a name="Docusaurus"/>

### Docusaurus

<details>
<summary>Click to View Screen Captures of Docusaurus</summary>
<img src="https://user-images.githubusercontent.com/68657634/136681436-83f1b5e6-bb87-49e4-bbe8-96e7dbc6c94f.gif">
</details>

#### How long did exploring take, from research to base template?
* 40+ minutes.

#### Is the tool’s documentation easy to understand?
* Yes, very easy to understand and easy to get started with. Docs are very clear and there are example GitHub repos of bigger projects that use Docusaurus. Using example GitHub repos are not needed to get started. I'd say it would be if you needed to do more advanced styling.

#### Figure out settings:
* Out of the box we use normal react, markdown, and theming(light and dark theme). There are additional plugins that we can use, but I haven't checked those out yet.

#### What are the pros?
* React Developers can easily get on board and use this tool. In terms of writing content for docs, anyone can come in and write using markdown as well.

#### What are the cons?
* I haven't encountered anything troubling yet. All my findings have been positive thus far. I can update if I do find something.

[Return to top](#Top)

<a name="Cupper"/>

### Cupper
#### How long did exploring take, from research to base template? 
* 5-10mins to set up the base template. However need extra time to learn Hugo.io.

#### Is the tool’s documentation easy to understand? 
* Yes.

#### Did you have to use other dev’s GitHub repo to understand the docs?
* No.

#### What is the out of the box setting? 
* It created a copy of it's own [documentation page](https://thepaciellogroup.github.io/cupper/patterns/installation/).

#### What are the pros? What do you like about this tool?
* Available offline as a progressive web app.
* Output is a responsive, screen reader and keyboard accessible static site.
* Automated Github Pages deployment.
* Includes a single-page printable version suitable for PDF conversion.

#### What are the cons?
* Not necessarily a con but it uses a template engine([hugo](https://gohugo.io/)).

[Return to top](#Top)

<a name="Bit"/>

### Bit

<details>
<summary>Click to View Screen Captures of Bit</summary>
<img src="https://user-images.githubusercontent.com/68657634/136646136-3c364082-26f0-464f-b0f4-7a497b2eb116.gif">
</details>

#### How long did exploring take, from research to base template?
 * 1 hour.

#### Is the tool’s documentation easy to understand?
 * Relatively easy. This documentation tool has its own ecosystem.
 
#### Figure out settings:
* Bit has base template settings.
* Bit has UML dependencies visualization.
 
#### What are the pros?

* It accommodates React, TypeScript and other npm packages.
* Base templates are thorough and organized.
* Creating components using Bit cli.
* Variety of components other people built to incorporate in project.
 
#### What are the cons?
* Learn the Bit ecosystem.


[Return to top](#Top)

<a name="ReactDocGen"/>

### React DocGen

#### How long did exploring take, from research to base template?
 * 10 min
 
#### Styleguidist uses react-docgen to parse source files (not transpiled). 
#### react-docgen finds exported React components and generates documentation based on PropTypes or Flow annotations.


[Return to top](#Top)

<a name="Conclusion"/>

## Conclusion

The documentation tools we researched use different methods to render the documentation:
* Fractal, Pattern Lab, Cupper use templating engine.
* Storybook, Styleguidist, Docusaurus and Cupper use md and/or mdx.
* Storybook and Styleguidist both support TypeScript and PropType.
* Bit have own ecosystem and use their cli.

All of the documentation tool have out of the box demo setting which provides the project base templates.

All documentation are straightforward and easy to understand.

All documentation tools are good for documenting source code and visual representation of the components.

Styleguidist is the fastest to setup and integrate with the existing project.

Depending on the project's need, they may choose any of the documentation tools.

[Return to top](#Top)

<a name="NextSteps"/>

## Next Steps

Dev team is done with all research. User research findings and conclusion determine whether dev team is necessary for design systems project.

[Return to top](#Top)
