The code is committed to the branch - https://github.com/NSSAC/CINES/tree/master-beta

Branch name - master-beta

The build is deployed on ptest at https://ptest.net.science/home

The build contains the following:

**Version Dropdown**

       	Version dropdown would be shown, when user selects any method.
       	It would display on the top right corner of the form page.
       	Dropdown would allow users to change the version of the selected form.
       	Once version is changed 
               •	all the existing fields would be auto filled.
               •	If any new field exists for the selected version that would be shown as blank.

**Git ID 331 - Custom Initial States Properties**

       	User would be able to view the custom seeding properties, based on the input graph that is selected.
       	Please find a following sheet that is mentioned in the git ticket also for the custom properties which are applicable to the directed and undirected graphs at https://docs.google.com/spreadsheets/d/1AVpNhVD43qVs93XmSBAGOt1nEiNgpQ3GirY9tEAxIXI/edit#gid=0

**Git ID 332 - Bug in Metadata viewers**

       	User would be able to view the metadata of the selected file, on click of metadata tab displayed in right pane
                Note – Metadata tab would not be crashed on click of it.
       	User would be able to view “population+text” and “population_network+text” type of metadata for any of the file selected.

**Git ID 333 - not able to access directories in file service to specify a graph in the csonnet task when using ptest.net.science**

       	When user clicks on SELECT FILE button and navigates to  Select File pop-up, user would be able to view the list of files.
                Note – Earlier on Select File, files tab not loading.

**Git ID 337 - Constant requests for job definitions**

       	For “snap_GenRndGnm” only limited API’s would be called when user selects this snap method.

**Note:**

       For CSONnet form, removed the “min” attribute as required.
       Asterisk would not be shown for the min attribute field.

**Known behavior:**

       For static forms – The values of the attributes would not get retained until the user does not select the input file.

**Known issues:** 

       Sequencing of versions in version Dropdown. Versions contain “-“ in them, and it’s getting difficult to sequence properly, we would again revisit this once you remove the developments version that contains the "-".

