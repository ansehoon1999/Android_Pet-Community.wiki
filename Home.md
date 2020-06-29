Welcome to the Dang wiki!

Demo: https://www.youtube.com/watch?v=-7l02o8ondU

## Idea Motivation
It may be difficult for a person who has a pet to care for his or her pet because of travel or business trips. 

So we create an app that supports matching between pet owners and pet sitters in these situations.

## Brief Description
1. Butlers post their promotional posts

2. The customer asks the butler to take care of the pet

3. The butler accepts the customer's request(ex-walk, snack)

4. The deal between the butler and the customer is completed

## Target
Busy pet owners who are unable to take care of their pets

## Content
* ### Login Page

![login](https://postfiles.pstatic.net/MjAyMDA0MjNfNzIg/MDAxNTg3NjEyMDEwNTIz.lJ9tlSzOYO8a4lwbtEZpLjCCFRoP3OjCc5iBpIJeZ10g.X42kSLp0m4307rhPMhMPKb7yauOhVAEPJkQWNk1ve0og.PNG.sg51230/login.png?type=w773)

* ### Choose the position you want to use

![position](https://postfiles.pstatic.net/MjAyMDA0MjNfNTYg/MDAxNTg3NjE0MDcyODcz.NCZ3D0uHHEO7O3UGdP_cUHcOEzkj69OT_mhsNWD1Rggg.oCsotKp0vxLOP29SEnbudu3tLb0SsqX4AGjkHvGHwRsg.PNG.sg51230/position.png?type=w773)

* ### Customer Position

![customer1](https://postfiles.pstatic.net/MjAyMDA0MjNfMTYz/MDAxNTg3NjE1NDcxODQ5.ccK7Kt8yOkcmGtDadjd_tMbwjk0h3qAuDvCl_jtGiwYg.sT14HG2PazPtQ-Kh47Ru2eDKmr9xQbazEBjDGLQLTIAg.PNG.sg51230/customer1.png?type=w773)

**If you enter the customer's position, you will see a list of butlers.**



![customer2](https://postfiles.pstatic.net/MjAyMDA0MjNfODUg/MDAxNTg3NjE2NTcxNjYx.-acIx-ji-T8JwOwM_xIbPrAYpZ1o4qtUg-YyiYxmePQg.9rUFS1O2WsrE1QVeEBAE8utuTqVsDamKe2qD5wHYM1Ag.PNG.sg51230/customer2.png?type=w773)

**Customer can select pet sitter from the list to see information about it and other customer reviews.**

**When customer press the reservation button, customer enter the date, option and information that the pet cannot eat the food.**


![chatting](https://postfiles.pstatic.net/MjAyMDA0MjNfMTY0/MDAxNTg3NjIzOTI5MTc4.r9HlRg4GFjONFoijBj7lL3o6SQek29GHi2ZezVvcPSEg.s6U1rqglr1Kr2qK-nStzFkGrJSrOb8dxlhKtKgVCgkwg.PNG.sg51230/chatting.png?type=w773)

**A chat function for smooth communication between a customer and a pet sitter is provided.**

* ### Butler Position

![walk](https://postfiles.pstatic.net/MjAyMDA0MjNfOCAg/MDAxNTg3NjIzOTI5MjA1.n59B2PJ_Vp0WvbqZyiA6bAe4Uqh0vZOyR_1LH3T8vakg.KYXdBuHqaP3SFeKQO84h7Wn-XG-sS9F6bwZ3omXw-Dog.PNG.sg51230/butler1.png?type=w773)

**From the butler's point of view, you can see the reserved list of customer. Also, the pet can be managed.**
**A walking distance measuring function uses GPS to measure how long the pet took a walk.**

![ocr](https://postfiles.pstatic.net/MjAyMDA0MjNfMjU3/MDAxNTg3NjIzOTI5MjM5.bpvArU2Yal6vw-Nczs6Pqb6KDS4o2vstaU7Iu-RV1S8g.29ombL_IQAn0pxSLNclF1TS8ZGz7JF7AJyXoCQz9cesg.PNG.sg51230/butler2.png?type=w773)

**The allergy checking function uses OCR technology to determine whether a pet can ingest food.**

## Key Feature

1. Prepare matching service through DB and Network

2. Customer reviews of butler so other customers can view and consider

3. Obtain information about that can be consumed through OCR function

4. Using GPS, Customer can find out where pets are and where they walk

## Required Technology

* GPS: Location of pets and walking paths

* OCR(Optical Character Reader): Find out if pets can eat food

* Notification: Notify that a deal has been made

* DB, Server: The ability to match 'butler' and 'customer' 

## Role Distribution

![role](https://postfiles.pstatic.net/MjAyMDA0MjNfMjMw/MDAxNTg3NjI1NjUzMTk0.CQC9NhvwLKt8bXkFvKNE1GmgA1vDy4VYNi2aRD9Ntdcg.Z28YxvHWSEDFeARPXWf-GyWuhQdmsJykBGiBkoxwGAsg.PNG.sg51230/role.png?type=w773)

## Time Line

![time](https://postfiles.pstatic.net/MjAyMDA0MjNfMiAg/MDAxNTg3NjI1Njc2NTc2.a6CR-oShH8bmu6OelOHkplWSOlAQEFvyp3saKQd-T7gg.92BQQ_rHIUczPPuw-n0J26g4D--7n912BTt7L5FbQ9wg.PNG.sg51230/timeline.png?type=w773)