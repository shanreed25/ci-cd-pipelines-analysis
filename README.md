# CI/CD Pipelines Analysis

**The “Why”: In your own words, what is the single most important business reason for a software team to adopt a CI/CD pipeline? Move beyond technical jargon and focus on the impact on the team and the product.**
> The single most important business reason for a software team to adopt a CI/CD pipeline is that it allows teams to deploy small improved features to users quickly. This reduces mistakes and makes learning what customers actually want faster.


**The “How”: Describe the difference between Continuous Integration and Continuous Deployment. At what point in the process does one end and the other begin?**

> With continuous integration the goal is to make sure the work that each developer does works with the work of all other developers. With continuous deployment the goal is to get every change that passes into the production code with out somone having to do it manually. Somone pushes code, opens a pull request. The pull request will either pass or fail. This stops or approves any changes before it gets merged into the main code. Once the change is merged into main then it is deployed. 


**Tool Comparison: Based on the article, which CI/CD tool (GitHub Actions, GitLab CI, or Jenkins) would you recommend for a small, budget-conscious startup that already uses GitHub for its code? Justify your choice with at least two specific reasons from the article.**

> GitHub Actions would be my recommendation because the cost is low to start, the code is already on GitHub so there is no new platform to learn are any code migration needed and GitHub Actions has built-in security.

**Flexibility vs. Simplicity: The article describes Jenkins as highly flexible and customizable, while GitHub Actions is praised for its simplicity and integration. Describe a scenario where the flexibility of Jenkins would be a significant advantage over GitHub Actions, even with the higher maintenance cost.**

> The flexibility of Jenkins would be a significant advantage over GitHub Actions for a company that runs its own servers on-site and has years of older, unusual build processes. The article talks about this kind of team as legacy on-premises teams with existing DevOps staff. Jenkins works the same no matter where the code lives, to use GitHub Actions the would need to be moved.

**Personal Connection: Think about a project you have worked on (personal, academic, or professional). Describe one specific, manual step in your development or deployment process that could have been automated and improved by a CI/CD pipeline.**

> One common manual step that I do is deploying the app by hand after merging code. With CI/CD the same steps can go into a workflow file that runs automatically every time code is merged to main, so that every deploy follows the same steps, the builds are clean and consistent, you can have small frequent releases with built in history,
