![Slack Router Diagram](https://i.imgur.com/A6Nkp57.png)

As part of my contribution for this project, I have done the initial setup needed to make the Slackbot router work. The above diagram shows the current workflow of the application. I have created a Slack app that will take in Slack commands and connected it to a serverless app which uses Amazon API Gateway and AWS Lambda to request the data needed from the appropriate API. The logic of each command is housed within its own Lambda that has a corresponding route defined in the API Gateway which triggers it.

This has been deployed with three sample Slack commands currently working:
* `/tm-good-first-issue` - returns open issues in the Tasking Manager GitHub repo with the ‘Difficulty: Easy’ label
* `/tm-stats (project ID)` - returns stats about the specified HOT project on Tasking Manager
* `/tm-health` - returns the current status of the Tasking Manager

I will continue to work on this project even after the contribution phase is over to add more Slack commands.

This wiki will be updated as more work is done to reflect the current status of the project. The next command I will be working on is `/tm-changeset` which will use the OSMCha API to show suspicious changeset summary for HOT Projects on Tasking Manager. I will be implementing an automated process similar to the manual steps described in [this article](https://labs.mapbox.com/mapping/validating-osm/#finding-suspicious-map-edits-using-osmcha).

To see this project in action, check out the **Setup and Demo** page in this wiki which has instructions on how to install the application locally or to join a workspace that already has a Slack App with the implemented Slack Commands.
