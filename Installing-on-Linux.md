Here are the steps taken to get a local copy of FixMyStreet running on Linux, Debian or Ubuntu. This doesn't include the setting up of a database.

    mkdir FixMyStreet
    cd FixMyStreet
    git clone --recursive https://github.com/mysociety/fixmystreet.git
    cd fixmystreet
    sudo xargs -a conf/packages.debian-squeeze+testing apt-get install
    # Or just packages.debian-squeeze if you don't want to use testing (which is only for ruby-compass).
    # You can install compass using "gem install compass" however you want to install ruby gems.
    bin/install_perl_modules
    bin/make-css
    cp conf/general.yml-example conf/general.yml
    # Edit conf/general.yml, changing BASE_URL to 'http://localhost:3000/'
    # and MAPIT_URL to 'http://localhost:3000/fakemapit/'
    bin/cron-wrapper ./script/fixmystreet_app_server.pl --fork
