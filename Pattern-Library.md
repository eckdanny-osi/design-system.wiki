(Codenamed "Wood duck")

Wood duck is our *project wide component-based pattern library* used by the different service teams (Intake, CALS, Case Management, etc). Current version (draft in the process of revision and being moved to it's own repo)
[http://accelerator.mycasebook.org/](http://accelerator.mycasebook.org/)

## Why a pattern library?
* It provides a consistent user interface for users across services
* Maintains design clarity and quality by undergoing review to be added to the library
* It makes design prototyping and development more efficient and timely. Designers need not provide “pixel perfect specs” but instead draw from known components or better understand when to suggest a new one. Developers do not need to guess specifications but be pointed to the components to pull from the library.  

## Using the pattern library
Developers: if not in the master pattern library or the specific service library, then design should rejected.
Designers: use patterns for wireframes, prototypes etc. [Coming Soon: patterns to use in Illustrator, Sketch, etc]

## Designing components

1. Use industry best practice standards as much as possible. Design unique patterns unique only if necessary to meet unique user needs. Consider what to spend design/engineering time on.

2. When creating new patterns, consider other services that will also have identical or similar user needs. Use the weekly design review to have these conversations and make these decisions.

3. Make sure components are AA accessibility compliant.  [MORE ON THIS SHORTLY about how we test]

4. Be prepared to document new or udpated components in the pattern library wiki


## Governance (or how components are added to the library)
When a need emerges for a new component or improved component, the designer proposes it to the cross-service design team and Design Director during the weekly design review. 

Design Director, with team input, classify it as:
*Global Structure or Feature/Utility:* 
Product Owners across services should be co-driving this and also coordinating technical needs of the feature. Prioritization decided between POs and Design Director.

An example of a global structure would be Main Navigation. Examples of a global Feature/Utility would be Search, Uploading photos or files, Account Settings
 
*Pattern Library component:* 
Design team and design director work to add or edit a component in a simple, efficient timely manner. 

As needed, get user validation through a weekly Core Constituent design review sessions that all service teams have. 

(Product Owners are aware as it’s an element emergent in the backlog they have prioritized and a user story exists in one of the services backlogs.)

The assumption is most components will be part of the master pattern library. As work evolves we might decide to have service-specific libraries for service-specific features. This keeps the main pattern library from being too large and reduce performance concerns.

For key global structures, designers can pair across services to explore solutions more thoroughly.


*Design Review/Working Session:*
Wednesdays, weekly 11-12.
Typical topics include:
* Pattern library components in design development and review (new and ones needing updating)
* Shared features across services: needs and constraints. (For example: Search, application messaging and field validations, Global navigation, etc)

## Updating the pattern library repo
* Design Director approves design
* [frequency and versioning]
* Changes documented in the wiki
    * Component name
    * Use cases/when best to use
    * When not to use

## Updating application with pattern library updates
* [TBD]


## Reference/Inspiration:
Government
* [US Web Design Standards](https://standards.usa.gov/)
* [GDS/gov.uk](https://www.gov.uk/service-manual/design)

Industry Examples
* [Mailchimp](https://ux.mailchimp.com/patterns)
* [Appnexus](http://appnexus.github.io/lucid/#/)
* [Pivotal UI](http://styleguide.cfapps.io/)

Philosophy and Practice
* [Atomic Design](http://atomicdesign.bradfrost.com/)

## Internal
Slack Channels
* `#design-wood-duck`
* `#front-end`
 
 