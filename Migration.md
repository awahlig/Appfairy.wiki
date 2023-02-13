Migration is the process of exporting the files from Webflow and importing them into a React project. It’s meant to be done repeatedly, whenever the changes made in Webflow should be synced with React.

Exporting is done in Webflow by clicking the “<>” button at the top of the editor. This produces a zip file that should be placed in the root of the React project as `webflow.zip`.

The next step is the migration itself. In the root of the project, simply run:

`$ appfairy`

This will process the zip file and create files in `src` and `public` directories.

Changed files are automatically staged for a commit and git status is printed out at the end of migration to show this. Test the result of the migration and commit the changes if you'd like. It’s advisable to keep the migration commits separate from other changes.

`$ git commit -m "Webflow migration"`