# A/B Testing Course

Udacity A/B testing course --> https://www.udacity.com/course/ab-testing--ud257

A/B tests allow you to determine scientifically how to optimize a website or a mobile app by trying out possible changes and seeing what performs better with your users.

## Course layout

5 lessons

1. What A/B testing is and how to use it
2. How to protect the participants of the study and the ethics of the study
3. Metrics
4. Experimental Design
5. What the results will look like and how to draw conclusions

### Lesson 1

#### A/B Testing Overview

**What is it?**
So, A/B testing is a general methodology used online when you want to test out a new product or a feature. And what you're doing is you're going to take two sets of users and you're going to show one set, a control set, your existing product or a feature, and then another set, your experiment, the new version. And what you're going to do is, you're going to say, how did these users respond differently, in order to determine which version of your feature is better?

**When to use it?**
-New and smaller features. Use it to climb a mountain. Do not compare mountains to mountains.
-The changes don't necessarily need to be visible such as ranking or page load time.

**When can you not use A/B Testing?**
You cannot use this with a new situation/experience because there is no baseline of behavior and people behave differently when the experience is novel.
A/B is short term and it is difficult if you are trying to work in longer or uncertain timeframes ie if you are trying to see if you are getting repeat business or referrals for an apartment website.

A/B testing cannot tell you if you are missing something.

#### Examples: Can you use A/B testing?

1. Suppose an online shopping company, like Amazon, wants to know whether their site is complete, or whether there are products users want to buy, that they don't have.
   Answer: No
   Reason: You cannot test something that is missing. There is no baseline.

2. Suppose the company already has a free service. Maybe they have a to-do list app and they want to provide a premium service that offers additional functionality. To access the premium service, users would need to upgrade, create a log in, and explore the new functionality.
   Answer: No
   Reason: Users have to opt in so randomly assigning people would not work. There is no control.

3. Consider a site that provides a list of Movie recommendations for users, such as Netflix. They create a new algorithm to rank the possible recommendations.
   Answer: yes
   Reason: Clear controls and experiment groups.

4. Suppose you wanted to change your backend infrastructure, which could impact how quickly the page loads, what results users see, and other things.
   Answer: Yes
   Reason: Clear controls and experiment groups.

5. Suppose you have a website selling cars, and you're considering a change, and you want to know wether that change will make customers more likely to return or refer their friends.
   Answer: No
   Reason: People buy cars rarely (too long) and you have no idea when someone is referred.

6. Suppose a company wants to update their brand, including the main logo for their site.
   Answer: No
   Reason: Users need time to adapt to change.

7. Suppose you want to test some changes to the initial page of your mobile application. You want to change things like what information is included, what wording you use, and what colors you use.
   Answer: Yes
   Reason: There are clear baselines and can easily select metrics.

#### Audacity example

Audacity is focused specifically on finance courses, and they're trying to test features that increase student engagement.

First, let's talk about what a typical user flow through the Audacity site might look like. You would probably see that the largest number of users visit the homepage. Then a subset of those users might explore the site by looking at a few different pages. An even smaller group might create an account. And the final group might reach some sort of completion. Maybe they make a purchase, complete a class, finish a series of classes, or share the site on their blog, for example. This type of flow is often called the customer funnel, and it's a common idea for websites. The idea is that you have the largest number of events at the top of your funnel, and as you go down, it becomes rarer and rarer that someone would reach that level.

Changing to the Start Now button. If users click this button, they can see a list of Audacity's courses.

_Experiment 1_: Change Start Now button from orange to pink.

    Hypothesis 1: Changing the Start Now button from orange to pink will increase how many students explore Audacity's courses.

    Metric option 1: Total number of metric completed --> too long
    Metric option 2: Count the number users that click the Start Now button. --> If one version have more users, this throws off the metrics.
    Metric option 3: Use a fraction of the number of users that click on the Start Now button. Of the total that were in this trial that viewed the page, how many of them clicked the Start Now button? (Click through rate)
    Metric option 4: Click probability --> Unique visitor who click/ Unique visitors to page

    Updated Hypothesis 1: Changing the Start Now button from orange to pink will increase the click through probability of exploring the Audacity courses.

_Note_:

    Reason to use Rate versus Probability:
    Use a rate when you want to measure the usability of the site, and a probability when you want to measure the total impact (ie. How often a user went to a certain page).

_Note_:

    How to measure?
    You're going to have to first just work with the engineers to modify your website. They're going to have to change the website so that on every page view you capture the event, and then whenever a user clicks you also capture that click event.
    Rate - you just sum the page views, you sum the clicks and you divide. Pretty simple.
    Probability - You're going to have to match each page view with all of the child clicks, so that you count, at most, one child click per page view.
