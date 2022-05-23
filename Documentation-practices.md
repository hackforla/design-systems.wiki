> You just joined a startup and are expected to pick up the work of a previous member who has left. You’re looking through a mountain of their old files to try to understand their work, but their writing makes references to things that aren’t explained. You ask your teammates for help, but they can’t make sense of the docs, either.
> 
> Without any explanation provided about the work, the work itself is unusable. The team has little choice but to redo the previous person’s work from scratch, setting back the project by a quarter.
>
> Months later, the startup has new management that wants to take the team’s work in a new direction. The proposals mean well, but will negate the work your team has spent so much time catching up on.
> 
> Luckily, you’ve been taking notes on your thought process and decisions. Everyone is able to get the management up to speed on the project history, and align on the startup’s future plans.

# What is documentation?

Situations like the above happen in the real world more often than you'd think, and demonstrate the consequences of no or poor documentation. For a project to succeed, it’s _not_ just about completing the work itself. The **why, what you learned, and implications** need to be explained, too. This is especially important in an environment like HfLA, where people are constantly coming and going, and acquired knowledge is easily lost.

That's all what documentation is - it's **telling the story of the work**. Good documentation has so many benefits:

- increases understanding and communication amongst current, former, and future team members
- reduces confusion, superfluous work, wasted time, mistakes, conflict, and hurt feelings
- tracks your accomplishments so you can read it weeks, months, or years later and understand it

**You should document any work that you do for DS.** After you’ve finished working on something, write a blurb about it while it’s still fresh in your mind. To get a sense of how detailed your documentation needs to be, imagine what a brand new team member might need to know to not be totally confused. Here's an example:

> As part of the project to fix this feature, I worked on some new designs in my Figma sandbox (figma.c om/file/...?node-id=...) and referenced the research recommendations (drive.google.c om/file/d/...). After brainstorming with my teammate @___, I think we need to revisit how we think about this project and discuss it in the next general meeting, because we might not be serving our end users’ needs anymore, which has implications for our broader goals. The stakeholder stated in their interview that they want __, which we can still do despite the potential pivot...

# Where to document

So you've told the story about your work - now you need to store the documentation so that it's findable and preserved for everyone. 

**GitHub** is our main tool for storing documentation. If you're a non-developer and struggling to use it, that's normal - GitHub was never meant to be used by non-developers. HfLA teams are required to use it to help track the progress of projects. If it helps, remember that getting used to GitHub now will help better prepare you for your next job in tech, where companies follow similar practices using other project management tools like Asana, Monday, Jira, and Trello.

At the end of the day, GitHub is **merely a tool** to organize documentation. **The quality of your storytelling is more important.**

# How GitHub organizes documentation

