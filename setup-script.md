    function installIt() {
      sudo apt-get -y install curl git
      #
      echo "Get Node PPA";
      curl -sL https://deb.nodesource.com/setup | sudo bash -
      #
      echo "Before install";
      sudo apt-get install -y build-essential;
      #
      echo "Now install NodeJs";
      sudo apt-get install -y nodejs;
      #
      echo "Prepare Firewall for Meteor";
      sudo ufw disable;
      sudo ufw allow 3000;
      sudo ufw enable;
      #
      echo "Install Meteor";
      curl https://install.meteor.com/ | sh
      #
      echo "Make a place";
      mkdir -p ~/projects;
      cd ~/projects;
      #
      echo "Get the project";
      git clone git@github.com:martinhbramwell/mantra-sample-blog-app.git;
      #
      cd mantra-sample-blog-app;
      npm install
      npm update
      npm install
      meteor update --release 1.3-beta.11;
      
      #
      npm install
    }

    if [[ ! -f ~/.ssh/id_rsa.pub ]]; then  
      echo -e "\n\nWhat is your email address?";
      read -r MYMAIL;
      ssh-keygen -t rsa -b 4096 -C "${MYMAIL}";
    else
      installIt;
    fi;

