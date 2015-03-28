##  Loading multiple resources at once 

in an SPA application you will have a kind of complex layout compared to standard html page, which means there will be parts of the page where they will not change on navigation and parts that will do, we call these parts Master page or Layout Page.

for the user it is all the same but for the Developer it is all different things to take care of

the problem we face here, is that suppose we have got Header, Footer and Navigation as the Layout parts, and we have got the main view which will change according to user interaction, so if user clicks on about, our team, etc... navigation link, only the main view area will change and not the earlier mentioned parts, for translation it makes sense to organize translation so there would be a translation file for each view to be loaded and translation file for Main Layout parts, this calls for the the need to load and use multiple translation files at the same time and some times it gets more complex that if we are using validation we also store common validation translation in another file, so we need to load that too.
