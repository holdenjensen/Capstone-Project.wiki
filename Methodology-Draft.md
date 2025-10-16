# **Methodology Draft**
**Draft of Methods and Experiments**

**Experimental Environment:**

This project will be done on a Windows or Linux computer using the Firefox browser. I’ll document the exact version later. A test folder will be set up to store and review browser profile data like cookies and cache files.

**Accounts and Dataset:**

To create realistic browsing data, I’ll make a few test profiles and visit a mix of websites that generate common browser artifacts, such as logins or shopping pages. Only controlled test sessions will be used—no real user data.

**Pretest:**

Before starting, I’ll clear all old browser data to make sure the results only come from new activity. I’ll confirm that new browsing sessions actually create cookie and cache files where expected.

**Treatment:**

After that, I’ll perform a short series of browsing actions to create new artifacts. Then I’ll run a small script that extracts and organizes the data into a MySQL database. From there, I’ll use SQL queries to check timestamps and see how the information lines up in order.

**Post-hoc Test:**

Once it is successful, I’ll repeat the process with another test profile to see if the results are the same. If the data looks reliable, I’ll start planning how to build an HTML report for it later in the project.