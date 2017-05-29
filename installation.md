# metfark installation documentation

### Remote login to your Ubuntu Xenial server (with graphics-forwarding)

    ssh -X <ubuntu>@<metfark.met.no>

### Install tools

    sudo apt -y update

    sudo apt-get -y install git

    sudo apt -y install tcsh

    sudo apt -y install make

    sudo apt-get -y install gfortran

    sudo apt install -y devscripts
 
    sudo apt install -y gparted

    ### you need the following for the pre-relase:
    # sudo apt-get install -y libdatetime-perl
    # sudo apt-get install -y libxml-libxml-perl

Install emacs (and get rid of the default electric-indentation-mode):

     sudo apt-get install -y emacs

     echo "(when (fboundp 'electric-indent-mode) (electric-indent-mode -1))" >> ~/.emacs

Install `fimex`

    sudo add-apt-repository ppa:met-norway/fimex

    sudo apt-get update

    apt-cache search fimex

    sudo apt-get install -y libfimexf-dev libnetcdff-dev

Install perl library

     sudo apt-get install -y libcapture-tiny-perl

Optional, if you will make debian-packages (with self-testing):

    sudo apt-get -y install gdebi-core

    sudo apt-get -y install debhelper

### Generate any missing "locale" (optional)

This gets rid of annoying "locale" warnings.

    sudo locale-gen "nb_NO.UTF-8"

    # sudo locale-gen "en_US.UTF-8"

### Make `/metfark` directory

    sudo mkdir /metfark

    sudo chmod a+rwx /metfark


### Optional, mount a new partition (`/dev/vdb1`) on `/metfark`

Create a new partition on your unformatted disk:

    sudo gparted

Select your unformatted device (`/dev/vdb1`) and create the new partition:
   1.  device > create partition table -> apply (msdos)
   2.  create partition (press "icon with pluss" -> Add)
   3.  Apply all operations (press "icon with tick" -> Apply -> Close)
   4.  "Gparted menu" -> Quit

Mount `/dev/vdb1` on `/metfark`:

    sudo su
    
    echo "/dev/vdb1 /metfark ext4 defaults 0 0" >>  /etc/fstab

    mount /metfark

    chmod a+rwx /metfark

Kill the `sudo su` shell:

    Ctrl + d


### Clone the **metfark** source to the `/metfark` partition

    cd /metfark

    git clone https://github.com/FrankThomasTveter/metfark 

### Compile the **metfark** code

    cd metfark/metfark;make

    cd fark;perl Makefile.PL; make clean; perl Makefile.PL; make

    sudo make install

Optional, if you want to create and install debian packages (you still need to do `sudo make install`):

    debuild -i -us -uc -b

    sudo gdebi -n ../metfark_0.10-1_amd64.deb

### Optional, uninstall apache2 (and dependencies)

    sudo apt-get remove -y --purge  `sudo dpkg --get-selections | grep apache | cut -f 1`

    sudo apt autoremove -y

    whereis apache2

### install apache2

    sudo su

    sudo dpkg --configure -a

    sudo apt-get -y install apache2

    sudo mkdir /var/www/cgi-bin  

    cd /etc/apache2/
    
    ls

    cd sites-enabled/

    # emacs 000-default.conf
    perl -pi -w -e 's|DocumentRoot \/var\/www\/html
    |DocumentRoot \/var\/www\/html
            ScriptAlias \"\/metfark\/cgi-bin\/\" \"\/var\/www\/cgi-bin\/metfark\/\"
            <Directory \"\/var\/www\/cgi-bin\/metfark\/\">
               AllowOverride None
               Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
               Require all granted
            </Directory>

            #### Allow CORS-access (access from any client): 
            Header set Access-Control-Allow-Origin \"*\"
    |g;' 000-default.conf
    

    # save and exit emacs:
    # Ctrl+s  Ctrl+x


    ### Add "Header" module if you are using CORS access: 
    cd /etc/apache2/mods-available/; a2enmod headers

    ln -s /etc/apache2/mods-available/cgid.load /etc/apache2/mods-enabled/

    ln -s /etc/apache2/mods-available/cgid.conf /etc/apache2/mods-enabled/

    #ls -l /etc/apache2/mods-enabled/ | grep cgi

    apachectl -t  

    tail -f /var/log/apache2/error.log

    Ctrl + c

### Optional, add mod_perl (does not work...)

    sudo apt-get -y install libapache2-mod-perl2
   
    # sudo apt install aptitude

    # sudo aptitude install libapache2-mod-perl2

    ### Add mod_perl

    cat << EOF >> /etc/apache2/conf-available/mod_perl.conf 

    PerlSwitches -w
    PerlSwitches -T

    Alias /metfark/cgi-bin/ /var/www/cgi-bin/metfark/
    <Directory /var/www/cgi-bin/metfark/>
        AddHandler perl-script .cgi .pl
        PerlResponseHandler ModPerl::PerlRun
        PerlOptions +ParseHeaders
        Options +ExecCGI
    </Directory>

    <Location /perl-status>
        SetHandler perl-script
        PerlResponseHandler Apache2::Status
        Require ip 127.0.0.1 10.0.0.0/24
    </Location>
    EOF

    a2enconf mod_perl  
    # make mod_perl work for code that is not thread-safe (just in case)
    a2dismod mpm_event
    a2enmod mpm_prefork

### Kill the `sudo su` shell:

    Ctrl + d

### Move the html and cgi-bin code to their dedicated directories

    cd /metfark/metfark
    sudo mv html/metfark     /var/www/html  
    sudo mv cgi-bin/metfark  /var/www/cgi-bin  

### (Re)start apache2 webserver

    sudo service apache2 restart

The apache2 webserver should now be running and available under your [localhost](http://localhost/index.html).

### Test your installation

[local demonstration](http://localhost/metfark/index.html)

Check apache2 error-messages:

    tail -f /var/log/apache2/error.log  
    Ctrl+c

Run server-scripts offline:

    cd /var/www/cgi-bin/metfark
    ./fark_exp
    ./fark_scan

Check access to "dummy" webpage:     

     sudo apt-get -y install firefox  
     firefox localhost/metfark/cgi-bin/test.pl

Check browser client errors in Firefox Web-Konsole: `Ctrl+shift+K`
