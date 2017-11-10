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

## Visual Regression Testing

### System Requirements

1. **wget**
    * [Mac](https://stackoverflow.com/questions/33886917/how-to-install-wget-in-macos-capitan-sierra)
    * [CentOS](https://www.centos.org/forums/viewtopic.php?t=1151)
2. **java**
    * [Mac](https://gist.github.com/JeOam/a926dbb5145c4d0789c1)
    * [CentOS](https://gist.github.com/rjurney/7c855a0afa48777755d2)


### Introduction

This project utilizes [visual regression testing](https://github.com/mojoaxel/awesome-regression-testing#awesome-visual-regression-testing-), a technique that leverages before/after screenshot comparisons to validate that code is behaving as expected. The best introduction to understanding visual regression testing in helix-ui is to study the [previous art](https://github.com/rackerlabs/snappit-mocha-protractor/wiki) used in encore-ui, another component-based UI toolkit. [This project's visual regression system](https://github.com/rackerlabs/snappit-visual-regression) is derived as an off-shoot of the previous visual regression library (link provided previously), and focuses on making it easy to use in situations where the tech stack of your project doesn't align with the tech stack of the testing tool. This was a serious limitation present in the initial visual regression system written, and was the largest single factor in switching tools for this project.

**This project's visual regression system is entirely manual, e.g., a developer kicks off a visreg job locally.** This is only temporary as a more robust visual regression platform is developed.

### Setting Up

Running `yarn install` in the root of the helix-ui project will automatically navigate to the `test/` directory, and install the dependencies for the testing software. Running `yarn start` in the root of the helix-ui project will automatically start a selenium server in the background, and will stop running when you terminate the development server. It runs on port number `4444`.

**See**: What if `yarn run webdriver` fails? [Go to the FAQ](#faq)

#### Generate a screenshot catalog

**Note**: A github "Personal Access Token" is required to use this (it creates a *public repository by default* and pushes up your screenshots, as you, up to github). [More on github personal access tokens here](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/). When using this tool, your `github PAT` is saved to an ignored file, `.github-token`. It should be deleted (or updated) to prompt for another personal access token to use and save.

You can easily generate a visual catalog of your current branch. This is useful if you'd like to easily share the state of your app with another developer when working on new components or changing existing ones.

```shell
cd test/
yarn run visreg share
> ? Github Enterprise username? (your sso)
Checking connection to VPN... ✔
> ? github PAT ****************************************
```

The screenshot catalog will automatically be opened in a new tab in your default browser when it is finished.

#### Generating a before/after screenshot catalog

A special test command can be used to visually inspect the difference between your current branch (where you've introduced changes to less/js/html files) and another branch that serves as the baseline for the visual before/after comparison that's generated.

```shell
git checkout -b changing-less-files
# edit less file
# server re-renders the site
git commit -am "Changed styles"
cd test/
yarn run visreg
> ? Github Enterprise username? (your sso)
Checking connection to VPN... ✔
> ? branch (master)
> ? github PAT ****************************************
```

The screenshot diff will automatically be opened in a new tab in your default browser when it is finished.

# FAQ

#### What if I make a mistake entering my SSO?

Whatever you wrote there gets put into `test/bin/visreg.config.ts`. Edit that file and you should be set.

#### What if my github token is wrong or I enter the wrong one?

Whatever you entered for your github PAT gets written to `test/.github-token`. Delete or edit that to fix your problem.

#### What if `yarn run webdriver` fails?


##### platform check

If your system doesn't respond to:

```shell
platform_gecko='linux64'
platform_chrome='linux64'
[ `uname` == 'Darwin' ] && platform_gecko='macos' && platform_chrome='mac64'
```

then the selenium server artifacts we grab won't run on your system. Windows users: consider adding support for yourself in a pull request. Otherwise, send a message to the maintainers of this repo for help.


##### geckodriver

 - [not found on the PATH](https://github.com/seleniumhq/selenium/issues/2672)
 - [not up to date](https://github.com/rackerlabs/snappit-visual-regression/issues/new?title=Geckodriver%20is%20not%20running%20in%20my%20project&body=Sent%20from%20https://github.com/rackerlabs/helix-ui/wiki/Testing%23geckodriver)