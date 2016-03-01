    sudo apt-get -y install curl
    #
    echo "Get Node PPA";
    curl -sL https://deb.nodesource.com/setup | sudo bash -
    #
    echo "Before install";
    sudo apt-get install -y build-essential
    #
    echo "Now install NodeJs";
    sudo apt-get install -y nodejs



