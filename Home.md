Welcome to the MakingUrCodeCitable wiki!

At first you must know this information about citation:

WHAT IS CITATION?

A "citation" is the way you tell your readers that certain material in your work came from another source. It also gives your readers the information necessary to find that source again, including:

* information about the author
* the title of the work
* the name and location of the company that published your copy of the source
* the date your copy was published
* the page numbers of the material you are borrowing

WHY SHOULD I CITE SOURCES?

Giving credit to the original author by citing sources is the only way to use other people's work without plagiarizing. But there are a number of other reasons to cite sources:

* citations are extremely helpful to anyone who wants to find out more about your ideas and where they came from
* not all sources are good or right -- your own ideas may often be more accurate or interesting than those of your sources. Proper citation will keep you from taking the rap for someone else's bad ideas
* citing sources shows the amount of research you've done
* citing sources strengthens your work by lending outside support to your ideas

DOESN'T CITING SOURCES MAKE MY WORK SEEM LESS ORIGINAL?

Not at all. On the contrary, citing sources actually helps your reader distinguish your ideas from those of your sources. This will actually emphasize the originality of your own work.

WHEN DO I NEED TO CITE?

Whenever you borrow words or ideas, you need to acknowledge their source. The following situations almost always require citation:

* whenever you use quotes
* whenever you paraphrase
* whenever you use an idea that someone else has already expressed
* whenever you make specific reference to the work of another
* whenever someone else's work has been critical in developing your own ideas.

So if you are a researcher writing software, this guide will show you how to make the work you share on GitHub citable by archiving one of your GitHub repositories and assigning a DOI with the data archiving tool Zenodo.

What is DOI?

A digital object identifier (DOI) is a unique alphanumeric string assigned by a registration agency (the International DOI Foundation) to identify content and provide a persistent link to its location on the Internet. The publisher assigns a DOI when your article is published and made available electronically.
Researchers suggest that DOI to makes something "citable". Digital Object Identifiers (DOI) are the backbone of the academic reference and metrics system.

What is Zenodo?

Zenodo is a new repository for research results that came online this May. It is the child of the Openair initiative, a European portal for open access research.
Zenodo is an open repository for scientific data based at CERN in Swizerland. Zenodo facilitates researchers to share and preserve any research outputs in any size, any format and from any science. Zenodo also mints DOIs.

Setup:

* Sign up for zenodo
* Log in and go your profile
* Click personal access tokens and grab one.
Then add the following line to your profile. You can also pass this explicitly to every function, but exposing the token will compromise your account.

Choose your repository:

Repositories are the most basic element of GitHub. They’re easiest to imagine as your project’s folder. The first step in creating a DOI is to select the repository you want to archive in Zenodo. To do so, head over to your profile and click the Repositories tab.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUU2t2LXkxNkxxSVU)

Login to Zenodo:

Next, head over to Zenodo and click the Sign In button at the top right of the page, which gives you an option to login with your GitHub account.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUd1p3UU9wOTUzUU0)

Zenodo will redirect you back to GitHub to ask for your permission to share your email address and the ability to configure webhooks on your repositories. Go ahead and click Authorize application to give Zenodo the permissions it needs.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiULUtKVFQxSTRDWWM)

Pick the repository you want to archive:

At this point, you’ve authorized Zenodo to configure the repository webhooks needed to allow for archiving and DOI-issuing. To enable this functionality, simply click the On toggle button next to your repository (in this case My-Awesome-Science-Software).

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUY3l2VFJUeHZUanM)

Check repository settings:

By enabling archiving in Zenodo, you have set up a new webhook on your repository. Click the settings icon  in your repository, and then click ‘Webhooks & Services’ in the left-hand menu. You should see something like the image below, which shows a new webhook configured to send messages to Zenodo.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUNkpxOUMxTEMxVTQ)

Create a new release:

By default, Zenodo takes an archive of your GitHub repository each time you create a new Release. To test this out, head back to the main repository view and click on the releases header item.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUZEZMTVl3czdSb1E)

Unless you’ve created releases for this repository before, you will be asked to Create a new release. Go ahead and click this button and fill in the new release form.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUcGNHVnFJNkNRZXM)
![](https://drive.google.com/open?id=0Bz6vFX1vBdiUVmd6RF9oTnFtNDg)

If this is the first release of your code then you should give it a version number of 1.0. Fill in any release notes and click the Publish release button.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUNGJ3RmZTTEJMZTA)

Checking everything has worked:

Creating a new release will trigger Zenodo into archiving your repository. You can confirm that this process took place by click the Upload tab in your Zenodo profile. You should see a new upload in the right-hand panel.

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUdE96dnNVV2d6ck0)

Minting a DOI:

Before Zenodo can issue a DOI for your repository, you will need to provide some information about the GitHub repo that you’ve just archived.

Once you’re happy with the description of your software, click the Submit button at the bottom of the Zenodo form, and voilà, you’ve just made a shiny new DOI for your GitHub repo!

![](https://drive.google.com/open?id=0Bz6vFX1vBdiUVEV6cXc1MkFmbUU)

Finishing up:

Back on your Zenodo GitHub page you should now see your repository listed with a shiny new badge showing your new DOI!

![](https://drive.google.com/open?id=0Bz6vFX1vBdiURDdzZnl1aUt1R2c)