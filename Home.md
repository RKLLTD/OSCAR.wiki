# Welcome to RKL's OSCAR wiki!

## How to Install OSCAR
https://github.com/scoophealth/SCOOP-doc/wiki/OSCAR-Setup-Guide

## OSCAR Manual
http://oscarmanual.org/

## Architecture Notes
http://simbioses.ca/wiki/doku.php?id=architecture

## OSCAR Maintenance Tips

###lock yourself out?
mysql> update security set b_LocalLockSet=0 where user_name='oscardoc';

###get rid of expiry
mysql> update security set b_ExpireSet=0 where user_name='oscardoc';

##Development Tips

###Marc Dumontier's Instructions on how to patch a feature commit for merging (Tested once for CDA Feaature)

1. login to gerrit [oscartools]
2. go to your commit
3. copy the download link in the top right for checkout
``git fetch ssh://username@source.oscartools.org:29418/oscar refs/changes/path/to/commit && git checkout FETCH_HEAD''
4. clone the repository, or if you have one already with no unsaved work, that's fine too
5. cd <my_repo>
6. git fetch ssh://username@source.oscartools.org:29418/oscar refs/changes/path/to/commit && git checkout FETCH_HEAD
7. git rebase -i origin/master
8. this will finish, or likely not, and you will have conflicts
9. git status
9.a. the last set of files are the ones with conflicts..so for example
``git add src/main/resources/oscar_mcmaster.properties'' #do this after editing the file and fixing the conflict
10. if you do that for all the files, and do a git status again, you shouldn't have anything left in that section
11. git rebase --continue
12. should say it successfully rebases it
13. then push to refs for code review again
``git push ssh://username@source.oscartools.org:29418/oscar HEAD:refs/changes/path/to/change''