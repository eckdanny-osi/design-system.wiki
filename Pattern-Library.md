(Codenamed "Wood duck")

Wood duck is the project-wide user experience/user interface pattern library. 
Current version [[https://ca-cwds.github.io/research-design/](https://ca-cwds.github.io/research-design/))(in the process of design revision and repo location)

## Why a pattern library?
* Provides a consistent user experience across services
* Maintains design clarity and quality by undergoing review to be added to the library
* Makes design prototyping and development efficient and timely. Designers need not provide “pixel perfect specs” but instead draw from known components or better understand when to suggest a new one. Developers do not need to guess specifications but be pointed to the components to pull from the library.  

## Using the pattern library
Developers: if a design is not derived from master patterns or specifically suggesting new patterns be added, then the design should be  rejected.
Designers: use patterns for wireframes, prototypes etc. [Coming: patterns templates to use in Illustrator, Sketch, etc]

## Designing components

1. Use industry best practice standards as much as possible. Design unique patterns only if necessary to meet  unaddressed user needs. Consider what to spend design/engineering time on.

2. When creating new patterns, consider the other services that will also have identical or similar user needs. Use the weekly design review to have these conversations and make these decisions. Or talk to your colleagues in the office!

3. Make sure components are designed to meet AA accessibility standards. [MORE ON THIS SHORTLY]

4. Be prepared to document new or udpated components in the pattern library wiki


## Governance (or how components are added to the library)
1. When a need emerges for a new component or improved component, the propose it to the cross-service design team and Design Director during the weekly design review. 

2. Design Director, with team input, classify it as a Global structure, Feature/Utility or Pattern library component.

3. **Global Structure or Feature/Utility:** 
Product Owners across services should be co-driving this and also coordinating technical needs of the feature. Prioritization decided between POs and Design Director.

For global structures, designers should pair across services to explore solutions more thoroughly.

An example of a global structure: Main Navigation. Examples of a global Feature/Utility: Search, uploading photos or files, Account Settings
 
4. **Pattern Library component:** 
Design team and works to add or edit a component in a simple, efficient manner. 

5. As needed, get user validation through weekly Core Constituent design review sessions or usability testing. 

(Product Owners should be aware and one of the stories in their backlog that they have prioritized or in an icebox.)

6. The assumption is most components will be part of the master pattern library. As work evolves we might decide to have service-specific libraries for service-specific features. This keeps the main pattern library from being too large and reduce performance concerns.


**Design Review/Working Session:**
Wednesdays, weekly 11-12.
Typical topics include:
* Pattern library components in design development and review (new and ones needing updating)
* Shared features across services: needs and constraints. (For example: Search, application messaging and field validations, Global navigation, etc)

## Updating the pattern library repo
1. Design Director approves design
2. [frequency and versioning]
3. Changes documented in the wiki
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
* [Github repository of excellent design systems](https://github.com/alexpate/awesome-design-systems)
* [Mailchimp](https://ux.mailchimp.com/patterns)
* [Appnexus](http://appnexus.github.io/lucid/#/)
* [Pivotal UI](http://styleguide.cfapps.io/)
* [Design System](https://design.cms.gov/)

Philosophy and Practice
* [Atomic Design](http://atomicdesign.bradfrost.com/)

## Internal
Slack Channels
* `#design-wood-duck`
* `#front-end`
 
 