Once all the data were collected and put into a spreadsheet, the spreadsheet was converted into a .CSV file and uploaded to a statistics software called RStudio.

You can look through the document of me cleaning and analyzing the data [here](https://github.com/kstets/Lefty_Lemurs/blob/main/LeftyLemurs.html)!

Some of the data in my spreadsheet had to be removed. For example, sometimes I recorded behaviors not listed in my ethogram or forgot to record which limb the lemur used. I also categorized the data into different "tasks" (for example, I grouped walking and leaping as "locomotion" tasks). There were even some typos I made that I had to fix. The process of organizing and taking out unusable data is called "data cleaning". I cleaned up the data using both RStudio and Google Sheets until I finally got a shorter, more organized [spreadsheet](https://github.com/kstets/Lefty_Lemurs/blob/main/LeftyLemurs_Clean.csv) that was ready for analysis.

Once the data were cleaned, I analyzed them in RStudio. This allowed me to make some interesting graphs and perform statistical tests to see how likely it is that the results I got were just by chance. The data cleaning and analysis [document](https://github.com/kstets/Lefty_Lemurs/blob/main/LeftyLemurs.html) has everything I did, but here are some highlights:
[put highlights here]

I had a hard time figuring out how to do all the statistics I wanted in RStudio, so I also did some statistical tests in a software called JMP. Here is what I got out of that:
- Lemurs exhibit limb preference (p < 0.0001)
- Species significantly affects which limb (left or right) the lemurs use (p = 0.0357)
- Biological sex significantly affects which limb the lemurs use (p = 0.0212)
- Age does not significantly affect which limb the lemurs use (p = 0.8056). All the lemurs I tested were adults, so the results may have been different if I had included younger lemurs in the study.

***

Overall, I think there is a lot I could have done differently with this project. Here is my [discussion](https://github.com/kstets/Lefty_Lemurs/wiki/Discussion) of what I got out of this and what I would change.