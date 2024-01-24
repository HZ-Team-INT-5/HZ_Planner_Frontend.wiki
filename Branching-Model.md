## Our choice

Options and their main characteristics:
<br><br>1. Trunk-based – requires near perfect automation, only main branch
<br> 2. Feature branches/GitHub Flow – no dev branch, main->feature; feature->main
<br> 3. Forking strategy – mostly used for opensource projects. Separate projects connect to one
<br> 4. Release branches – different teams : different releases
<br> 5. GitFlow ☑ - hated by many, main is production, dev is dev, features come out of dev, releases come out from dev, hotfixes come out of main, everything merges everywhere.
<br> 6. Environment branching – too complex, everything connects to everything


We use git flow. The team decided that having a branch for every feature would be best for continuous integration.
However, we do not create a branch for every release. When it is time for a release,
the 'development' branch merges with 'main'.

Why we did NOT go for GitHub flow?
-	We did not like the idea of a feature branch merging directly into production (main). We also did not want to postpone pull requests. Once a pull request is created, we wanted it handled as quickly as possible.


## BRANCHING MODEL 1.0
branching model pics here
1.0


## BRANCHING MODEL 2.0
branching model pics here
2.0