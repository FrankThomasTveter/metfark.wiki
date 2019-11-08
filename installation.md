# metfark installation documentation

[Compile the metfark code](#compile-the-metfark-code)  
[Re-install metfark](#re-install-metfark)  

### Remote login
Remote login to your Ubuntu Xenial server (with graphics-forwarding)

    ssh -X <ubuntu>@<metfark.met.no>

### Install tools

    sudo apt -y update

    sudo apt-get -y install git

    sudo apt -y install tcsh

    sudo apt -y install make

    sudo apt-get -y install gfortran

    sudo apt install -y devscripts
 
    sudo apt install -y gparted

    sudo apt-get install -y libnetcdff-dev

    sudo apt-get install -y nfs-common 

    sudo apt-get install -y imagemagic   ### display tool...

    sudo apt install -y eog

Install emacs (and get rid of the default "helpful" default modes):

     sudo apt-get install -y emacs

     sudo apt-get -y install dbus-x11

     sudo apt-get -y install libcanberra-gtk-module  libcanberra-gtk3-module

     echo "(when (fboundp 'electric-indent-mode) (electric-indent-mode -1))" >> ~/.emacs
     echo "(setq search-whitespace-regexp nil)" >> ~/.emacs

Install `fimex`

    # sudo add-apt-repository -y ppa:met-norway/fimex
    # sudo apt-get update
    # apt-cache search fimex
    # sudo apt-get install -y libnetcdff-dev

Install perl library

    sudo apt-get install -y libcapture-tiny-perl

    # sudo apt-get install -y libdatetime-perl

    sudo apt-get install -y libxml-libxml-perl

    sudo apt-get install -y libfile-touch-perl 

    sudo apt-get install -y perl-tk

    sudo apt-get install -y libfile-copy-recursive-perl

    sudo apt-get install -y liburi-encode-perl

    sudo apt-get install -y r-base-core

    sudo apt-get install libdigest-md5-file-perl

Optional, if you will make debian-packages (with self-testing):

    sudo apt-get -y install gdebi-core

    sudo apt-get -y install debhelper

### Missing locale
Generate any missing "locale" (optional)

This gets rid of annoying "locale" warnings.

    sudo locale-gen "nb_NO.UTF-8"

    # sudo locale-gen "en_US.UTF-8"

### Make metfark directory

    sudo mkdir /metfark

    sudo chmod a+rwx /metfark


### Mount partition 

Mount new partition (`/dev/vdb1`) on `/metfark`. 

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

Other /etc/fstab mounts:

    nfs-int-gw-b.met.no:/lustre/storeB/users/      /lustre/storeB/users    nfs _netdev,ro,tcp,sloppy,soft,nfsvers=3,auto 0 0
    nfs-int-gw-b.met.no:/lustre/storeB/project/    /lustre/storeB/project  nfs _netdev,ro,tcp,sloppy,soft,nfsvers=3,auto 0 0
    nfs-int-gw-b.met.no:/lustre/storeB/immutable/  /lustre/storeB/immutable  nfs _netdev,ro,tcp,sloppy,soft,nfsvers=3,auto 0 0
    nfs-int-gw-b.met.no:/lustre/storeA/project/nwp/fark    /lustre/storeA/project/nwp/fark   nfs   _netdev,rw,udp,intr,vers=3,rsize=8192,wsize=8192


      mkdir -p /lustre/storeB/users /lustre/storeB/project /lustre/storeB/immutable /lustre/storeA/project/nwp/fark 
      chmod a+wx /lustre/storeB/users /lustre/storeB/project /lustre/storeB/immutable /lustre/storeA/project/nwp/fark 


Kill the `sudo su` shell:

    Ctrl + d


### Clone the **metfark** source to the `/metfark` partition *******

    cd /metfark

    git clone https://github.com/FrankThomasTveter/metfark

### Update source code

    #  Installation stores config files at "/metfark/config" and not "/elysium/metfark"
    perl -pi -w -e 's|elysium/metfark|metfark/config|g;' metfark/src/fark/lib/farkdir.pm
    perl -pi -w -e 's|elysium|metfark|g;' metfark/src/fark/lib/farkdir.pm

    # installation uses remote shells
    # perl -pi -W -e 's/fark_/rsh_/g;' metfark/html/js/*.js

### Compile the **metfark** code

    cd metfark/src;make

    cd fark;perl Makefile.PL; make clean; perl Makefile.PL; make

    sudo make install

    sudo updatedb    # update "locate" database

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

    perl -pi -w -e 's|Timeout 3000|Timeout 86400|g;' apache2.conf

    cd sites-enabled/

    # emacs 000-default.conf
    perl -pi -w -e 's|DocumentRoot \/var\/www\/html
    |DocumentRoot \/var\/www\/html
            ScriptAlias \"\/cgi-bin\/\" \"\/var\/www\/cgi-bin\/\"
            <Directory \"\/var\/www\/cgi-bin\/\">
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

### Optional, add user with give uid

    sudo useradd -u 65538 fark
    sudo addgroup -gid 65538 metfark 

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
    sudo mkdir -p /var/www/html /var/www/cgi-bin 
    sudo cp -prd html/*     /var/www/html  
    sudo cp -prd cgi-bin/*  /var/www/cgi-bin
    sudo mkdir /metfark/config /metfark/config/splus
    sudo cp -prd /metfark/metfark/splus/*    /metfark/config/splus
    cd /metfark/config
    sudo mkdir -auto  coloc  fill  index  lock  log  mod  obs  old  plot  reg  use

### (Re)start apache2 webserver

    sudo service apache2 restart

    service apache2 status

    nmap -p 80 pc4804.pc.met.no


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

### Install R-packages

     cd /metfark/metfark/R
     sudo R
     install.packages('farkRPackage_0.2.0.tar.gz', repos=NULL)
     install.packages("knitr")    ### so that u can rebuild farkRPackage
     q()
     n

### Re-build farkRPackage

     cd /metfar/metfark/R/
     R CMD build farkRPackage 
     sudo R -e 'install.packages("farkRPackage_0.2.0.tar.gz", repos=NULL)' 
     Rscript --vanilla splus/synop test.table output/test/

### Re-install **metfark**

    cd /metfark

    rm -rf metfark.old; mv metfark metfark.old

    git clone https://github.com/FrankThomasTveter/metfark 

    cd metfark/src/fark;./run.sh

    cd ../../;

    sudo rm -rf /var/www/html/metfark;    sudo mv html     /var/www/html/metfark

    sudo rm -rf /var/www/cgi-bin/metfark; sudo mv cgi-bin  /var/www/cgi-bin/metfark

    cd /var/www/cgi-bin/metfark; ./fark_init.pl

    sudo service apache2 restart

### Notes on local **metfark** installation
If you can not run root commands (sudo), and have to run the scripts offline from the command line, you must install **metfark** locally. Your commands are then typically:

    git clone https://github.com/FrankThomasTveter/metfark 

    cd metfark/src/;make

    cd fark;perl Makefile.PL; make clean; perl Makefile.PL; make

To execute your `offline.pl` script, perl needs to know where the **metfark** system files can be found:

       fark/farkdata.pm 
       fark/farkdir.pm 
       fark/fark.pm 
       auto/fark/fark.so

Use `perl -V` to see the default perl library search directories that perl will search for these files.
You may specify additional perl library search directories using a `use lib` statement in your script, for instance:

      #!/usr/bin/perl
      #
      use 5.006;
      use lib '/tmp/build_ee1ebcc2df7a4ead15b8692674cde431/metfark/src/fark/perl/blib';
      use fark::fark;
      ...

Several `use lib` statements can be used. Perl expects to find the directory `fark/`, that contains the file `fark.pm`, in one of the perl library search directories. 

### Notes on local gfortran installation

If you have a local **gfortran** installation, perl will need to know the path to the gfortran library file, typically named `libgfortran.a` or `libgfortran.so`, before it creates the **metfark** object. If **metfark** is compiled without this information, you will typically get a warning of the type 

      cd fark/perl;perl Makefile.PL; make clean; perl Makefile.PL; make
      ...
      Warning (mostly harmless): No library found for -lgfortran 
      ...

If you ignore this warning and try to execute the `offline.pl` script, perl will abort saying 

      fark.so: undefined symbol: _gfortran_st_open

To fix this you should try to specify the directory where the gfortran library resides in a `-L/full/path/` statement in the `LIBS` variable in the `metfark/src/fark/Makefile.PL` file before re-compiling **metfark** in `metfark/src/fark`:

      make clean; perl Makefile.PL; make

### Location of **metfark** system files
In a standard **metfark** installation, the perl library search directories are

      perl -V
      ...
      @INC:
      /etc/perl
      /usr/local/lib/x86_64-linux-gnu/perl/5.22.1
      /usr/local/share/perl/5.22.1
      /usr/lib/x86_64-linux-gnu/perl5/5.22
      /usr/share/perl5
      /usr/lib/x86_64-linux-gnu/perl/5.22
      /usr/share/perl/5.22
      /usr/local/lib/site_perl
      /usr/lib/x86_64-linux-gnu/perl-base
      .

The **metfark** system files are located at:

      /usr/local/lib/x86_64-linux-gnu/perl/5.22.1/fark/farkdata.pm
      /usr/local/lib/x86_64-linux-gnu/perl/5.22.1/fark/farkdir.pm
      /usr/local/lib/x86_64-linux-gnu/perl/5.22.1/fark/fark.pm
      /usr/local/lib/x86_64-linux-gnu/perl/5.22.1/auto/fark/fark.so
      /usr/local/lib/x86_64-linux-gnu/perl/5.22.1/fark/Api.pm

Note that **metfark** system files are here located in the perl library search directory `/usr/local/lib/x86_64-linux-gnu/perl/5.22.1`.

### generating ssh-key for www-data

      sudo mkdir /var/www/.ssh
      sudo chown  www-data /var/www/.ssh
      sudo -u www-data ssh-keygen

Copy public key to remote server for passwordless login:

      ## ssh-copy-id user@remote # will not work unless you log in as www-data...
      cat /var/www/.ssh/id_rsa.pub | ssh user@remote 'cat >> .ssh/authorized_keys'
      sudo -u www-data ssh user@remote

Crontab entries:

      #m h    dom mon       dow command
      0   2  *   *         *   ( wget --tries=1 -O  /metfark/log/fark_daily.log 'http://fark.met.no/cgi-bin/fark_exec.pl?root=exec.cfg&cron=daily' > /metfark/log/cron_daily.log 2>&1)
      0   3  *   *         6   ( wget --tries=1 -O  /metfark/log/fark_weekly.log 'http://fark.met.no/cgi-bin/fark_exec.pl?root=exec.cfg&cron=weekly' > /metfark/log/cron_weekly.log 2>&1)
      0   4  1   *         *   ( wget --tries=1 -O  /metfark/log/fark_monthly.log 'http://fark.met.no/cgi-bin/fark_exec.pl?root=exec.cfg&cron=monthly' > /metfark/log/cron_monthly.log 2>&1)
      0   5  1   1,4,7,10  *   ( wget --tries=1 -O  /metfark/log/fark_quarterly.log 'http://fark.met.no/cgi-bin/fark_exec.pl?root=exec.cfg&cron=quarterly' > /metfark/log/cron_quarterly.log 2>&1 )


### Installing new eccodes (not used due to inferior performance)

      sudo apt install cmake

      mkdir -P /metfark/src/metfark/libeccodes/build; cd /metfark/src/metfark/libeccodes/build

      wget "https://software.ecmwf.int/wiki/download/attachments/45757960/eccodes-2.7.0-Source.tar.gz?api=v2" -O eccodes-2.7.0-Source.tar.gz

      gunzip eccodes-2.7.0-Source.tar.gz

      tar xvf eccodes-2.7.0-Source.tar

      cmake -DCMAKE_INSTALL_PREFIX=/metfark/src/metfark/libeccodes -DBUILD_SHARED_LIBS=BOTH eccodes-2.7.0-Source 

      make

      ctest

      make install

