## Context
We need a clear way for managing changes in our APIs. Even if we make changes to the API models, customers are not impacted. Versioning is a very popular way of managing changes and maintaining strict contract on the data models go between two applications.

## Requirements
### External Developers (Customers)
1. Very intuitive to understand when api moves from one version to another - whether it is a breaking change or not
1. I clearly know how old my client version from latest service version
1. There is no special learning curve for me, as it follows well established industry standards
1. I am not forced to upgrade just to help service provider
1. I can mention this in care calls to simplify debug sessions
1. The contract is strict & I get error if I use wrong version with wrong request data
1. I have a way to pin my API requests to a specific version for my team
1. I have a way to test/override my specific API request to a new version for testing
1. I can find details of changes made in a specific version in FormFly documentation site or history of changes
### FormFly Team
1. I can easily make changes in code without worrying I am impacting my Customers (Developers)
1. I have a pattern to write tests for a specific version
1. The version management is so simple to follow and use. I have clear way for writing validations and data management
### Care Team
1. As Care team, I have a way to track API version attached to a given request/response combo

## Design
1. `info.version` in open api schema for formfly will define the HTTP header version customers need to use
1. When a Developer team gets created, latest API version will be pinned to their team. Customers can modify this version when they upgrade. 
1. A HTTP Header - `formfly_version` defines the API version client wants to use. In case this header is not found in the request, the pinned version on the team will be used
1. A new response header - `formfly_version` will describe the version server understood for API version
1. Versioning is applied to API models & their validation. 
1. Versioning is not used for Business logic
1. Versioning in DB - For now, we'll keep Data in DB isolated from customer contracts. It can get messy as we grow. Rationale is we do not persist HTTP headers with data. In case we need version in DB entity, we need to have version in the model body (instead of HTTP header)
#### Format
Version will be of this _format_ -`x.y.z-YYYY.MM.DD`   
> `x` is major,  
> `y` is minor &   
>`z` is patch versions and   
>`date` is the date this version `x.y.z` got released to customers

#### Note 

1. The date is appended to semantic version number to tag version number. Developers know how old they are based on their version.
1. The Date format - `YYYY.MM.DD` is to make it easy for sorting

## FAQ
#### 1. Why do we have both semantic version & date? OR why `2.0.1-2018.01.10` over `2.0.1`?
Here are the to reasons:
  - As a client (Developer) I know whether upgrading to a specific version has breaking changes, or should I plan for the upgrade?
  - As a developer I can quickly know how old my current API version is and this encourages me to upgrade to latest version (along with changes log since my current version).
Eg. `2.0.1-2018.01.10` is better than `2.0.1`, to stress me to upgrade to say latest version `2.8.0-2020.08.15`

## Open Questions
1. Versions & Corrections - If a form was filed with version v1, then correction has to be done with v1 or could we support v2?. 
1. Versions between entities - Could we accept a `form` in v2 with `contact`created on `v1`?

## References
1. Earlier [discussions](https://docs.google.com/document/d/1fXBJCZXDBBakUmKCyqn7OG6BmNfkSefjnmSME5Wi0JI/edit#heading=h.tlg2vacbwynt) on Versioning. Thanks to [Varsha Venkatesh](https://github.intuit.com/vvenkatesh1)
1. [Proof of concept](https://github.intuit.com/aavanathan/versioning)
