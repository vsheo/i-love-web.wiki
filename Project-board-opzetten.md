# Projectboard Customisations

## Setting up the project board
In the repository, go to Projects and click the green + New project button.  
Here, select Team planning, the first option.  
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/77bd2a70-e21b-4ec5-bee1-2cb1d42266ce" />

And I enable Bulk import items, which ensures that issues created in the repository’s Issues tab are automatically added to the project board.
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/f4475714-76c5-4ebf-bb83-74910fdf50d2" />

## Columns
After creating the project board, I find it useful to immediately set up all columns and adjust their descriptions.  
- Epic: A larger feature made up of several related user stories.
- Backlog: User stories, tasks, and bugs that are planned but not yet selected for a sprint.
- Todo: Items selected for the current sprint and ready to be worked on.
- In progress: Work that is currently being actively developed.
- Review: Completed work awaiting review, testing, or approval.
- Done: Work that meets the Definition of Done.

## Issues – Project Board Fields
In each issue, you can find several fields on the right-hand side. These fields are also reflected in the project board.  
<img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/c2e96360-e139-4b6f-964a-59b85a6a5606" />
- Priority: Used to apply the MoSCoW method (Must, Should, Could, Won’t) to indicate the importance of an issue.
- Size: Indicates how complex you think the work is, estimated using Planning Poker with a Fibonacci scale.
- Estimate: The expected time needed to complete the issue (I use hours). The total of all estimates is visible per column.
- Iteration: Used to assign issues to sprints. Filtering by iteration shows all work completed within a specific sprint.  
<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/f8403861-0c7d-4646-bbbb-e6297778b234" />

- start date and target date: Used to set deadlines. Especially useful when reviewing or planning work in the roadmap.

### Customizing These Fields
In the top-right corner, click the three dots and select **Settings**.   
<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/2e52b87a-e42d-4174-8195-2f0a684fc576" />
- status: These represent the columns we created earlier on the project board.
- sub-issues progress: I find this field distracting, so I disable it. **I will show how to do this later.** 
- priority: Here I define my MoSCoW fields, based on sprints, each with a short description  
<img width="800" height="375" alt="image" src="https://github.com/user-attachments/assets/1ec853a2-804d-452f-8a52-4b5c500da3df" />

- size: Here I create values based on the Fibonacci sequence, used for Planning Poker estimates.  
<img width="300" height="500" alt="image" src="https://github.com/user-attachments/assets/8b0baf76-85a0-4eb4-b449-621ed9c74fa4" />

- estimate I only adjust the name by adding `in hours` to make the meaning clearer.
- itteration: Used for sprints. I prefer two-week sprints, so I leave this setting unchanged.
- start date and target date: I also leave these fields as they are.

### Visible Fields
In the project board, you can choose which fields are shown on your issues. By default, it looks like this:  
<img width="500" height="230" alt="image" src="https://github.com/user-attachments/assets/0f80ba91-804a-41bb-b44b-d47126b4a0a0" />

I find this layout unclear, so I customize it via **View → Fields**:
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/3c13a723-f9e5-4c9a-9c94-bb62bbf06e7c" />

The fields I keep visible are:
- Priority
- Size
- Estimate
- Labels
- Parent issue
- Assignees
The order of these fields determines how they appear in the issue view.

### Labels
I mostly do not work with labels and only use a label for bugs.  
To create or modify labels, open an issue from the project board and click the settings icon next to Labels. 
<img width="600" height="160" alt="image" src="https://github.com/user-attachments/assets/834ecaef-f324-4c4a-8dc1-aa57e7d1d69f" />

Then click Edit labels at the bottom to manage them.  
By default, a bug label already exists, so I do not change anything here.

## Charts
When you click `Insights` in the top-right corner of the project board, you can access the charts view.  
<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/7e1f8c9a-0492-43c9-af33-3faa495e7eff" />

Some charts, such as the burn-up chart, are available by default, but you can also create custom charts.  
What’s important when creating charts is that they use the fields we just created and customized, as these fields determine what data can be visualized.












