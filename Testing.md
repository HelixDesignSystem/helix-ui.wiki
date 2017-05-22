Some general comments:

1. WCT is very much biased toward working with the latest browser versions, and the current latest version also required Sun Java 8. I had trouble getting it to run at all on earlier java versions, and trouble getting Selenium to progress past starting the browser until updating to the latest firefox.
2. WCT seems to favor having your tests in .html files... which felt a little bit weird to me.
3. I was not able to get the a11ySuite to work, it just kept saying `a11ySuite is undefined`.
4. WCT uses Selenium, but very thinly, it seems that the actual tests run in the context of the browser, possibly through selenium's executeScript call.
5. Because of the above, referencing elements and testing clicks/other events, etc... happen within the browser scope. Which means you use those APIs, and the mouse events will be synthetic/programmatic.
6. WCT seems slightly biased toward polymer, but not overly so.

Things I didn't try, but would like to if we have more time:

1. Testing IE on windows
2. Testing using the browser exclusively instead of the WCT command line
3. Testing using scripts that aren't HTML scripts

Overall, I think this could be a viable replacement for Protractor in the Web Components project.