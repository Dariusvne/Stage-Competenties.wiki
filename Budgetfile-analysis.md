# Budget Files

## Context

This page provides documentation related to the budget file for the Ibis MKI project. Once you have reviewed this information, you should have a better grasp of this crucial aspect of the project. We assume that you have already ran the application and uploaded a budget; you can locate these budgets within the repository. It is advisable to keep the source code accessible for reference as you go through this documentation.


## Functionality components

These are all the Blazor components used. These components shows minimal logic when you look at them, since all the logic is located within the ViewModels:

- `BudgetFile`: This marks the beginning, serving as the point where file selection is handled and project information is displayed. Once a file is chosen, it undergoes transformation into valuable data through the viewmodel factory.

- `SelectBudgetFile`: The user selects a file, and following that, the file is referred back to the budget file.

- `BudgetFileProjectInfo`: Shows the project info above the budget.

- `BudgetFileGrid`: The grid serves as the framework for presenting the budget, as it contains both rows and columns and is responsible for generating the layout to display them.

- `BudgetFileHierarchyColumn`: This Blazor page controls the expansion and collapse of rows, and this functionality will become more apparent once you run the application and give it a try.

- `BudgetFileColumn`: Displays all the columns that are selected.

- `ColumnSelectionDialog`: This menu oversees the visibility of columns within the budget, allowing the user to customize their display by dragging and dropping the desired columns.

-----------------------------------------------------------------------------------
## Component tree

The directory's structure may appear somewhat confusing, but you can view the component tree here for clarification.

* `BudgetFile`
	*  `SelectBudgetFile`
	*  `BudgetFileProjectInfo`
	*  `BudgetFileGrid`
		*  `BudgetFileHierarchyColumn`
		*  `BudgetFileColumn`
		*  `ColumnSelectionDialog`

As you might notice after looking at the hierarchy, the structure is actually quite logical

-----------------------------------------------------------------------------------

## Architecture

In this chapter, we will demonstrate how each component interacts with one another, providing you with a more comprehensive understanding of the connections. To achieve this, we will present a class, activity, and system context diagrams. This project is made using the [MVVM](https://learn.microsoft.com/nl-nl/dotnet/architecture/maui/mvvm) Design pattern, which enables us to structure the code in a way that separates the view, logic, and models. If you wish to delve deeper into the utilization of MVVM within this project, please refer to [ADR-007](https://github.com/Brink-Software/Ibis.MKI/wiki/%5BADR-007%5D-MVVM-Design-Pattern-in-the-ProductCard-Epic)

### Context Diagram

We are presenting a Context diagram, as it offers a high-level overview of our system. This diagram provides a common understanding of the system's structure, allowing us to get into some detail later. It is important to note that this diagram is not a direct one-to-one representation of the actual code; its purpose is to provide a superficial yet comprehensive illustration of how the system operates.

![context diagram (3)](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/c415a7b8-d346-4e7d-b550-3eadf1398cab)

_Image 1: Context Diagram_

-------------------------------------

### Activity Diagram

The activity diagram serves as a visual representation used to display the system's design. It effectively illustrates how various components within the system collaborate. This diagram primarily emphasizes on showcasing the system's flow, maintaining a high level of abstraction. When examining the diagram, you will notice the presence of the MVVM pattern. It is essential to remember that this activity diagram does not depict the Models (as models do not have activity); the Models are employed by the ViewModels.

![Activity diagram](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/dbf98705-a1f8-43bf-97a2-a47dfb0a9257)

_Image 2: Activity Diagram_

---------------------------------------------------

### Class diagram 
Now, we are delving deeper into the implementation, and for this purpose, we are utilizing a class diagram. This diagram illustrates the connections between different parts of the system in the code. However, it is important to note that it does not represent specific implementation details. Instead, it employs boxes to identify the various components of the system, giving you a structured overview of the code organization.

![mki_budgetfile_mvvm drawio (2)](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/b2973bb8-9b2a-41d9-b1ff-bc7dd8ae4102)

_Image 3: Entire Class Diagram_

Initially, the class diagram might appear large, but there is no need for concern; it is actually quite straightforward. We will provide detailed explanations for each component, breaking down the complexity to ensure clear comprehension.

![ClassdiagramBudgetfileTop](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/1a551f95-886a-4f8b-bdf9-598e72c6f577)

_Image 4: Top part of the Class Diagram_

Image 4 showcases the upper section of the diagram, which handles the task of reading an XML file. It is worth noting that a deep understanding of this process is not crucial, as abstraction handles the underlying details. You do not necessarily need to understand how reading of a file works; the important takeaway is that it can be done within the system.


The bottom part is more important; this shows how the rows, columns, and cells are structured.

![ClassdiagramBudgetfileBot](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/c93ef147-78e5-408e-9d41-da9786c03877)


_Image 5: Bottom part of the Class Diagram_

#### Explanation

The process for displaying a budget (image 5) can be summarized as follows:

1. The BudgetFileViewModel manages both the rows and columns of the budget.
2. Each row is equipped with a dictionary that holds all the individual cells.
3. These rows are then provided to the MudGrid component.
4. Within the MudGrid, all the BudgetFileColumns are generated, and these columns include a template for the cells.

It is important to note that there are two distinct types of values that a cell can contain, as shown in the lower part of Image 5:

- Text values
- Decimal values

These value types are implemented through a shared interface, allowing for potential future expansions.

## Conclusion

After reading this you have a better understanding of the structure regarding this component, If certain aspects are still unclear, consider examining the code alongside this document. You can also insert breakpoints in the code, which can help you understand the finder details better.





