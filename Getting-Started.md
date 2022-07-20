Welcome to the mhealth wiki!

Here's a walkthrough of what's been done so far on this project.

## Mental Health Today
* 40% of U.S. adults reported struggling with mental health or substance use
* Suicide is the second-leading cause of death among people aged 10-34
* The average delay between onset of mental illness symptoms and treatment is 11 years

And since the onset of COVID-19, its only gotten worse.

**Are people getting the care or able to get the care they need?**

## Accessing the data

To get started answering this question, I've chosen two datasets.

1. The Behavioral Risk Factor Surveillance System 2020 (BRFSS)
    * Contains ~400,000 phone call surveys from across the U.S.
2. and the National Mental Health Services Survey 2020 (NMHSS)
    * Has data for ~12,000 regional mental health facilities

These are available for download from the SAMSA.gov and BRFSS.gov websites respectively.

## BRFSS

This survey contains hundreds of questions asked of people over the phone. They survey asks about everything from doctor visits to marital status. There are dozens of questions about exercise and drug use, but only one question that directly asks about mental health. 

#### This question reads:
> Now thinking about your mental health, which includes stress, depression, and problems with emotions, for
how many days during the past 30 days was your mental health (`MHEALTH`) not good?


There isn't much additional information about this question, so as far as we know, it was asked exactly as written and the definition of "Bad" is entirely up to the respondent. The data from this question was partitioned into bins of 0 days, <13 days, and 14+ days. Lastly, there is an important assumption we have to make using this metric if we hope to learn anything about mental health.
* The number of days that people had a "Bad ___ Day" is comparable to asking about their chronic health issues. More "bad ___ health days" can indicate how poor their general health is. However, there is no way to weight those who have a few severe "bad ___ health days" per month while others may experience more days with less severe symptoms.

Let's compare mental health and physical health

![plot1](https://user-images.githubusercontent.com/75499709/179860814-3272117e-670b-4ba0-b81d-c1e7d5ba3bdd.png)

#### Mental Health is is a worse state than Physical Health
The headline here is that people likely experience more bad mental health days than bad physical health days. Based on our infrastructure around treating physical health, mental health should receive just as much (if not more) attention.

Since the number of bad mental health days is the only explicit mental health data available through the BRFSS, we'll move on for now.

## NMHSS





