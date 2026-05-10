# DEV SETUP
**1. Initial Setup**  
* **Xcode Command Line Tools:** `xcode-select --install`  
* **Homebrew:** `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

**2. Terminal**  
* **Switch from `zsh` to `bash`:** run `chsh -s /bin/bash`
* **Bash Configuration:** place `.bash_profile` in path `Users/arun`
* **Bash Profiles:** export/import `Arun.terminal`

**3. VIM**  
* **Install VIM:** run `brew install vim`
* **Use Brew VIM:** place this `export PATH="/opt/homebrew/bin:$PATH"` at the top of `.bash_profile`

**4. Git**  
* **Install Git:** run `brew install git`
* **Setup Token:** When prompt for password, **past the personal access token**
