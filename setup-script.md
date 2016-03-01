    function installIt() {
      sudo apt-get -y install curl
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
      #
      #
      #
    }

    if [[ ! -f ~/.ssh/id_rsa.pub ]]; then  
      MYMAIL="martinhbramwell@gmail.com";
      ssh-keygen -t rsa -b 4096 -C "${MYMAIL}";
      cat ~/.ssh/id_rsa.pub
      echo "Add that to GitHub SSH keys";
    else
      installIt;
    fi;

