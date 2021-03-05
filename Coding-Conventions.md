# Activity IDs
## Experiment Lists
1. **Subscribed Experiments**: x = SubscribedExperiments; y = subscribed_experiments
1. **Your Experiments** (in place of "Created Experiments" as in the Story-Board): x = YourExperiments; y = your_experiments
1. **Search for Experiments**: x = SearchExperiments; y = search_experiments
### Activity File Names (to set content view)
* File name: y_activity
### List Views
* List view ID: xList
### Text Views
* Header ID: xHeader
### Buttons
* (New Experiment/Browse Experiment) Button ID: xButton
## Experiment Content
### Content File Name
* experiment_content
### Text Views
* Experiment name ID: ExperimentName
* Experiment date ID: ExperimentDate
* Experiment type ID: ExperimentType
* Experiment owner ID: ExperimentOwner
* Experiment state ID: ExperimentState
## Trial Lists
1. **Your Trials** (in place of "Add Trial Page" as in the Story-Board): x = YourTrials; y = your_trials
1. **Experiment Trials** (in place of "Added Trials" as in the Story-Board): x = ExperimentTrials; y = experiment_trials
### Activity File Names
* File name: y_activity
### List Views
* List view ID: xList
### Text Views
* Header ID: xHeader
### Buttons
* (New Trial) Button ID: xButton
## Trial Content
### Content File Name
* trial_content
### Text Views
* Experiment name (that trial was done for) ID: ForExperiment
* Trial date ID: TrialDate
* Name of user who executed trial ID: TrialOwner
<br/><br/>**Perhaps we need separate content layouts for trials of a user (shows experiment name because the user is implicit) and trials of an experiment (shows user name because the experiment is implicit)?** 


