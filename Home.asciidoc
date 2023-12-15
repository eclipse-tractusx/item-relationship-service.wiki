This page will guide you through the main lean principles applying to this project, its processes, how you can participate.

# Vision and Mission Statement

"The IRS is providing a technical API Endpoint in the Catena-X Network, which builds an item tree representation of given digital twins stored across the industry. Therefore, it is a key component for the Network to provide data chains along the value chain in the industry."

``The vision for the Item Relationship Service is to provide an easy access endpoint for complex distributed digital twins across Catena-X members.
It abstracts the access from separated digital twins towards a connected data chain of twins and provides those.
It enables to apply business logic on complex distributed digital twins across company borders.``

## Description

In general, the following applies to the IRS:

The Catena-X data sovereignty principles apply to the Item Relationship Service
Data Access, policies, and contract negotiation will be done by the EDC
The IRS simplifies the interaction with data chains, which are based on the digital twin concept and the designed relationships between these digital twins.




## Capabilities
The IRS enables to apply business logic along a distributed data chain, for example aggregation of certificates along the value chain.

Ad-hoc development of continuous data chains across company boundaries for empowerment of the use cases Circular Economy, Traceability, Quality and the European supply chain act.

# Working Agreement
* We work as one team towards a common goal, vision and clear scope. 
* We make sure everyone's voice is heard and listened to.
* Technical Excellence - Keep on improving, stabilizing, improving quality of this project at any time
* Clean Code
* Technical Excellence with a lean approach
* Keep break the complexity down 

# Communication Channels
For Tractus-X project relevant topics use:
If you need to get in contact with the Catena-X e.v. association use: https://catena-x.net/en/offers-standards/item-relationship-service or 
mailto:info@catena-x.net[info@catena-x.net,subject,body]

All project specific communication will be handled within this repository. 
Use:

* **issues** for bugs, or security voulnerabilities
* **comments** to participate on features or stories topics
* **discussions** to participate an conceptual work
* **chat** to get direct contact with the team https://chat.eclipse.org/#/room/#automotive.tractusx:matrix.eclipse.org[https://chat.eclipse.org]

more information on how to be part of the community: https://eclipse-tractusx.github.io/community/[https://eclipse-tractusx.github.io/community/]

# IRS Project States

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    0([new issue\n bug\nsecurity finding])
    inbox([INBOX])
    backlog([BACKLOG])
    next(NEXT)
    wip(WORK IN PROGRESS)
    inr(IN REVIEW)
    done(DONE)
    0 --> inbox
    inbox -.->|refinement\nmeeting| backlog
    backlog -.->|iteration planning\nmeeting| next
    next -.-> wip
    wip -.-> inr
    inr -.-> done
    
    style inbox fill:#2d333b,stroke:#444c56,stroke-width:0.5px,color:#768390
    style backlog fill:#4184e41a,stroke:#4184e466,stroke-width:0.5px,color:#539bf5
    style next fill:#46954a26,stroke:#46954a66,stroke-width:0.5px,color:#57ab5a
    style wip fill:#ae7c1426,stroke:#ae7c1466,stroke-width:0.5px,color:#c69026
    style inr fill:#cc6b2c1a,stroke:#cc6b2c66,stroke-width:0.5px,color:#cc6b2c
    style done fill:#986ee21a,stroke:#986ee266,stroke-width:0.5px,color:#986ee2
```
image:https://github.com/eclipse-tractusx/item-relationship-service/assets/48311334/14ba6fd5-d38e-4c4b-8441-706699eceada[githubprocess]


## INBOX
All new issues (Bugs, Stories, Security vulerabilities) will be collected in the inbox.

## BACKLOG
Issues which have already been sighted and some first refinement has been conducted. Issues within the backlog are reasonable items, which will be further dealt within the development of this project. **The issue needs to match to the vision and mission of this project!**

## NEXT
This State reflects a Sprint based log of issues, which are planned to be finished within the sprint.

## WIP
Currently Issues, which work is in progress. 

## IN REVIEW
Issues on which the review process and test are being conducted.

### Review Process
* Ask a team member to perform the review, in the daily and assign the ticket accordingly. Assign the PR to the team member.
* PR's should take precedence over starting new tasks. Getting some things done is better than starting many things.
* The reviewer checks the implemented ticket for correctness, completeness and quality and leaves comments in the PR or the ticket if necessary.
* If changes are necessary, comment it in the pull request.
* To achieve a uniform standard, follow https://google.github.io/eng-practices/review/[Google's Code Review Developer Guide]

### Test Process
* Currently done outside of this project!

## DONE
Issues which are completed

## WONT DO
This status will not be part of the boards. If tickets need to be close, which will not be implemented, the Github functionality to close an issue is being used!
image:https://github.com/eclipse-tractusx/item-relationship-service/assets/48311334/aee4666d-1b9b-4b4b-8757-e9008c16bee8[github-close.jpg]


# Code Management
* Commits according to the following convention:
```
<type>(optional scope):[<Ticket_ID>] <description>
```
see https://www.conventionalcommits.org/en/v1.0.0/[ConventionalCommits.org] for more information

# Pull Request
The goal is that the maximal life cycle of a pull request: **1.5 days**.

Steps:

* Every developer creating a pull request is responsible to assign a reviewer.
* Please check the availability of a reviewer.
* If Review needs to be planned: Use PR's or Issues comment functionality to get in contact with a project committer

# Branching

image:https://github.com/eclipse-tractusx/item-relationship-service/assets/48311334/b9438a0c-af83-4628-a8e7-2c684579602c)[branching]

* main dev work is done on feature branches
* Branches must be prefixed according to their nature:
** **feature/*** - for implementing user stories
** **fix/*** - for fixing bugs that appeared in the main branch
** **chore/*** - any small change without any impact on the software
**Branch Name:**
* MUST contain: Subject of issue (Abbreviation of Issue without using spaces / use "-" to connect) 


# Documentation

* https://eclipse-tractusx.github.io/docs-kits/kits/Data%20Chain%20Kit/Documentation/irs_arc42[Data Chain Kith]
* https://eclipse-tractusx.github.io/docs-kits/kits/Data%20Chain%20Kit/Software%20Development%20View/Specification[IRS API Spec]
* product documentation is managed https://github.com/eclipse-tractusx/item-relationship-service/tree/main/docs/src/docs[here]