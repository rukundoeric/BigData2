### Step 1: Docker Installation
- Got to here: https://docs.docker.com/desktop/setup/install/mac-install/ and try to follow the instructions to install docker if you don't have it.
- The Open docker Desktop on your machine

### Step 2: Hadoop setup 
- Go anywhere in machine.  `cd ~/Documents` and create a directory for your project. maybe call it "BigData". `mkdir BigData`.
- Open that directory with any of your coding editor. `vscode` or `intelJ` etc.
- Inside your editor, create these files. 
  - `docker-compose.yml` docker-compose.yml
  - `hadoop.env` hadoop.env
- After that execute `docker-compose down && docker-compose up -d` to start all the containers