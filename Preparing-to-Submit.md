Forecasts can be submitted once per week, at any time between @START_WEEKDAY@ and @END_WEEKDAY@ (@FINAL_TIME@ GMT).

We rely on GitHub to store and interact with forecasts. To submit a forecast, you will need a free GitHub account. 

Broadly, the steps to submit are:

1. [Fork](https://guides.github.com/activities/forking/) this repository (called `flu-forecast-hub`)
    - Use the `Fork` button at the top right
    - (optional) In case you want to keep your fork synchronized with the main repository, [configure a remote](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork) and [sync](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) your fork
2. Create a new sub-directory for your team. Each team stores their forecasts in a separate folder within the `model-output` folder of this repository.
	Before submitting your first forecast, please create and name your own folder in the format:
    
    **`team-model`**
    
	Where:
    
	* `team` is the team name
	* `model` is the name of your model
	
    Both `team` and `model` must be less than 15 characters and can include only uppercase or lowercase letters, digits, the `_` and the `+` sign. If submitting multiple models, please create a `team-model` folder for each one.

3. Create a [metadata file](Metadata), including information about the team and methods. The metadata file should be placed in the folder [`model-metadata/`] (https://github.com/european-modelling-hubs/flu-forecast-hub/tree/main/model-metadata) and named similarly to the `model-output` sub-directory:
`team-model.yml`
4. Submit forecasts by [creating a pull request](https://guides.github.com/activities/forking/#making-a-pull-request)

It is possible to submit the forecasts in two different ways, depending on personal preferences and technical expertise: the gitHub Web interface and the command line.
The steps above are explained in more detail in the following pages, providing instructions for: 

* [submitting via the website](Submission-via-website)
* [submitting via the command line](Submission-via-command-line)

If you are new to GitHub and pull request, here are some helpful beginner [guides to Github](https://makeapullrequest.com/).

