## Product
Accomplishments:
<a href= "https://github.com/sydkeet/fantastic-spork/issues/34"><p align="left"> Issue 34</p></a>
<a href= "https://github.com/sydkeet/fantastic-spork/issues/39"><p align="left"> Issue 39</p></a>
<a href= "https://github.com/sydkeet/fantastic-spork/issues/40"><p align="left"> Issue 40</p></a>

So far with our project, we have gotten it to send an email. Before our final presentation, we plan to have the "read receipts" functioning for both students and professors. We did encounter a bug problem with our Heroku. We first thought that this was because of the:
 TLS: { 
RejectUnauthorized: false } in our code that we had to run it on LocalHost. We ended up resolving the problem by first downloading the Heroku CLI. This showed us where exactly we needed to fix the code. We then found that we needed to fix the script & start in the package.json file to include node at the beginning. After we fixed that, it ran smoothly on Heroku. We would say our project is about 75% complete. 

## Process
We do need to somehow get it to where the emails will save. We will resolve this once we include the dummy database in the code.
We are still trying to figure out how to implement a button that will send a link in the email to the professor. This button would be used if a student was asking for an extension on your assignment. 
Another issue we are still struggling with is adding a read receipt to the HTML form. We can't figure out how to send the 1px pic along as an attachment because it is automatically rendered and the file is sent with the mail.

## Resolve
We have done significantly better about communicating this round but can still use improvement. 
Communicate when another is resolving a piece of code to avoid messing up the GitHub ex. =====Head=====
We also established more direction for our project in this sprint.

## Team
Everyone in our group has been greatly involved and we pick up where the other lacks. I (Sydney) need to pay more attention to the code, as I am not necessarily lost, but Jerry and Trey definitely know more about it than I do. I have really been more so attending to our Github and submitting assignments. Jerry and Trey have done great at implementing code!
Because Sydney has been handling most of the GitHub I (Trey) usually forget to update the issues I'm currently working on. This can make things confusing so communicating these problems in our GitHub is something I need to work on.

 