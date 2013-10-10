Be careful after you got switched over to Google Apps when you log in on the [Gerrit website](https://gerrit.lsdev.sil.org). Several people had new Gerrit accounts created after they got switched over to Google Apps.

I'm not completely sure yet how this happened, but I think it happens when you're logged in on Google.com with your new Google Apps account and then log in to Gerrit. This will bring up the new user dialog asking for details, but by then it's already to late and a second account got created.

This is bad for several reasons: a) you won't be able to do anything with older changesets, b) it's confusing if there are several "John Doe"s when you try to assign a reviewer, c) deleting or merging the two accounts involves quite a bit of manual work since Gerrit doesn't yet have a function to delete/merge user accounts.

## So, after you got switched over to Google Apps, please do the following steps before you log in to Gerrit:

1.     go to google.com and sign in with your old (non google-apps) account
2.     go to https://gerrit.lsdev.sil.org and sign in
3.     on the Gerrit web page, click on your username at the top right of the page, Settings, Identities, or follow this link: https://gerrit.lsdev.sil.org/#/settings/web-identities
4.     click the "Link Another Identity" button
5.     this opens a page that looks like the sign in page. Before you do anything there, head over to google.com and sign out
6.     on google.com, sign in with your google apps account
7.     switch back to the https://gerrit.lsdev.sil.org/login/settings/web-identities?link page and click the "Sign in with a Google Account" link.
8.     You should end up with two Google Account identities showing on the Settings/Identities page (https://gerrit.lsdev.sil.org/#/settings/web-identities)
9.     In the future after you did these steps you can simply log in to Gerrit as you did in the past.
