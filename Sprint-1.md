#### Start-date: 09/04/18
#### End-date: 22/04/18

## Development Team
- Bruno Barros
- Bruno Marques - Scrum Master
- Duarte Brandão - Team Leader
- João Costa
- João Ferreira
- Pedro Costa - CTO

## Sprint Goal
This is the first phase of features and user stories development, so the main objective is setting the database schemas and add the most important functionalities, such as brand and voucher's creation.

## Sprint Planning
- Set up database schemas (user, brand, influencer, etc)
- Add support for multiple languages
- Create an account as a brand
- Register a money payment
- Invite influencers
- Create influencers' vouchers
- Generate first analytics

## Sprint Backlog
| User Story        | Weight           | Status  |
| ------------- |:-------------:| -----:|
| 1 - As an Brand, I want to create a new account, so that I can use the system.      | 8 | 0% |
| 2 - As a Brand, I want to invite an Influencer, so that the Influencer becomes part of the my network.    | 8 | 0% |
| 3 - As a Brand, I want to register a money payment, to adjust the Influencer earnings. | 8 | 0% |
| 31 - As a Brand, I want to create a new Influencer voucher, so that it can be shared by the Influencer and used in my online store. | 8 | 0% |
| 4 - As a Brand, I want to register the dispatch of a set of products, to adjust the Influencer earnings. | 8 | 0% |
| 11 - As a Brand, I want to know how much I have spent in referral marketing, so that I can know if it is being profitable. | 8 | 0% |




## Sprint Review
We were able to finish setting up all the database schemas based on the UML that the team prepared in the conceptualization phase. 

We finished implementing authentication and user creation, following the best security patterns for password hashing protection, cross request forgery and other common vulnerabilities. We also added support for multiple languages, with .po files, either by adding /en/ or /pt/ to the beginning of the URL and then storing the chosen language in the user session. Although we did not translate all the elements of the website at this point.

For the other features, we were a bit optimistic about their completion, the team is facing a new language with a different paradigm (functional) which resulted in a high learning curve. Nevertheless, the team is enjoying and is quickly adapting itself this technical challenge.


## Sprint Retrospective

### Start
The team needs to continue finding time to discuss important subjects together.

### Stop

### Continue
The team was able to communicate and discuss the matters with ease and adjust the plan to everyone's satisfaction

## Sprint Increment
| User Story        | Weight           | Status  |
| ------------- |:-------------:| -----:|
| 1 - As an Brand, I want to create a new account, so that I can use the system.      | 8 | 100% |
| 2 - As a Brand, I want to invite an Influencer, so that the Influencer becomes part of the my network.    | 8 | 30% |
| 3 - As a Brand, I want to register a money payment, to adjust the Influencer earnings. | 8 | 60% |
| 31 - As a Brand, I want to create a new Influencer voucher, so that it can be shared by the Influencer and used in my online store. | 8 | 0% |
| 4 - As a Brand, I want to register the dispatch of a set of products, to adjust the Influencer earnings. | 8 | 60% |
| 11 - As a Brand, I want to know how much I have spent in referral marketing, so that I can know if it is being profitable. | 8 | 0% |

## Release

There was no release in this sprint.