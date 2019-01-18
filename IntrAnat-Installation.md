TODO
====

* Upload modified BrainVISA 4.6.1 somewhere
* Replace links in the BrainVISA installation section


Requirements
============

IntrAnat requires the installation of:
* **BrainVISA**: Version > 4.6.1
* **Matlab**: Requires a Matlab license to run SPM12 for MNI normalization
* **SPM12**: For MNI normalization and volume co-registration
* **ANTs**: For volume co-registration (optional)
* **FreeSurfer**: For importing the result of the FreeSurfer T1 MRI segmentation pipeline (optional)

Supported operating systems:
* **Ubuntu 16.04**: Reference for all the instructions below
* **CentOS 7**: 
  * For CentOS/Fedora/RHEL, similar packages are available for install using "sudo yum install" instead of "sudo apt install", but their name might have to be updated.
* **Other Linux distributions**: Might work but haven't been tested yet, the main limiting factor for portability being BrainVISA
* **Windows 10/WSL**: [Linux subsystem on Windows 10 / Ubuntu 16.04](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/)
  * Almost everything works just as with a Ubuntu 16.04, 
  * WSL cannot run Matlab, but Matlab can be installed on the Windows system
* **Windows 7 or 10**: 
  * Might work as well, but could not be tested at the moment these instructions were written, because BrainVISA 4.6 was not working properly on Windows. Should be tested again with more recent versions. 
  * Note that ANTs is not available 

Install Ubuntu packages
=======================

Instructions for Unbuntu 16.04.

Update your system:
```
sudo apt update
sudo apt dist-upgrade
```

FreeSurfer dependencies:
```
sudo apt install build-essential libjpeg62 libxss1 libgomp1 tcsh bc
```

ANTS dependencies:
```
sudo apt install cmake-curses-gui gcc g++ zlib1g-dev
```

BrainVISA/IntrAnat: 
```
sudo apt install libtinfo-dev libapt-pkg-dev git libav-tools mencoder libglm-dev 
wget http://ftp.br.debian.org/debian/pool/main/a/apt/libapt-pkg4.12_1.0.9.8.4_amd64.deb
dpkg -i libapt-pkg4.12_1.0.9.8.4_amd64.deb
rm libapt-pkg4.12_1.0.9.8.4_amd64.deb
```

Install IntrAnat
=================

Define installation directory:
```
mkdir $HOME/IntrAnat
export INTRANAT_INSTALL=$HOME/IntrAnat
```

Clone the GitHub repository:
```
cd $INTRANAT_INSTALL
git clone https://github.com/ftadel/IntrAnat
```

Checkout brainvisa_4.6 branch in the git repository:
```
cd $INTRANAT_INSTALL/IntrAnat/
git checkout --track origin/brainvisa_4.6
```

Install BrainVISA
=================

The current official version of BrainVISA (4.6.1) contains bugs in Anatomist that make IntrAnat interface unusable. We distribute temporarily a patched version of BrainVISA 4.6.1 on an alternate website, until the BrainVISA developers release a new version including these bug fixes.

Download BrainVISA 4.6.1:
* Ubuntu16:
```
cd $INTRANAT_INSTALL
wget -O brainvisa-4.6-install http://brainvisa.info/web/download/go.php?url=http://brainvisa.info/packages/4.6.1/linux64-glibc-2.23/brainvisa-installer/brainvisa_installer-4.6.1-linux64-glibc-2.23-online
```

* For other Linux distributions (eg. CentOS 7):
  * Get the Mandriva 2008 version: http://brainvisa.info/web/download/go.php?url=http://brainvisa.info/packages/4.6.1/linux64-glibc-2.6/brainvisa-installer/brainvisa_installer-4.6.1-linux64-glibc-2.6-online

