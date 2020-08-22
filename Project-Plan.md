| Project: **tikrSearch** |
 |
 | ![](RackMultipart20200822-4-tepbv9_html_2fc4e5891c196357.png) |
| --- | --- | --- | --- |

# **Project One:** [**tkrSearch**](https://github.com/bhagatabhijeet/tkrsearch)

|
## **#**
 |
## **Team Members** (a-z first name)
 |
| --- | --- |
| 1 | Abhijeet Bhagat |
| 2 | Jeff Hogg |
| 3 | Muhammad Kamran |
| 4 | Varune Harnarine |

## **Your Project Links:**

| Code Repo URL: |
| --- |
| [https://github.com/bhagatabhijeet/tkrsearch](https://github.com/bhagatabhijeet/tkrsearch) |

##


| Deployed URL: |
| --- |
| [https://bhagatabhijeet.github.io/tkrsearch/index.html](https://bhagatabhijeet.github.io/tkrsearch/index.html) |

##


| Link to Github Projects Board and Wiki : |
| --- |
|
- Project :[https://github.com/bhagatabhijeet/tkrsearch/projects/1](https://github.com/bhagatabhijeet/tkrsearch/projects/1)
- Wiki :[https://github.com/bhagatabhijeet/tkrsearch/wiki](https://github.com/bhagatabhijeet/tkrsearch/wiki)
 |

## **Project Week Timeline:**

| Date | Subject |
| --- | --- |
| Mon 08/17 | Project Intro |
| Wed 08/19 | Group Completes Project Plan &amp; Start Basic Tasks |
| Thurs 08/20 | Project Work **(No Class)** |
| Fri 08/21 | Project Work ( **No Class** ) |
| Sat 08/22 | Project Work in Class - Goal of Version 1 |
| Sun 08/23 | Project Work ( **No Class** ) |
| Mon 08/24 | Final Edits &amp; Project Work in Class/Finalize Slides Presentation |
| Tues 08/25 | Project Work **(No Class)** |
| Wed 08/26 | Project Presentations - **BCS Submission DUE** |

## **How will you be using Git?**

1. Repo branch and pull model. All contributors on the same repo **(no forks**).
2. Master branch to be **kept sacred.**
3. Merges in master branch will happen only after at least 1 person reviews.
4. Anyone can be assigned as a **reviewer**.

| **Git Commit #** |
| --- |
|
1. Terse and to the point conveying what was done probably in present tense.
2. Mention the task id /issue id if available in the comment e.g git commit -m &quot;bug-1 fix container width&quot;
3. Refer: [https://medium.com/@nawarpianist/git-commit-best-practices-dab8d722de99](https://medium.com/@nawarpianist/git-commit-best-practices-dab8d722de99)
 |

## **Stuck time ( How long until you consult a teammate?):**

- **1 hour**

## **Team Working Agreements:**

|
 |
| --- |
| **During Sprint Do The Following:**
- Daily Scrum Call - 5mins
- Team members attend daily stand ups @ 6:30pm (T,TH) 10am (sat)
- We will be expected to be working on Sun and M,W,F (is this true?)
- Should a team member have a conflict, s/he/they updates the slack team channel in advance of the meeting
- We believe in in the value of planning collectively as a team
- Every Team Member is engaged and involved.
- Every Team Member is committed to the value of the application over individual recognition.
- Every Team Member will practice active listening
- Every Team Member will be directly engaged with the work - not answer texts or phone calls, social media, or other off-topic material (with the exception of emergencies -which will be communicated to the team)

 |

## **Agile Stand-Ups:**

Scrum Goals :

1. What did I work on yesterday?
2. What am I working on today?
3. What issues are blocking me?

**Project Details:**

## **APIs Used** :

1. Barchart - [https://www.barchartondemand.com/free](https://www.barchartondemand.com/free) (Stock market data)
2. CoinMarketCap - https://coinmarketcap.com/api/ (Cryptocurrency data)

## **Project Description** :

## User searches for a stock or cryptocurrency and then is presented with stock/crypto information, current price, % increase/decrease, maybe a chart.

## **WireFrame Image:**

![](RackMultipart20200822-4-tepbv9_html_df76db2f95e9be75.png)

##


## **Planning: Design**

## **User Stories**

| As a \&lt;role\&gt;, | I want \&lt;feature\&gt; | so that \&lt;reason\&gt;. |
| --- | --- | --- |
| 1. As a stock /crypto currency investor | To know the current price | I can take better investment decision |
| 2. As a investor | I want to get history of a specific ticker | I can take better investment decision |
| 3. As a investor and user of _ **TikrSearch** _ app | I want to search a stock/ currency ticker | The data is presented to me. |
| 4. As a frequent visitor to this app | I want to save last few searches | So that I continue from where i left last time |
| 5. As an advanced user | I want to see the graphs | So that I can make an informed decision. |

##


## **MVP Goals**

| 1 as a stock /crypto currency investor | To know the current price | I can take better investment decision |
| --- | --- | --- |
| 2 as a investor | I want to get history of a specific ticker | I can take better investment decision |
| 3 as a investor and user of TikrSearch app | I want to search a stock/ currency ticker | The data is presented to me. |
| 4 As a frequent visitor to this app | I want to save last few searches | So that I continue from where i left last time |

## **Stretch Goals**

| Task |
| --- |
| 1. Implement charting lib |
|
 |
|
 |

## **Planning: Technology**

## **APIs to be Used:**

| **API #** | **API Base URL** | **Parameters** | **What is it?** |
| --- | --- | --- | --- |
| 1 | [https://marketdata.websol.barchart.com/getQuote.json?apikey=${YOUR](https://marketdata.websol.barchart.com/getQuote.json?apikey=%24%7BYOUR) API KEY}&amp;symbols=${FIRST SEARCH PARAM}%${SECOND SEARCH PARAM}&amp;fields=fiftyTwoWkHigh%2CfiftyTwoWkHighDate%2CfiftyTwoWkLow%2CfiftyTwoWkLowDate
 |
 | Stock Market Data |
| 2 | https://pro-api.coinmarketcap.com |
 | Crypto Data |

**Postman Screenshot of APIs to be Used:**

![](RackMultipart20200822-4-tepbv9_html_a59dad94db01ae28.png)

![](RackMultipart20200822-4-tepbv9_html_e52d461b9bfec0e.png)

## **Libraries to be Used:**

| Library # | Doc Link | What does it do? | How did you use it? |
| --- | --- | --- | --- |
| Mdbootstrap 4.19.1 | [https://mdbootstrap.com/?utm\_ref\_id=96808](https://mdbootstrap.com/?utm_ref_id=96808) | CSS framework for UI | CDN |
| jQuery | [https://code.jquery.com/](https://code.jquery.com/) | It&#39;s a JavaScript Selector and animation lib | Local File |
| moment.js | [https://momentjs.com/](https://momentjs.com/) | Time manipulation lib. Eases the date time handling | Local file |
| d3js | [https://www.d3-graph-gallery.com/graph/histogram\_coloredTail.html](https://www.d3-graph-gallery.com/graph/histogram_coloredTail.html)
 | Its a visual graph lib | CDN |
| Tabulator | [http://tabulator.info/docs/4.7/jquery](http://tabulator.info/docs/4.7/jquery) | Tabulator allows you to create interactive tables in seconds from any HTML Table, JavaScript Array, AJAX data source or JSON formatted data. | CDN |

## **Project Reflection**

## **Retrospective Notes:**

**Team Reflection** :

- What Went Well
- What Did not go well
- What can **WE** improve for next time

**Team Member Feedback (directed at your team member(s))**:

- What Went Well
- What Did not go well
- What can **YOU** improve for next time

| **Team Reflection &amp; Team Member Feedback** Google Doc Link |
| --- |
| _Varune probably can create a document for project retrospection on this google docs_ |

##


## **Blog / Medium Post:**  **\*\*create a medium blog explaining the app\*\***

| **Blog / Medium** Link |
 |
| --- | --- |
| Team Member - Abhijeet | [https://medium.com/@bhagat.abhijeet/project1-89bc3ef770f2](https://medium.com/@bhagat.abhijeet/project1-89bc3ef770f2)
(it&#39;s a blank page at the moment) ![](RackMultipart20200822-4-tepbv9_html_958ab56fe7536bba.png) |
| Team Member # 2 |
 |
| Team Member # 3 |
 |
| Team Member # 4 |
 |

8