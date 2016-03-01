    203  git clone git@github.com:martinhbramwell/mantra-sample-blog-app.git
    204  cd ..
    205  MYMAIL="martinhbramwell@gmail.com"
    206  ssh-keygen -t rsa -b 4096 -C "${MYMAIL}"
    207  cat .ssh/id_rsa.pub 
    208  cd projects/
    209  git clone git@github.com:martinhbramwell/mantra-sample-blog-app.git
    210  cd mantra-sample-blog-app/
    211  npm install
    212  npm update
    213  npm install
    214  curl https://install.meteor.com/ | sh
    215  meteor update --release 1.3-beta.11
    216  meteor
    217  history

    198  mkdir install
    199  cd install/
    200  curl -sL https://deb.nodesource.com/setup | sudo bash -
    201  sudo apt-get install nodejs
    202  sudo apt-get install build-essential
    203  npm -g install npm@latest
    204  sudo npm -g install npm@latest-2
    205  cd ..
    206  sudo ufw disable
    207  sudo ufw allow 3000
    208  sudo ufw enable
    209  sudo ufw status
    210  sudo ufw disable
    211  sudo ufw enable