* For Windows 10/WSL/Ubuntu 16:
  * Read the instructions on the BrainVISA installation page to prepare your system: [http://brainvisa.info/web/download.html#running-on-windows-10-ubuntu-shell](http://brainvisa.info/web/download.html#running-on-windows-10-ubuntu-shell)

Install BrainVISA
=================

Start the installer:
```
chmod u+x brainvisa-4.6-install
./brainvisa-4.6-install
```


  * Set the installation folder as $INTRANAT_INSTALL/brainvisa-4.6.0, but entering the absolute path (/home/USERNAME/IntrAnat/brainvisa-4.6.0)
  * Use the default options 
  * Specially for installations on Windows 10 WSL
   * Delete brainvisa/lib/libxcb* to avoid the errors "libxcb-dri3.so.0: undefined symbol: xcb_send_fd"
   * Delete additional duplicated libraries
   * > cd $INTRANAT_INSTALL/brainvisa-4.6.0/lib
   * > rm libxcb* libgcc_s* libpcre* libstdc++* libtinfo*
 * Set up epilepsy toolbox:
  * > ln -s $INTRANAT_INSTALL/IntrAnat/epilepsy-toolbox $INTRANAT_INSTALL/brainvisa-4.6.0/brainvisa/toolboxes/epilepsy
 * Add the electrode models:
  * > ln -s $INTRANAT_INSTALL/IntrAnat/electrode_models $INTRANAT_INSTALL/brainvisa-4.6.0/share/brainvisa-share-4.6/electrode_models
  * Alternative: Copy $INTRANAT_INSTALL/IntrAnat/electrode_models to $INTRANAT_INSTALL/brainvisa_db/ProtocolName/electrode_models
 * Start Brainvisa, set up and update the databases:
  * > mkdir $INTRANAT_INSTALL/brainvisa_db
  * > $INTRANAT_INSTALL/brainvisa-4.6.0/BrainVISA
  * In the window "Update databases", click on the button "Update", then close the figure
  * If you get the window "Welcome to BrainVISA" click on button "Open preferences", otherwise select menu "BrainVISA > Preferences"
  * In the "Databases" section, click on "Add", then select folder $INTRANAT_INSTALL/brainvisa_db, then click "OK"
  * Close BrainVISA
  * TODO: HOW TO DO THIS AUTOMATICALLY?
 * Add your freesurfer database: Read the help in BrainVISA's FreeSurfer toolbox
 
* Install Brainvisa 4.6: (Mandriva2018)
 * Install BrainVISA
 * Create links to IntrAnat
 * rm libgcc_s* libstdc++*
 * Install in brainvisa environment: jdcal, et_xmlfile, openpyxl
 
* Install additional packages in BrainVISA if necessary:
 * openpyxl:
  * cd $INTRANAT_INSTALL/
  * source $INTRANAT_INSTALL/brainvisa-4.6.0/bin/bv_env.sh $INTRANAT_INSTALL/brainvisa-4.6.0
  * wget https://files.pythonhosted.org/packages/d9/dd/5952829956827de7ff36eb70877fdffd6dbfacb670fae05eb7ccba52ace7/openpyxl-2.5.5.tar.gz
  * tar zxvf openpyxl-2.5.5.tar.gz
  * rm openpyxl-2.5.5.tar.gz
  * cd openpyxl-2.5.5/
  * python setup.py install
 * jdcal et_xmlfile 

* Variant: Get the SVN version of BrainVISA:
 * https://bioproj.extra.cea.fr/redmine/projects/brainvisa-axon/repository
 * https://bioproj.cea.fr: brainvisa / Soma2009
 * ftp://ftp.cea.fr/pub/dsv/anatomist/updates/4.6.0
 * svn export https://bioproj.extra.cea.fr/neurosvn/brainvisa/ --username=brainvisa
 * http://brainvisa.info/casa-distro
 
* Install FreeSurfer 6.0:
 * > cd $INTRANAT_INSTALL
 * > wget -O freesurfer.tgz ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/6.0.0/freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz
 * > tar zxvf freesurfer.tgz
 * > grep -q -F "FREESURFER_HOME=" ~/.bashrc || printf "\n# FREESURFER\nexport FREESURFER_HOME=$INTRANAT_INSTALL/freesurfer\nsource \$FREESURFER_HOME/SetUpFreeSurfer.sh\n" >> ~/.bashrc
 * > rm freesurfer.tgz
 * Get a license file for FreeSurfer (http://surfer.nmr.mgh.harvard.edu/registration.html) and save it in $INTRANAT_INSTALL/freesurfer/license.txt
  * > printf "francois.tadel@univ-grenoble-alpes.fr\n34309\n *COj3JXOXnbes\n FSCI/SECcEOfM" > $INTRANAT_INSTALL/freesurfer/license.txt

* Install ANTs 2.2.0:
 * > cd $INTRANAT_INSTALL
 * > wget -O ANTs.tgz https://github.com/stnava/ANTs/tarball/master
 * > tar zxvf ANTs.tgz
 * > rm ANTs.tgz
 * > mv ANTsX-ANTs* ANTs
 * > cd ANTs
 * > mkdir build
 * > cd build
 * > ccmake ../
  * Press "c" to configure, then "c" again
  * If no errors, press "g" to generate the make files
  * Full compilation instructions: https://github.com/ANTsX/ANTs/wiki/Compiling-ANTs-on-Linux-and-Mac-OS
  * Expect the compilation to last for a few hours
 * > make 
 * > grep -q -F "ANTSPATH=" ~/.bashrc || printf "\n# ANTs\nexport ANTSPATH=$INTRANAT_INSTALL/ANTs/build/bin/\nexport PATH=$INTRANAT_INSTALL/ANTs/Scripts:\$ANTSPATH:\$PATH\nexport ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS=4\n" >> ~/.bashrc

* Install MATLAB (any version):
 * Make sure it is in the system PATH
   
* Install SPM12:
 * > cd $INTRANAT_INSTALL
 * > wget http://www.fil.ion.ucl.ac.uk/spm/download/restricted/eldorado/spm12.zip
 * > unzip spm12.zip
 * > rm spm12.zip

* Set the program paths in BrainVISA:
 * Start BrainVISA: $INTRANAT_INSTALL/brainvisa-4.6.0/BrainVISA
 * Open menu BrainVISA > Preferences: Set SPM path to $INTRANAT_INSTALL/spm12
 * Close BrainVISA
 
* On Windows 10/WSL: (NEED MORE EXPLANATIONS)
 * MATLAB: 
  * The Linux version of MATLAB cannot be installed in the Ubuntu, install the Windows version and link matlab.exe inside the Ubuntu PATH
   * > sudo -s
   * > printf '#!/bin/bash\n/mnt/c/Program\ Files/MATLAB/R2017b/bin/matlab.exe -nodesktop -wait "$@"\nexit $?' > /usr/local/bin/matlab 
   * > chmod a+x /usr/local/bin/matlab
   * > CTRL+D
 * Accessing data:
  * Everything must be on the Linux drive: using a network drive connected via SSH to access the files in Matlab
  * > sudo vi /etc/ssh/sshd_config > Change the port to 2222 + edit all the options as in https://superuser.com/questions/1123552/how-to-ssh-into-wsl
  * > sudo service ssh start
  * On Windows: Install SFTP Net Drive: https://www.nsoftware.com/netdrive/sftp/
  * Connect to the drive: 
   * Server: 127.0.0.1:2222
   * Username/password: The authentication of your Ubuntu user
   * Drive letter: "L:"
  * TODO: EXPLAIN HOW TO CHANGE THE NETWORK DRIVE LETTER
 
* EDITS BRAINVISA:
 * brainvisa-4.6.0/python/brainvisa/processes.py, line 3454: if neuroConfig.brainvisaSysEnv and neuroConfig.brainvisaSysEnv.getVariables() is not None:
  * OR: Replace env.py with: ftp://ftp.cea.fr/pub/dsv/anatomist/updates/4.6.0/python/soma/env.py
  
* Create shortcuts:
 * > cd $INTRANAT_INSTALL
 * > printf "#!/bin/bash\nsource $INTRANAT_INSTALL/brainvisa-4.6.0/bin/bv_env.sh $INTRANAT_INSTALL/brainvisa-4.6.0\ncd IntrAnat\npython ImageImport.py" > ImageImport.sh
 * > printf "#!/bin/bash\nsource $INTRANAT_INSTALL/brainvisa-4.6.0/bin/bv_env.sh $INTRANAT_INSTALL/brainvisa-4.6.0\ncd IntrAnat\npython locateElectrodes.py" > locateElectrodes.sh
 * > printf "#!/bin/bash\nsource $INTRANAT_INSTALL/brainvisa-4.6.0/bin/bv_env.sh $INTRANAT_INSTALL/brainvisa-4.6.0\ncd IntrAnat\npython groupDisplay.py" > groupDisplay.sh
 * > chmod a+x *.sh
 

# OPTIONAL PROGRAMS

* Install MRIConvert:  (For DICOM>.nii conversion)
 * https://lcni.uoregon.edu/downloads/mriconvert
 * > cd $INTRANAT_INSTALL
 * > wget -O MRIConvert.tgz https://lcni.uoregon.edu/downloads/mriconvert/MRIConvert-2.1.0-x86_64-rhel.tar.gz/at_download/file
 * > tar zxvf MRIConvert.tgz
 * > rm MRIConvert.tgz
 * > cd MRIConvert-*
 * > chmod a+x install.sh
 * > sudo ./install.sh

 
START INTRANAT
==============
* Blind Mode: You won't have the display on the terminal of the comments of the different steps
 * > cd ~/IntrAnat
 * > ./ImageImport.sh
 * > ./locateElectrodes.sh
 * > ./groupDisplay.sh
* Seeing mode: Mandatory to run ANTs process or debug mode
 * > cd ~/IntrAnat
 * > source brainvisa-4.6.0/bin/bv_env.sh
 * > cd IntrAnat
 * > python ImageImport.py
 * Or all in one: cd ~/IntrAnat && source brainvisa-4.6.0/bin/bv_env.sh && cd IntrAnat && python ImageImport.py
* Set program paths:
 * Open ImageImport, go to the tab "Preferences"
 * Set path to SPM12: $INTRANAT_INSTALL/spm12
 * Set path to ANTs: $INTRANAT_INSTALL/ANTs-build
 * Set path to FreeSurfer: $INTRANAT_INSTALL/freesurfer (should be set automatically)
 * Click on button "Save preferences"
 
 
UPDATE
======
* Update IntrAnat from GitHub: 
 * > cd ~/IntrAnat/IntrAnat
 * > git pull
 
LAUSANNE 2008 PARCELLATION
==========================
* Install FSL
 * > sudo apt-get install neurodebian
 * > sudo apt-get update
 * > sudo apt-get install fsl-complete 
 * Optionnel:
  * sudo pip install nypipe
  * sudo pip install nibabel
  * sudo pip install networkx==1.11
 * Edit .bashrc, add: source /usr/share/fsl/5.0/etc/fslconf/fsl.sh
 
FTRACT TRANSFERT
================
* Get ftractTransfer code:
 * git clone ssh://git@gin11-git.ujf-grenoble.fr:211/ftract_dev/IntrAnat_Transfert.git
* Add missing packages to BrainVISA's python environment
 * $INTRANAT_INSTALL/brainvisa-4.6.0/bin/bv_env.sh $INTRANAT_INSTALL/brainvisa-4.6.0
 * Download pysftp 0.2.8 from: https://pypi.org/project/pysftp/0.2.8/#files
 * pip install pysftp-0.2.8.tar.gz
 

LAUSANNE 2008 PARCELLATION
==========================
* Install FSL
 * > sudo apt-get install neurodebian
 * > sudo apt-get update
 * > sudo apt-get install fsl-complete 
 * Optionnel:
  * sudo pip install nypipe
  * sudo pip install nibabel
  * sudo pip install networkx==1.11
 * Edit .bashrc, add: source /usr/share/fsl/5.0/etc/fslconf/fsl.sh
 Welcome to the IntrAnat wiki!
