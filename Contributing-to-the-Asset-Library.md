## How to contribute
1. Clone repo using this command: `git clone https://github.com/ca-cwds/research-design.git`
2. npm install -g gulp-cli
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
