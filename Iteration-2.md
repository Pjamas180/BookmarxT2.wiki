# Iteration 2
In the second iteration, the application runs on the client-side using AJAX API calls to populate the HTML template. Below is a list of the updates we made to the application.

## Updates
* Create, Read, Update, Delete converted to run on client-side (AJAX + API)
* NodeJS routes now support PUT and DELETE requests to API
* Additional server-side validation
* Removed Folders because tags were implemented

## New Features
* Import/Export bookmarks into CSV comma-delimited file
* Forgot/Update Password function in "Settings"
* Email validation

## Bug Fixes
* Favorite/star not updating/displaying properly on main page
* Database was storing DATE instead of DATETIME, causing sorting by date to fail
* Markup issues