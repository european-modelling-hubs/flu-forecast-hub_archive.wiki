New forecast data has to be submitted using pull requests from a forked version of this repository. This will trigger all the validation checks to ensure a successful acquisition of the forecasts.

1. Install [GitHub cli](https://cli.github.com/)

2.  [Fork and clone](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) the `flu-forecast-hub` repository using the  GitHub cli:
	
	*gh repo fork flu-forecast-hub --clone=true*
 

3. Set default repository to use when querying the GitHub API for local clone to `flu-forecast-hub` using:  

	*gh repo set-default flu-forecast-hub*

4. Be sure your local fork is up to date with the original repo
	
	*git checkout main*
	
	*git pull*


5. Switch to a new branch

	*git checkout -b "submit_branch"*

6. Navigate to the `model-output` folder (where all the forecasts are stored) and create and name your own folder in the format `team-model`. This step must be done **only** the first time!

7. Copy your forecasts/changes to the newly created folder in your local cloned repository 

8. Commit your changes via the usual git commands
	
	*git add --all*
	
	*git commit -m "Commit comment"*

9. Submit a [pull request](https://help.github.com/en/enterprise/2.16/user/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork) to the main branch of the REPO_NAME repository. Please use your team name, model name and submission date as the *title* of the PR. 

	*gh pr create --title '<Pull request title>' --body '<Pull request body>'"*
  	

10. Wait for validation and merge

*For subsequent submissions repeat from point 4.*

Validation scripts are available [here](@LINK_TO_VALIDATIONSCRIPT@) to check your submission format before issuing the pull request. 

