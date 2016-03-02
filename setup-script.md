    function prepare() {
      sudo apt-get -y install curl git
      #
      echo -e "\n\nGet Node PPA\n\n";
      curl -sL https://deb.nodesource.com/setup | sudo bash -
      #
      echo -e "\n\nBefore install\n\n";
      sudo apt-get install -y build-essential;
      #
      echo -e "\n\nNow install NodeJs\n\n";
      sudo apt-get install -y nodejs;
      sudo npm -g install npm@latest;
      #
      echo -e "\n\nPrepare Firewall for Meteor\n\n";
      sudo ufw disable;
      sudo ufw allow 3000;
      sudo ufw enable;
      #
      echo -e "\n\nInstall Meteor\n\n";
      curl https://install.meteor.com/ | sh
      #
      echo -e "\n\nMake a place\n\n";
      mkdir -p ~/projects;
      cd ~/projects;
      #
    }

    function install() {
      echo -e "\n\nGet the project\n\n";
      git clone git@github.com:martinhbramwell/mantra-sample-blog-app.git;
      #
      cd mantra-sample-blog-app;
      npm install;
      npm update;
      #
      meteor update --release 1.3-modules-beta.8;
    }

    if [[ ! -f ~/.ssh/id_rsa.pub ]]; then  
      echo -e "\n\nWhat is your email address?";
      read -r MYMAIL;
      ssh-keygen -t rsa -b 4096 -C "${MYMAIL}";
    else
      prepare;
      install;
    fi;
