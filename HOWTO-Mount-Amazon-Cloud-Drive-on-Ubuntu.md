! source; https://github.com/yadayada/acd_cli

sudo apt-get install python3 python3-appdirs python3-dateutil python3-requests python3-sqlalchemy python3-pip

cd  ~
sudo pip3 install --upgrade git+https://github.com/yadayada/acd_cli.git

! initiating the "sync" process will launch lynx/etc shell browser to grab your oauth key from Amazon
acd_cli sync

vi ~/.cache/acd_cli/oauth_data

sudo addgroup elvie fuse

acd_cli upload -d -x 4 /media/tardis-x/media/TV /