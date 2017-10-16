## Background
DesignOps stories start life in the DesignOps backlog, but they are **moved** to Digital Service (DS) Team backlogs during the [**DesignOps Story Auction (DOSA)**](https://github.com/ca-cwds/research-design/wiki/DesignOps-Story-Auction-(DOSA)). This means in order to see all the DesignOps stories, you need to look across each of the DS team backlogs.

## Workspaces allow you to view stories across multiple Pivotal Trackers
In order to see the DesignOps stories that live in the various DS team backlogs, a **workspace** can be set up in Pivotal Tracker. Workspaces are essentially a view of multiple Pivotal Tracker projects, with searching that spans the projects in the workspace.

## Create Workspace
1. From an existing project, click on the title at the top-left to display menu of projects. At upper-right of the menu, click "Create Workspace"
2. From the dashboard, click on the Workspaces tab, and click on "Create Workspace" at upper-right.
3. Enter the name you want and click "Create"

## Add Projects You Want
1. On the left side of the workspace, click "Add Projects"
2. Click on "Choose Project to Add" and select a project you want in your workspace (Repeat for all projects you need)
3. Current projects needed:
  - [**intake_dev**](https://www.pivotaltracker.com/n/projects/1655887)
  - [**CALS_dev**](https://www.pivotaltracker.com/n/projects/1662141)
  - [**Case Management**](https://www.pivotaltracker.com/n/projects/1787975)
  - [**Case Management_Design**](https://www.pivotaltracker.com/n/projects/1943385)
  - [**Case Management_Dev**](https://www.pivotaltracker.com/n/projects/2025809)
  - [**Intake_Product**](https://www.pivotaltracker.com/n/projects/1995543)
  - [**Technology Platform.1**](https://www.pivotaltracker.com/n/projects/1619261)
  - [**HOTLINE**](https://www.pivotaltracker.com/n/projects/2034803)
  - [**Web**](https://www.pivotaltracker.com/n/projects/1577353)
  - [**Design-ops**](https://www.pivotaltracker.com/n/projects/1963189)
4. Reorder as needed. The order will dictate the order for search results, so having Design-ops at the bottom will keep the long list of icebox stories at the bottom.

## View DesignOps Stories
1. DesignOps stories are labelled with one of the following:
  - **design-ops** (general)
  - **design-ops design** (design)
  - **design-ops dev** (development)
2. Use the search bar at the top-right of Pivotal Tracker to search against all projects. 
3. For DesignOps stories, include the following in search: "**label:design-ops**\*" (Will find all design-ops stories). You can limit to design or development by using "**label:design-ops design**" or "**label:design-ops dev**"

## Saving a search
1. To save a search, you can click on the vertical ellipsis at the upper-right of the search results list and select "Pin search"
2. Pinned searches are refreshed each time the page is loaded, or you can click on the refresh (circle with arrow) icon at the upper-right of the search results. **NOTE:** This differs from project panels, which are dynamically refreshed.

## Setting up a view of major states for DesignOps stories (unscheduled, started, finished, delivered, accepted)
1. Search for "**state:unscheduled AND label:design-ops**\*", then Pin the search
2. Search for "**state:unstarted AND label:design-ops**\*", then Pin the search
3. Search for "**state:started AND label:design-ops**\*", then Pin the search
4. Search for "**state:finished AND label:design-ops**\*", then Pin the search
5. Search for "**state:delivered AND label:design-ops**\*", then Pin the search
6. Search for "**state:accepted AND label:design-ops**\*", then Pin the search
7. Reorder the panels by clicking the title bar of the search results panel and drag it left or right

