# Setting up your Development Environment

## Prerequisites

1. Install a Node version manager
    * [`nodenv`](https://github.com/nodenv/nodenv#installation) (recommended)
    * [`nvm`](https://github.com/creationix/nvm#installation)
2. Install Node
    * From the root of the project, run...
        * **nodenv**: `nodenv install`
        * **nvm**: `nvm install $(cat .node-version)`
3. [Install `yarn`](https://yarnpkg.com/en/docs/install)


## Testing Requirements
1. **wget**
    * [Mac](https://stackoverflow.com/questions/33886917/how-to-install-wget-in-macos-capitan-sierra)
    * [CentOS](https://www.centos.org/forums/viewtopic.php?t=1151)
2. **java**
    * [Mac](https://gist.github.com/JeOam/a926dbb5145c4d0789c1)
    * [CentOS](https://gist.github.com/rjurney/7c855a0afa48777755d2)


## Configuring your Mac for Keyboard Navigation
Certain browsers use the Mac OS system settings to apply keyboard navigation accessibility. To enable full keyboard navigation, enable the Keyboard setting shown in the image below.

[[https://github.com/rackerlabs/helix-ui/blob/wiki-assets/MacOS-Keyboard-a11y.png|alt=MacOS keyboard settings]]
