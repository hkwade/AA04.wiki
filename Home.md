# Young Adult Political Involvement
Project: AA04\
Raveena Rao, Precious Stowers, Hunter Wade\
Info-201: Technical Foundations of Informatics\
The Information School\
University of Washington\
Autumn 2019

## **1.0 Introduction**

1.1 _Problem Situation._ Today's young adults are frequently becoming more active, although they still lack knowledge about today's overall political environment. We will use our knowledge and data to advocate for more credible knowledge to take light over social media's misinformation and technological propaganda. The direct stakeholders are the politicians and young adults, while the indirect stakeholders are the children and the other countries. The setting of the problem is the political atmosphere within the U.S. Some values and tensions that are in play are the liberal and conservative ideologies. Some policy and ethic elements that exist within this situation are the U.S. laws and bills that are passed.

1.2 _What is the problem_? There is a lack of political involvement within generations across the U.S. We are specifically considered about the involvement within our own demographic: young adults.

1.3 _Why does it matter?_ Although the United States is ruled by a democracy, political involvement is at a low. According to our observations, our generation is extremely competent at voicing their opinions; however, voter turnout is still low. People show discontent with an election outcome, yet they never participate in the election in the first place.

1.4 _How will it be addressed?_ We will address this problem by focusing on the young adult voter population for the Democratic, Republican, and smaller third parties. Our consensus will be based on a comparison of young adult voter turnout to the voter turnout of older age groups. We will also look at how young adult voter turnout has changed over time.

## **2.0 Research Questions**

What are the voting statistics for Washington state?
* Percent voted by age
* Percent registered by age

How do the voting statistics for Washington state compare to the voting statistics for the United States as a whole?

## **3.0 Data Sets**

