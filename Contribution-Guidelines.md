## Component Library Contribution Process

- A component need or update is identified in a digital service team or in [Wood Duck](https://github.com/ca-cwds/research-design/wiki/Wood-Duck)
- Component story is added, refined and prioritized in the [DesignOps Backlog](https://www.pivotaltracker.com/n/projects/1963189)
- Digital service teams sign up for stories at the DesignOps Story Auction (DOSA) --OR-- by pulling stories directly from the prioritized lots in the [DesignOps Backlog](https://www.pivotaltracker.com/n/projects/1963189) 
- Component is implemented and a Pull Request is opened [react-wood-duck](https://github.com/ca-cwds/react-wood-duck)
- Peer review must take place with representation from all front-end digital service teams and DesignOps Product Ownership
- Component is accepted, version of component library is incremented, and updates are documented in component library (uses, when not to use, accessibility considerations, component name token).

## Designing components

1. Use industry best practice standards as much as possible. Design unique patterns only if necessary to meet unaddressed user needs. Consider what to spend design/engineering time on.

2. When creating new patterns, consider the other services that will also have identical or similar user needs. Use the weekly design review to have these conversations and make these decisions. Or talk to your colleagues in the office!

3. Make sure components are designed to meet AA accessibility standards.

4. Be prepared to document new or updated components in the pattern library wiki

##  Using Git

1. Clone repo using this command: `git clone https://github.com/ca-cwds/research-design.git`
2. `npm install -g gulp-cli`
3. `npm install`
4. `gem install bundler`
5. `bundle install`
6. `gulp`
7. Create new branch following this naming convention “team_storyid_description” (ex: in_82198491_update_button_description) using this command:
8. `git checkout -b branchname`
9. Make you changes and commit them using this command: (Each should have its own commit)
    - If you are creating or deleting a file type: `add -A`
    - `git commit -am ‘description’`
10. To preview your changes and compile your build run: `gulp`. 
13. If you created a new patterns, make sure to write appropriate documentation and add it to the CSS following [this](#template) template. It will automatically be added to the library after running `gulp`. 
13. Once all your changes have been made, push your changes to the remote server using this command:
`git push origin branchname`.
14. Navigate to [https://github.com/ca-cwds/research-design](https://github.com/ca-cwds/research-design).
Select your branch in the branch dropdown on the right.
15. Click “New pull request” button.
16. Make sure to add a commeexplaining a description of your work.er.
17. Push “Create pull request” button.
18. Wait for pull request to be reviewed and merged.
