## Meeting Information <br>
**Meeting Date/Starting Time:** 19/04/2021, 17:00 Monday <br>
**Meeting Location:** Zoom(online)

## Attendees
- Öncel Keleş
- Alperen Özkan
- Suzan Üsküdarlı

## Agenda Items

Item | Description
---- | ----
**1- Sequence Diagram review**| • Reviewing sequence diagrams in terms of technicality and use cases
**2- JSON UI Schema Review** | • Discuss the example UI Schema

## Discussion Items
Item | Notes |
----- | ---- |
**1- Sequence Diagrams** | • Sequence diagrams should tell us the data flow of the proper use case. We need to determine the proper data and data types that are passing between objects. <br> Methods should not return from other object, the responses should return. <br>  • System as an object is too general, need to find the proper object for that. <br>  • Instead of calling the data "credentials" or "info", all of the passing data should be noted. The reasons for such diagrams are to tell us more about the data passing between. |
**2- General discussion notes** | • Communities might be made inactive and/or archived. In such cases, no more posts can be shared the information is still accessible. <br>  • Consider the users who value their communities and what they would want to do. They might try to set some rules, make some of the posts easier to access etc.  |
**3- JSON UI Schema Example** | • Consider nested json data, such as a requirement list after an earthquake. In the list, there would be categories such as food, clothes. In clothes there are again categories like coats and pants. In coats, there would be classifications like size, whether they are for man or woman, new or old etc. Such data structures should be considered for both the creation and accessing processes.  <br>  • To see clearer, some small scripts should be written and be tested(even if they just work in shell without any UI). |


## Action Items
| Done? | Item | Responsible | Due Date |
| ---- | ---- | ---- | ---- |
| :heavy_check_mark: | 1-Sequence Diagram Review | Alperen, Öncel| 26/04/2021, 17.00 |
| :heavy_check_mark: | 2-Demo Scripts for post type & post creation | Alperen, Öncel| 26/04/2021, 17.00 |