[Registered Voters by Age Group and Legislative District (Washington)](https://www.sos.wa.gov/elections/research/age-demographics.aspx):\
This data set was created by the office of the Secretary of State of Washington. It was created to inform the public on the number of registered voters by age group and district. We accessed the data set on the Washington Secretary of State website. An "observation" is represented by a state district and the "variables" are the age groups. This would be considered a data sub-set because it summarizes the total number of registered voters by age and district instead of listing each voter separately. The data set only includes people that have registered to vote. A strength of this data set is that it required very little filtering. A weakness is that we could only use the data set for one explicit purpose.[1]

[Reported Voting and Registration by Race, Hispanic Origin, Sex and Age Groups: November 1964 to 2018](https://www.census.gov/data/tables/time-series/demo/voting-and-registration/voting-historical-time-series.html):\
This data set was created by the United States Census Bureau. It was created to show the 
percent of people who voted and who registered by race, age, and sex. We accessed the data set on the census website. An "observation" is represented by a federal election year. The "variables" are the age group, each race, and each sex. There are about 300 observations in the data set. This is a summarized data table because it shows the total number of people in each category instead of each separate person. The data set only includes the total voting-age population. A strength of this data set is that it presents a lot of data for each age group. However, a weakness is that the data is formatted in such a way that it is difficult to use. We have yet to manipulate or use this data table. [2]

[1980-2014 November General Election](https://www.census.gov/topics/public-sector/voting/data/tables.All.html):\
This data set was created by the University of Florida Department of Political Science. It was created to show the percentage of eligible people who voted for every state in every general election year from 1980-2014. We accessed the data set on Ballotpedia. An "observation" is represented by an election year. There are about 935 observations (each year is observed multiple times). The "variables" are the percent who voted who were eligible, the total eligible population, and a breakdown of the total population. The data set accounts for all people that are of the voting age. The strengths of this data set are the number of observations available. It allows us to see the data before someone else has filtered it. The weakness of the data is that it very redundant. We manipulated this data by selecting only the rows that had the state name "United States". We then created a data set that only had the voter turnout for the United States during each year. [3]

**SEE APPENDIX 1: DATA DICTIONARY**

## **4.0 Information Visualizations**

Visualization 1:\
Our first visualization shows the voting statistics for Washington State. It specifically addresses how many people voted in Washington state. The visualization is a bar graph that shows the number of people that voted in each district, depending on the age range selected.

Visualization 2:\
Our second visualization shows the voting rate per legislative district, based on each age range in Washington state. The age ranges are "18-24","25-34", "35-44", "45-54", "55-64" and "65+"; in which a user is able to select one of these options from a drop down widget and show their specific voting statistics in Washington State per legislative district, through a bar graph. Through the use of this visualization, it displays an in depth analysis of voting statistics per age group, to show if younger generation truly are not taking advantage of their democracy in the U.S.  

## **5.0 Technical Description of Shiny Application**

We loaded all of data using .csv files. The major libraries that we used were shiny, dplyr, and ggplot. We organized our code for the app in a folder (AA04) located in the main project repository. Using statistical analysis, we will be able to visualize the Washington State voter turnout and the average United States voter turnout.

## **6.0 Conclusion**

The strengths of our project include teamwork, communication, and real-world problem solving. For instance, we feel that we chose a topic that can make a true difference, considering the fact that a lot of young adults lack political education. However, some weaknesses include the data sets we chose to work with and the questions we are trying to answer. We've learned that we should look at data sets before formulating questions. By looking at data sets beforehand, we can analyze and become curious about the data to form questions. We hope that in the future, someone can use what we found to motivate young adults and/or Washingtonians to vote more or keep doing a good job.

## **Acknowledgements**

We would like to thank Professor David Hendry for teaching us the material needed to complete this project.

## **References**

[1] https://www.sos.wa.gov/elections/research/age-demographics.aspx

[2] https://www2.census.gov/programs-surveys/cps/tables/time-series/voting-historical-time-series/a1.xlsx

[3] https://docs.google.com/spreadsheets/d/1or-N33CpOZYQ1UfZo0h8yGPSyz0Db-xjmZOXg3VJi-Q/edit#gid=1670431880

## **Appendix 1: Data Dictionary**

Variable Name - Description (Data Type, Measurement Type)

[1]\
Legislative District - The district the person lives in (integer, area)\
17-24 - People who voted that are 17-24 years old (integer, number of people)\
25-34 - People who voted that are 25-34 years old (integer, number of people)\
35-44 - People who voted that are 35-44 years old (integer, number of people)\
45-54 - People who voted that are 45-54 years old (integer, number of people)\
55-64 - People who voted that are 55-64 years old (integer, number of people)\
65 and over - People who voted are 65 years old and older (integer, number of people)\
Unknown - People whose ages are unknown (integer, number of people)\
Total - Total people of all age groups (integer, number of people)

[2]\
Year - Year of election (integer, year)\
Total Voting-age Population - People who are of voting-age (integer, number of people in thousands)\
Total percent - People that voted (double, percentage)\
White - People who voted that are White (double, percentage)\
White non-Hispanic - People who voted that are White and not Hispanic (double, percentage)\
Black - People who voted that are Black (double, percentage)\
Asian - People who voted that are Asian (double, percentage)\
Hispanic (of any race) - People who voted that are Hispanic (double, percentage)\
The race variables are split into two other variables:
* Total Population - Percent of total race population (double, percentage)
* Citizen Population - Percent of citizen race population (double, percentage)

Total Population - Percent of total population that voted (double, percentage)
* Male - Percent of male population (double, percentage)
* Female - Percent of female population (double, percentage)

[3]\
Year - Year of election (integer, year)\
ICPSR State Code - The state ID (integer, ID)\
Alphanumeric State Code - Place of state alphabetically (integer, placement)\
State - The name of the state (string, name)\
VEP Total Ballots Counted - Percent of voter eligible ballots counted (double, percent)\
VEP Highest Office - Percent of eligible voters that voted for the highest office (double, percent)\
VAP Highest Office - Percent of voting age population that voted for the highest office (double, percent)\
Total Ballots Counted - Number of ballots counted (integer, number of ballots)\
Highest Office - Number of people that voted for the highest office (integer, number of people)\
VEP - People eligible to vote (integer, number of people)\
VAP - People of age to vote (integer, number of people)\
%Non-citizen - People who are not citizens (double, percent)\
Prison - People in prison (integer, number of people)\
Probation - People on probation (integer, number of people)\
Parole - People on parole (integer, number of people)\
Total Ineligible Felon - Total people that can't vote because of crime (integer, number of people)\
Overseas Eligible - Total people who can't vote due to being overseas (integer, number of people)

## **Appendix 2: Reflections**

Raveena Rao -\
While working on this project I feel I have developed my skills as a programmer, and have learned how to use Shiny, which is important in UX design and web design. This project has also allowed me to explore data science as a whole, allowing me to gain experience with this field of study.  Being able to create interactive visualizations through Shiny, has been incredibly satisfying, as I am seeing my work come to life! So far this project has taught me the importance of communication and collaboration, especially because merge conflicts can occur. I have also learned how to properly filter through data, to find important information to present. In the future, I would start the assignment earlier, as the process of working with the data and creating the visualizations with Shiny was much harder than I expected. I am excited to pursue this field in the future, especially with the experience I have gained. 

Precious Stowers -\
This project allowed me to explore the basics of information science and working with data. The process of finding the data throughout the internet was both rewarding and frustrating. Through this project, it has come to my understanding the lack of clear and concise data there is for the general public. Throughout my search, many pages would offer data, but would soon charge me for the use of their information. This however was also satisfying, because the process of obtaining messy data, cleaning it up and making it appear presentable to the average user would be very rewarding. In the future, I would start the project earlier, because writing functions and sorting through the code took longer than expected and I was not prepared for the amount of debugging that unexpectedly arose. This overall helped me understand the process of the shiny app, wrangling data and broadened my knowledge of data and my perspective of a data scientist.  

Hunter Wade -\
From our project I mostly became familiar with writing in Markdown. I also learned how to outline a Shiny app. I felt most satisfied with this project after we spent hours working on code, and we finally get to see the exact output we wanted. It means that all of our hard work actually paid off. I found working with the UI/server to be the most frustrating because I didn't completely understand how to work with it at first. In the future, I would have started working on the Shiny app earlier to ensure that we could overcome our challenges before the assignment due date. I didn't work on the physical code as much as my team members, so I didn't grow as a coder much during the project. I love to code, but I'm not a big fan of data visualization, so I focused my efforts on outlining the Shiny app and doing the technical reports. I think I've flourished as a thinker and innovator when it comes to problem solving.

## **Appendix 3: Use of Envisioning Cards**

We used the envisioning cards to help describe the problem situation and look at the strengths and weaknesses of the data set.