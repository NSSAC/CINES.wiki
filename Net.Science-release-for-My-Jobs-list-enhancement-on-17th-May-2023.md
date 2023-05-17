The code is committed to the branch - https://github.com/NSSAC/CINES/tree/master-beta

Branch name - master-beta

The build is deployed on ptest at https://ptest.net.science/home

Tagged URL:
 
**The build contains the following:**
 
**My Jobs list enhancement**

       •	The toggle button named "Tree View" would shown on My Jobs page. 
       •	Tree View toggle would be enabled by default.
       •	When the Tree View is enabled, 
              1.	The arrow would be shown for the jobs that contains child jobs.
              2.	User would be able to expand/collapse the job by clicking on the arrow button.
                    Note - By default job would be collapsed.
              3.	On a click of an arrow, the user would be able to expand the job and would be able to view the child jobs.
              4.	User would be able to expand multiple jobs and previously expanded jobs would not be collapsed when the user expand other jobs on same page.


**Note:**

      1.	Job list enhancement feature tested for the jobs that are executed from EXCEADS.
      2.	The arrow would be displayed for those jobs which ran after the “has_children” property gets added, The user would not be able to expand old jobs.


**Known Issue:**

      1.	iPad_The header layout of the my job definition page is not shown throughout from left to right, it’s getting cuts.
      2.	When the user collapses any job, the application scrolls up automatically. Sahil is working on this fix and we will deploy one build by tomorrow with this fix.
