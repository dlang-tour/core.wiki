
- Create the language repo on Github
  - We use lowercase English adjectives from [ISO 631-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes)
  - See the other repos for a common description
- Create an a Github team with the same name
   - Add appropriate members to the team
   - Leave the Github language team
- Give the Github team write access to the language repo
- Add `.travis.yml` and sync with Travis
- Enable for the language repo
   - force-push protection
   - require CI to pass
   - include admins

![image](https://cloud.githubusercontent.com/assets/4370550/17832469/fd9ba7bc-6703-11e6-9939-a00ace86b0d1.png)

- Configure webhook

  - **Payload URL:** https://dtour-bot.herokuapp.com/github_hook
  - **Content type:** application/json
  - **Secret:** (*See Slack / Ask in private message*)
  - **Which events would you like to trigger this webhook?**
    - Let me select individual events:
      - Push
      - Pull request


![image](https://cloud.githubusercontent.com/assets/4370550/17952487/43f2f80e-6a6b-11e6-9d14-7c026519a3a6.png)

- add it to the main repo (we use the [ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php) two-letter shortform) - e.g. `git submodule add https://github.com/dlang-tour/japanese public/content/ja`
  

Open questions
--------------

- only allow squash commits?
- disable wiki?
- instructions for README
- add to base repo?