Each task that the team does is housed inside an **issue**. It's just a place where you tell the story of the work you did. You can add checklists to them and track how many action items you've completed. All issues that this team has ever created will populate on the [DS issue page](https://github.com/hackforla/design-systems/issues). 

Issues can be **organized and filtered** in many different ways:

### By project board column

Issues can be organized in a **Kanban**-style project board, which just means that the issues appear as cards inside one of the board's columns:
- not started yet
- in progress
- done

Our team uses multiple project boards, since the columns can get cluttered fast. Our [main project board](https://github.com/hackforla/design-systems/projects/1) contains most of our issues, while there is a [separate board for onboarding](https://github.com/hackforla/design-systems/projects/4) and a [separate board for documentation practices](https://github.com/hackforla/design-systems/projects/7). You can access all project boards via the [Projects page](https://github.com/hackforla/design-systems/projects). If using the gray secondary navigation bar, you'll have to click `Projects` and then `Projects` again under `Projects (beta)`.

(As of spring 2022, HfLA's official policy is to have new issue approval, ice box, and backlog as separate to-do columns, and blocked issues under a questions column. Due to DS team behavior and feedback we don't recommend having too many more columns than the 3 that the Kanban method originally intends. Additionally, having just 3 columns for all issues helps Github generate an accurate progress bar.)

### By milestone

Think about the last to-do list you made. You might have written down a broad goal as the main “tier,” with tasks, and maybe mini-steps within those tasks:

- Goal
    - Task
        - Mini-step

In Github, the "goal" is the **milestone**. The “tasks” are the issues. If there are mini-steps, the team puts them in the comments of the issues:

- Milestone
    - Issue
        - Comments

All milestones can be found on the [milestones page](https://github.com/hackforla/design-systems/milestones), which you can get to by clicking `Milestones` from the [DS issues page](https://github.com/hackforla/design-systems/issues).

(As of spring 2022, we don't recommend creating issues for "epics" - please use milestones to group tasks into larger goals.)

### By label 

Labels are colorful tags for issues. Since they can be very eye-catching to the point of distraction in the Kanban view, we try to reserve labels for broad categories.

| Label category | Meaning |
| :- | :- | 
| hourglass emoji `⏳ <# hrs` | how long an issue will take to complete |
| bust silhouette emoji `👤` |  which team or role is responsible for the work |
| puzzle emoji `🧩-` | the product feature that an issue is working on |
| exclamation `!` | high priority issues |
| question mark `?` | issues that need help or review |

You can see a list of all labels on the [labels page](https://github.com/hackforla/design-systems/labels), which you can get to by clicking `Labels` on the [DS issues page](https://github.com/hackforla/design-systems/issues). Just ask first before you create or delete any labels.

# Other documentation platforms 

The other documentation platforms we use are, frankly, more user-friendly for beginners than GitHub is. But in terms of telling the story about your work, these platforms are **secondary** to GitHub's documentation abilities. If your work is located in one of these platforms, just make sure you talk about it in GitHub. 

| Platform | Uses | Warnings |
| - | - | - | 
| **Google Drive** | Collaborating in real-time, essay drafts or docs that are constantly updating. Stores detailed edit history | When sharing, paste the actual file link instead of folder links. When your team has finished a draft, paste the contents somewhere else.<br><br>Folders are slow to load, and difficult to navigate if not nested well. If folders move or get deleted, the links break and a user will not have any context for where to go. |
| **Slack** | Quick updates, emergencies, or confidential topics. | Gets disorganized if there's a hodgepodge of messages and threads. In channels, reply to a message instead sending a new message when possible.<br><br>Messages are automatically deleted after a few months, which is terrible for preservation of knowledge. Important messages to be referenced later need to be copied and pasted somewhere else |
| **Figma** | Referencing specific parts of a design or whiteboard, using comments, page names, group names, and frame names | Slow to load on computers.<br><br>Hard to tell a longer story. Documentation is not findable in an infinite whiteboard and can get messy quickly. |
<!--
| **GitHub** | **Our team's main hub for documentation.**<br><br>GitHub is good at tracking the history and progress of an entire project. You can sort tasks in many different views, which helps team members, managers, and stakeholders see an overview of what's going on. | Steep learning curve |
-->

# Note about Agile/Scrum 

When you move on to other tech companies, you'll encounter the software development frameworks Agile and Scrum. Just know that some terms they use will be slightly different than what GitHub uses:

- There are 4 tiers of tasks, called Initiative, Epic, Story, and Subtask
- All tiers are considered issues

<!-- 
Google Drive is great for drafting word documents with teammates. It stores detailed edit history. It's very easy to use. However, its folders are slow to load, and difficult to navigate if not nested well. Please paste the actual file link instead of folder links - if folders move or get deleted, the links break and a user will not have any context for where to go.

Slack is also great for sending quick updates and announcements. It's also private if you need to talk about something on the down low. However, when there are more messages than thread replies in a channel, the content can get disorganized very quickly. Also, messages are automatically deleted after a few months, which is terrible for preservation of knowledge. If there are important discussions being made in Slack, you'll have to remember to copy them somewhere else - they will be gone and there is no retrieving them.

Figma comments, page names, group names, and frame names can also be used to document. However, Figma is very slow to load on computers. The documentation is not very findable in an infinite whiteboard and can get messy quickly. 

GitHub has the best features for tracking history and progress. You can sort tasks in many different views, which helps team members, managers, and stakeholders see an overview of what's going on. However, its learning curve is steep. The rest of this wiki article is here to help everyone get comfortable with using this powerful tool.
-->
<!-- 
Link any **Google Drive** documents or **Figma** files. As of spring 2022 we're still in the process of determining best practice for our Drive's organization, so don't paste folder links - they will break.

The DS team uses **Slack** to send instant messages, which has the advantage of being more private and user-friendly. But, the messages get difficult to sift through, and they disappear forever. So 
-->




<!-- 

### Glossary 

_This next part is a work in progress. If you've read up to this point as part of your onboarding, you can stop here._

### Product development terms

**[product management](https://www.hotjar.com/blog/product-management)** Product management concerns defining the why, when, and what of a product. A product manager is responsible for setting a product's vision and strategy. A product manager leads cross-functional teams from a product's conception to launch.

**[project management](https://www.pmi.org/about/learn-about-pmi/what-is-project-management)** the practice of initiating, planning, executing, controlling, and closing the work of a team to achieve specific goals and meet specific success criteria at the specified time.

**[software development, development](https://en.wikipedia.org/wiki/Software_development)** the process of conceiving, specifying, designing, programming, documenting, testing, and bug-fixing to create and maintain applications, frameworks, or other software components.

**[quality assurance (QA)](https://www.mindfulqa.com/qa-sdlc)** The process of ensuring software quality. It often includes tasks like functional testing and source code quality and performance testing.

**[product analytics](https://mixpanel.com/topics/what-is-product-analytics)** refers to capturing and analyzing quantitative data through embedded tools that record how users interact with a product.

**[product roadmap](https://www.atlassian.com/agile/product-management/product-roadmaps)** A shared source of truth that outlines the vision, direction, priorities, and progress of a product over time. It is a plan of action that aligns the team around short- and long-term goals for a product and how they will be achieved.

**[launch](https://en.wikipedia.org/wiki/Soft_launch)** A software launch can be staged into a soft launch before its final release. In a soft launch, a small release is made to a limited group of individuals for beta testing.

**[feature](https://www.aha.io/roadmapping/guide/requirements-management/what-are-product-features)** a characteristic of your product that describe its appearance, components, and capabilities. Put another way, it is a slice of business functionality that has a corresponding benefit or set of benefits for that product's end user.

### UX terms
**[user-centered design](https://en.wikipedia.org/wiki/User-centered_design)** a framework of processes (not restricted to interfaces or technologies) in which usability goals, user characteristics, environment, tasks and workflow of a product, service or process are given extensive attention at each stage of the design process.
**user experience (UX)** the internal experience a person has as they interact with a product or service

**[User interface (UI)](https://www.usertesting.com/blog/ui-vs-ux)** is the series of screens, pages, and visual elements, including buttons, icons, typeface, graphics, and images, that enable a person to interact with a product or service.

**[customer research](https://www.interaction-design.org/literature/topics/customer-research)** the process of identifying customer segments, needs, and behaviors. Customer research may be carried out as part of market research, user research, or design research.

**[wireframe](https://theblog.adobe.com/everything-you-need-to-know-about-wireframes-and-prototypes)** a static, low-fidelity representation of different layouts that form a product. Wireframes communicate structure, content, and functionality of a product, feature, or enhancement.

**[usability standards](https://www.usability.gov/what-and-why/accessibility.html)** fall under the broader discipline of user experience and refers to the ease of access and/or use of a product or website. These standards include compliance with ADA standards, which refer to the Americans with Disabilities Act Standards for Accessible Design. These standards state that all electronic and information technology, including websites, must be accessible to people with disabilities.

### Agile/Scrum methodology

**[agile](https://www.atlassian.com/agile)** an iterative approach to project management and software development that helps teams deliver value to their customers faster and with fewer headaches. Instead of betting everything on a "big bang" launch, an agile team delivers work in small, but consumable, increments.

**[scrum](https://en.wikipedia.org/wiki/Scrum_(software_development))** A software development framework that describes a set of meetings, tools, and roles that work in concert to help teams structure and manage their work. Scrum encourages teams to learn through experiences, self-organize while working on a problem, and reflect on their wins and losses to continuously improve.

**kanban** A popular framework used to implement agile software development. Work items are represented visually on a kanban board, allowing team members to see the state of every piece of work at any time.

**[data requirements](https://www.healthit.gov/playbook/pddq-framework/data-operations/data-requirements-definition)** ensure that the data produced and consumed satisfy organizational objectives, are understood by all relevant stakeholders, and meet the needs of the team that create and use the data.

**[acceptance criteria](https://rubygarage.org/blog/clear-acceptance-criteria-and-why-its-important)** a set of predefined requirements that must be met in order to mark a user story complete. Acceptance criteria are also sometimes called the “definition of done.” They determine the scope and requirements that must be executed by developers to consider a user story finished.

**[product backlog](https://www.agilealliance.org/glossary/backlog)** a list of new features, changes to existing features, bug fixes, infrastructure changes, or other activities that a team may deliver to achieve a specific outcome. The product backlog is the single authoritative source for things that a team works on.

**[user story](https://www.atlassian.com/agile/project-management/user-stories)** a tool used in Agile software development to capture a description of a software feature from an end-user perspective. Often expressed as “persona + need + purpose." It describes the type of user, what they want and why and helps to create a simplified description of a requirement. User stories are short, simple descriptions of a feature told from the perspective of the user. Creating user stories helps the team develop a solution that is always centered around the user’s needs and overall experience.

**Epics** are a collection of user stories. Think of the concept of user stories in terms of books or films. A story is one single narrative, while an epic is a set of several related, independent stories. Each story tells a specific chronicle, while an epic gives a high-level view of the overall arc.

**sprint** or **iteration** a short period in which the development team implements and delivers a discrete and potentially shippable application increment (e.g. a working milestone version).

**velocity** The average amount of work a scrum team completes during a sprint. This can be measured in either "story points" or number of issues.


-->