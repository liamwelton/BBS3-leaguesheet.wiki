# Prerequisites
In order to use the **Blood Bowl League Sheet**, you will need:
* A copy of the [Blood Bowl Season 3 Rulebook](https://www.warhammer.com/en-GB/blood-bowl-lp) (the rules are not contained within the sheet itself)
* A [Google Account](https://accounts.google.com/) with access to GDrive

# Copying the spreadsheet
Open the master sheet found here: [[https://docs.google.com/spreadsheets/d/1SHg-AitDvNCmJBRhhUl1nZzddzzlgFo2rdai5c6NngI/edit?usp=sharing]].

Next, go to *File > Make a copy*. You will be prompted to confirm where you want to copy the sheet to, as well as confirming that you are happy to copy across the associated Form and Scripts. Choose a copy location and confirm.

![Screenshot of the copy document confirmation](https://github.com/liamwelton/BBS3-leaguesheet/blob/main/Images/Setup/setup-step1.png?raw=true)

## Making your sheet accessible to others

In order to allow others to add teams and edit teams on your sheet, you need to update the sharing settings. 

Click the _Share_ button at the top-right of the spreadsheet. You can now either add specific people to the sheet, or just open the sheet to _General access_. In order to use the sheet, people will need _Editor_ access.

![Setting General Access to anyone with the link will allow anyone to edit the sheet](https://github.com/liamwelton/BBS3-leaguesheet/blob/main/Images/Setup/setup-step2.png?raw=true)

From this point onwards you are able to start using the sheet by using the _Share > Copy Link_ option at the top of the sheet.

# Setting up the form

Adding new players & their teams to the league can be a slightly fiddly process. To make this easier, a separate form is available to allow players to submit new teams. **This is an optional step, but highly recommended.**

In order to get this working, you need to add some code to your sheet, then enable a Trigger each time the form is submitted. 

First, go to Extensions > App Script. 

Next, open the Triggers section from the side panel. 

![Screenshot of the Sidebar in the App Script interface](https://github.com/liamwelton/BBS3-leaguesheet/blob/main/Images/Setup/setup-step3.png?raw=true)

At the bottom right of the page, click the _Add Trigger_ button.

The dialogue will ask you which function you wish to use. Select 'SubmitForm' and set the event type to 'On form submit'. You can set up notifications about errors to be as frequent as you like. A copy of the script you are executing [can be found here](https://github.com/liamwelton/BBS3-leaguesheet/blob/main/Code/Code.gs).

![Screenshot of the Add Trigger dialogue](https://github.com/liamwelton/BBS3-leaguesheet/blob/main/Images/Setup/setup-step4.png?raw=true)

Once you hit save, you need to authorize the script. Because this is an unverified script and it is using an Installable Event (onFormSubmit), you will need to manually authorise it by going to 1) Show Advanced, then 2) Go to Blood Bowl League Sheet(unsafe). Note: you may need to disable your pop-up blocker for this authorisation screen to appear.

![Authorisation screen](https://github.com/liamwelton/BBS3-leaguesheet/blob/main/Images/Setup/setup-step5.png?raw=true)

This will now enable people to submit new teams to your sheet using the form and automatically add their teams/rosters to the sheet. You can get a link to the form to share with people by going to _Tools > Manage Form > Go to live form_.