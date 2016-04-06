# Project Part 2

## Kiuwan Generated PDF Files
* [Software Analytics Report](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T1/master/wiki_static/Project_Part_2_Software_Analytics_Report.pdf)
* [Action Plan Report](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T1/master/wiki_static/Project_Part_2_Action_Plan_Report.pdf)

# Project Part 3

## Kiuwan Generated PDF Files

* [Software Analytics Report](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T1/raw/master/wiki_static/Project%20Part%203%20Analysis.pdf)
* [Action Plan Report](https://raw.githubusercontent.com/cmput402w2016/CMPUT402W16T1/master/wiki_static/Project%20Part%203%20Action%20Plan.pdf)

# Analysis

Although Kiuwan did not report code duplication in the software analysis report, we know much of the code in our project is duplicated. Currently, we have our three main functionalities separated into three separate java projects (osmimporter, webapp, simulator). We have traffic data classes that are rewritten in each of these separate projects. We plan to consolidate all of these projects into one main project where the shared classes are used among the three different applications.

Much to our surprise, Kiuwan's analysis on our application shows a value of 100 for the risk index. We used Kiuwan's action plan generator to create an action plan to achieve our desired target metrics and reduce the risk index. 

We set the following values for our application targets with the given reasoning:

| Characteristic | Value | Reasoning |
|---|---|---|
| Maintainability | 90 | Code must be highly maintainable for the future |
| Reliability | 90 | Code must be reliable because many teams are relying on our systems and data |
| Portability | 40 | Code does not need to be very portable as we are working with a specific version of cloudera. Since we are working in a small team, our technology stack is stable and not subject to a lot of change. |
| Efficiency | 80 | Our results need to be returned fast for real time traffic usability. |
| Security | 70 | Security is the backbone for a reliable app. By maintaining an adequate level of security, we contribute to application reliability. |
