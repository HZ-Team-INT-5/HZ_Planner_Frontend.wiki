## Our choice

Workflow options and their main characteristics:
1. **Trunk-based:** Requires near perfect automation, only main branch, usually best for single-developer projects.
2. **Feature branches/GitHub Flow:** No dev branch, feature branches derive directly from main. main -> feature; feature -> main.
3. **Forking strategy:** Mostly used for open-source projects. Separate projects connect to one.
4. **Release branches:** Different teams - different releases. Lots of waiting on others to finish what they're developing.
5. **GitFlow:** Hated by many, main is production, dev is dev, features come out of dev, releases come out from dev, hotfixes come out of main, everything merges everywhere. ☑
6. **Environment branching:** Too complex, everything connects to everything.


<br>

We use _**GitFlow**_. The team decided that having a branch for every feature would be best for continuous integration.
However, we do not create a branch for every release. When it is time for a release, the _'development'_ branch merges with _'main'_.

**_Why we did NOT go for GitHub flow?_**
-	We did not like the idea of a feature branch merging directly into production (main). We also did not want to postpone pull requests. Once a pull request is created, we wanted it handled as quickly as possible.


## Branching Model 1.0
branching model pics here
1.0
![image](https://github.com/HZ-Team-INT-5/HZ_Planner_Frontend/assets/112828503/b44a71d5-1e3c-4824-a973-e9f540268062)


## Branching Model 2.0
branching model pics here
2.0

![image](https://github.com/HZ-Team-INT-5/HZ_Planner_Frontend/assets/112828503/f4867b90-9ca7-4e7b-b880-37b4f44447ac)
