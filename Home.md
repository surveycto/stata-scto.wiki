# General troubleshooting

## sctoapi

1. Always make sure you are running the latest version of the command. To confirm, run `ado update` in Stata.
1. Type `help sctoapi` in Stata and confirm that no parameter is missing from your command. Here, you can go to section _Examples_ for specific examples of commands.
1. Make sure all parameters were entered correctly:
   * **server()** - ensure that the name of your server is correct and without typos.
   * **user()** and **password()** - double check your [SurveyCTO credentials](https://docs.surveycto.com/04-monitoring-and-management/01-the-basics/01.managing-users.html):
     1. The credentials you’re using should be from a user with permission "Can download data" (permissions are configured to [user roles](https://docs.surveycto.com/04-monitoring-and-management/01-the-basics/00b.managing-user-roles.html)).
     1. From previous experience, passwords with special characters may cause issues with the command. If needed, remove any special characters from your password and try again.
   * **date()** - If you’re passing 0 in this parameter, ensure that you’re taking into account our [API rate limits](https://support.surveycto.com/hc/en-us/articles/360033156894-REST-API-documentation). Otherwise, if you’re passing a specific date, ensure that:
     1. It is a valid date value. You can type `help sctoapi` to learn more about all valid formats, but a [unix timestamp](https://www.unixtimestamp.com/) is probably the most common one.
     1. You have completed submissions from after that date (exclusive).
   * **output()** - Ensure that your folder path exists and it’s valid. If you’re having trouble, try to run the same command with a different, shorter output folder (e.g. "C:\Users\user\Desktop") to see if the outcome changes.
* Confirm that your [Stata limits](https://www.stata.com/products/which-stata-is-right-for-me/) are enough to accommodate the dataset you are trying to download. If possible, export your data via the _Export_ tab / [SurveyCTO Desktop](https://docs.surveycto.com/05-exporting-and-publishing-data/02-exporting-data-with-surveycto-desktop/01.using-desktop.html), to understand the structure and size of your data.
* The sctoapi command first generates and saves a JSON file in your output folder. From there, it saves the dataset in CSV format. Always search for JSON files in your output folder for clues. If there was any API request error, it will probably be saved inside the JSON file.

If you are still having troubles after following these steps, and if you’re a trial or paid SurveyCTO user, [start a support ticket](https://support.surveycto.com/hc/en-us/articles/360024679834) to get help and share all the troubleshooting steps you followed, as well as Stata logs and relevant JSON files.
***
