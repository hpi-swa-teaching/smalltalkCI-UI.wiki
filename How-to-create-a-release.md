1. create a tag called release vx.y.z on github
2. [create sar file from all packages](https://github.com/HPI-SWA-Teaching/SWT16-Project-11/wiki/Create-Sar-File-from-multiple-Packages)
3. upload new release on github from tag
4. make screenshot of current ui for later presentation
5. create statistics
   - lines of code
      - git ls-files | xargs cat | wc -l
   - commits
      - git rev-list --count newCommitId ^oldCommitId

