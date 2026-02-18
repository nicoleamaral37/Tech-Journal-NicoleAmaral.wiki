## How to install and configure Git on Ubuntu

### Install

    sudo apt update
    sudo apt install git -y

### Configure

    git config --global user.name "<name>"
    git config --global user.email "<email>"

### Change from HTTPS to SSH

````
git remote set-url origin git@github.com:nicoleamaral37/Tech-Journal-NicoleAmaral.git
````

## Troubleshooting

I struggled with finding the right path for my secure-ssh script