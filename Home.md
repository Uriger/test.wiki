#Install a new python machine
_____________________

##Update the machine:
	sudo apt-get update
	sudo apt-get upgrade
##Install mongoDB
	sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
	echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
	sudo apt-get update
	sudo apt-get install mongodb-org=2.6.1 mongodb-org-server=2.6.1 mongodb-org-shell=2.6.1 mongodb-org-mongos=2.6.1 mongodb-org-tools=2.6.1
##Install python development
	sudo apt-get install python-dev
##Add necessary libraries 
        Pip - a tool for installing Python packages
		sudo apt-get install python-pip
        Pymongo -  a Python distribution containing tools for working with MongoDB
		sudo pip install pymongo
	###scrapy - a python scraping and web crawling framework.
		sudo apt-get install libxml2-dev libxslt1-dev python-dev
		sudo apt-get install lib32z1-dev
		sudo pip install lxml==3.1.2
		sudo pip install w3lib
		sudo pip install cssselect
		sudo pip install Scrapy
	###dateutil - provides powerful extensions to the standard datetime python module.
		sudo pip install python-dateutil
	###make - is a utility that automatically builds executable programs
		sudo apt-get install make
	###requests - HTTP library, written in Python.
		sudo pip install requests --upgrade
	###upgrade pip
		sudo easy_install -U pip
	###cherrypy - A Minimalist Python Web Framework.
		sudo pip install cherrypy
	###pytz - This library allows accurate and cross platform timezone calculations using Python.
		sudo pip install pytz
	###service identity
		sudo pip install service_identity
	###tcl8.5 - Tool Command Language toolkit
		sudo apt-get install tcl8.5
	###redis - is an open source, BSD licensed, advanced key-value cache and store
		sudo wget http://download.redis.io/redis-stable.tar.gz
		tar xvzf redis-stable.tar.gz
		cd redis-stable
		make
	scrapy-stats and scrapystatsbulk - updates for the get-events repository 
		sudo pip install git+https://github.com/GetEventsCo/getevents-data.git@Development 
		sudo pip install --upgrade git+https://github.com/GetEventsCo/getevents-data.git@Development
	cron configure log
		Open the file /etc/rsyslog.d/50-default.conf
		Find the line that starts with:
		#cron.*
		uncomment that line, save the file, and restart rsyslog:
		sudo service rsyslog restart
	xmltodict - Python module for XML
		sudo pip install xmltodict
		
	@@facebook python sdk
		download the latest facebook python skd - https://github.com/pythonforfacebook/facebook-sdk
		Then, in the correct library:
			sudo python setup.py install	
			
	hurry.filesize - A simple Python library for human readable file sizes (or anything sized in bytes).
		sudo pip install hurry.filesize
	mechanize - Stateful programmatic web browsing python module.
		sudo pip install mechanize
	ezodf - is a Python package to create new or open existing OpenDocumentFormat files
		sudo pip install ezodf	
		
##Pull the github projects
	sudo mkdir server -	in /home create the server directory
	sudo apt-get install git-core - install github
	sudo git clone https://github.com/GetEventsCo/data.getevents data.getevents - clone the data.getevents repo to /home/server/data.getevents
	sudo git checkout development - move to development branch (This is where all the python server is)
	sudo git clone https://github.com/GetEventsCo/getevents-data getevents-data - clone the getevents-data repo to /home/server/getevents-data
	sudo git checkout Development - move to development branch (This is where all the spiders are)

##cron jobs
	In the conf directory (ignored in github) create the scripts that correspond the following cron jobs:
	0 */2 * * * /home/server/data.getevents/conf/filter.sh - Events are gatherd constantly and saved in the events collection, filter checks all the mandatory data, adds missing fields and saves it in the uniqueevents collection.
	0,30 * * * *  /home/server/data.getevents/conf/dispatch.sh - Right after a spider finishes, a new spider should start. If, for some reason, it does not this mechanism makes sure that every 30 minutes all the spiders that should run are running and if not it invokes new spiders.
	10 5,9,17,23 * * *  /home/server/data.getevents/conf/sendBatches.sh - sending batches full of events to the getevents main server.
	20 0,2,4,6,8,10,12,14,16,18,20,22 * * *  /home/server/data.getevents/conf/removeProcessed.sh - Remove processed events in the events collection to make working on it quicker and faster.
	30 4 * * *  /home/server/data.getevents/conf/invokeEvvnt.sh - The evvnt spider is run once a day.
	*/2 * * * * /home/server/data.getevents/conf/checkAlive.sh - Making sure that the cherrypy webserver is alive.