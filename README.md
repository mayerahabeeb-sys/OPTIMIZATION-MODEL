# OPTIMIZATION-MODEL

"COMPANY": CODTECH IT SOLUTIONS

"NAME": MAYERA HABEEB

"INTERN ID": CITS262

"DOMAIN": DATA SCIENCE

"DURATION": 4 WEEKS

"MENTOR": NEELA SANTHOSH

#"TASK-DESCRIPTION"

This task involved solving a real-world business problem using mathematical optimization techniques. Specifically, the problem was a worker-task assignment problem where the goal was to assign three workers to three tasks in a way that minimizes the total cost to the company. This type of problem is extremely common in operations research and business management.

Tools and Libraries Used

The project used Python as the primary language. PuLP was the core optimization library used to define the linear programming problem, set the objective function, add constraints, and solve the model using the built-in CBC (Coin-or Branch and Cut) solver. Pandas was used for displaying the cost matrix. Matplotlib and NumPy were used to generate visualizations. The entire project was built and run inside a Jupyter Notebook (optimization.ipynb).

Platform

The project was developed on a Windows machine using Jupyter Notebook, accessed via a browser at localhost:8888. This allowed the problem setup, solution, and visualizations to all be presented interactively in a single notebook.

Problem Setup

Three workers — Alice, Bob, and Charlie — each have different costs for completing three tasks — Task A, Task B, and Task C. Each worker must be assigned to exactly one task, and each task must be completed by exactly one worker. The objective is to find the assignment that minimizes the total cost.

Solution

PuLP was used to define binary decision variables (1 if a worker is assigned to a task, 0 if not), set the objective function to minimize total cost, and apply constraints ensuring each worker does exactly one task and each task is done by exactly one worker. The optimal solution found was Alice → Task C ($75), Bob → Task A ($35), and Charlie → Task B ($95), giving a total minimum cost of $205 compared to a worst-case cost of $300 — a saving of $95 and an efficiency gain of 31.7%.

Visualizations

Two visualizations were produced — a color-coded heatmap showing the full cost matrix for all worker-task combinations, and a bar chart highlighting the optimal assignments and their individual costs.

Application and Real-World Relevance

Linear programming and optimization techniques are used across logistics, supply chain management, scheduling, finance, and resource allocation. Companies like Amazon, FedEx, and airlines use similar techniques daily to minimize costs and maximize efficiency at massive scale.

#OUTPUT

<img width="700" height="400" alt="Image" src="https://github.com/user-attachments/assets/8f6be5c9-0c45-46f8-86db-b15bd6266f45" />

<img width="700" height="400" alt="Image" src="https://github.com/user-attachments/assets/d90ec165-ca96-4bf7-a90d-837e54aa3bab" />
