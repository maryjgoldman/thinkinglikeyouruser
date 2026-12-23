---
description: The steps below lead you through your first UX project.
---

# Your first project

It is worth noting that it can be helpful to get feedback before you begin. A great way to get feedback from other UX folks at any and all parts of this process is to [join online professional communities](support-yourself.md#join-online-professional-communities), especially when you are starting out.

## 1. Pick your project

Pick a project that is small in scope, where your proposed changes will be an obvious win. Don't pick the main function of the tool, since this is where you are likely to get the most push-back. Don't pick the front page unless what you are proposing is an obvious fix (see [Basic visual design and design systems](evaluating-your-tool.md#basic-visual-design-and-design-systems)).&#x20;

Ideally you want to pick a project where there is a metric you can measure to show the impact of your change (e.g. the number of users completing a certain analysis). It is possible that the change you're proposing is too small to have a measurable impact or your tool is not yet public, but it's still good to think about this.

You may find that your first project is actually one that you were already going to do, but you are now going to approach it from a thinking like your user mindset.

## 2. Prepare your project

Go through the rest of this page and outline your steps. Hopefully you picked a project small enough that you won't need to ask for permission, but you may still have to. Think about how you will do this and [pitch your idea](bringing-ux-to-your-organization.md#advocating-for-ux).

Lastly, ensure you have a way to [measure metrics](researching-your-users/researching-your-users-without-talking-to-them.md#usage-metrics) on your tool if you don't already have them so that you can show the impact of your work.&#x20;

## 3. [Think like your user](thinking-like-your-user.md)

No matter your project, always start with a [value proposition statement](thinking-like-your-user.md#value-proposition-statement) for the whole tool. Then think like your user by [writing about your user](thinking-like-your-user.md#write-about-your-user) or [creating personas/archetypes](thinking-like-your-user.md#create-personas-archetypes). For subsequent projects you can reference or refine these materials to center yourself rather than create them.&#x20;

## 4. [Evaluate your tool](evaluating-your-tool.md) or [research your users](researching-your-users/)

Pick one thing to try from the list below. Not sure where to start? Try a [heuristic evaluation](evaluating-your-tool.md#heuristic-evaluation).

**Evaluate your tool**

* [Content overview](evaluating-your-tool.md#content-overview): map out where text and documentation appear in your interface to find repeated or confusing information.
* [Heuristic evaluation](evaluating-your-tool.md#heuristic-evaluation) **(good place to start)**: check your tool against a list of design best practices.
* [Competitive analysis](evaluating-your-tool.md#competitive-analysis): look at similar tools to see what works well and what users expect.
* [Basic visual design and design systems](evaluating-your-tool.md#basic-visual-design-and-design-systems): fix simple visual problems and make colors, fonts, and layout consistent.

**Research your users without talking to them**

* [Usage metrics](researching-your-users/researching-your-users-without-talking-to-them.md#usage-metrics): see what users do in your tool and look for places where they stop, leave, or do something unexpected.
* [Support ticket systems](researching-your-users/researching-your-users-without-talking-to-them.md#support-ticket-systems): read your GitHub or Jira tickets to understand what users are trying to do.
* [Public forums, mailing lists, and tool-specific forums](researching-your-users/researching-your-users-without-talking-to-them.md#public-forums-mailing-lists-and-tool-specific-forums): read questions your users ask online.
* [Surveys](researching-your-users/researching-your-users-without-talking-to-them.md#surveys): typically useful only when you already know the likely answers and many users will reply.

**Research your users by talking to them**

* [Talk to folks in the hall and collaborators](researching-your-users/researching-your-users-by-talking-to-them.md#talk-to-folks-in-the-hall-and-collaborators): start with people near you who are close to your target user.
* [User-facing conferences and poster sessions](researching-your-users/researching-your-users-by-talking-to-them.md#user-facing-conferences-and-poster-sessions): ask people about their research and the tools they use.
* [Meet with users](researching-your-users/researching-your-users-by-talking-to-them.md#meet-with-users): ask a few questions or watch someone use your tool. Even 20 minutes with one person helps.

When you're done, see [Analyzing your research](researching-your-users/#analyzing-your-research) to record what you learned and decide what to do with it.

## 5. [Plan your interface](planning-your-interface.md)

Keeping in mind what you learned in step 4, plan your interface. Depending on the size of your change, you might skip this, but it is still good to consider. Perhaps a fix that seems obvious to you actually has more than one way that it could be done?

## 6. Implement your plan

Now build what you planned. It's normal for the plan to change once you start coding. Write down what you changed and why, and check that your metrics are working. You'll need both for your follow-up.

## 7. Follow up

[Make a mini case study](bringing-ux-to-your-organization.md#mini-case-studies) to document what you did and any outcomes. Consider whether there is a conference, lab meeting, lunch series, or grant report where you can present your work.

## Example first projects

### Front page redesign

**Starting point:** I started working on a new tool where the home page was a block of text without a "call to action," a clear button or link that shows users where to start. The data input section, which is where the user would begin to use the tool, was halfway down the screen.&#x20;

**What I did:** I used [basic visual design and design systems](evaluating-your-tool.md#basic-visual-design-and-design-systems). I focused on rearranging what was already on the screen, with almost no new text or buttons. I moved the data input section higher on the page and added a heading to draw attention to it. I also added headings to divide the page into sections and show which parts were most important. There was a lot more that I could have proposed, but I kept the refinements simple and easy to understand.

**How I shared it:** I did not ask permission and planned the new interface quickly. I presented it to the group as a single image as part of a larger meeting. Later the team decided to implement it as is.

**Outcome:** I didn't have metrics set up when I did this project, but metrics you could imagine measuring are a) how many users who go to the front page upload data, especially for new users, or b) how long is it between users arriving and uploading data.

**What I learned:** Something is better than nothing. A small, simple change was easy for the team to accept.

### Adding dedicated documentation and better error handling before publishing a new tool

**Starting point:** A graduate student developed a new tool and asked for feedback from me before they published.&#x20;

**What I did:** I did a [heuristic evaluation](evaluating-your-tool.md#heuristic-evaluation). I started with thinking more about the user of the tool and what they would be looking for in the tool. I then spent an hour doing a heuristic analysis of the tool. It turns out the tool didn't have documentation besides a few tips embedded in the interface itself. The tool also lacked error handling beyond the basics.

**How I shared it:** I presented the report from the heuristic analysis to the graduate student. They spoke about my report to their PI, and the PI ended up doing a heuristic evaluation for another tool.

**Outcome:** The graduate student took the feedback, made a few changes, and published. There were no metrics since the tool was not yet published.

**What I learned:** A short review can make a big difference, and it can sometimes spread. The PI started doing reviews on their own.

### Redundant documentation&#x20;

**Starting point:** I was working on a tool where documentation was embedded in the tool across several different pages and was pulled into the tool interface depending on the type of data being viewed. Unfortunately, much of the documentation was redundant, a state that had been reached because of confusion about when it was pulled into the interface.

**What I did:** I did a [content overview](evaluating-your-tool.md#content-overview) on just the documentation that was being pulled for different types of data. I didn't spend as much time thinking like the user for this project, since it was so obviously confusing to the user.

**How I shared it:** Before I started, I shared the idea with my team as a way to make it easier for developers and content managers to keep track of documentation, reducing work for our team.

**Outcome:** Reduced documentation redundancy. No metrics were measured.

**What I learned:** Pitching the project as a way to save my team time made it easy to get support.
