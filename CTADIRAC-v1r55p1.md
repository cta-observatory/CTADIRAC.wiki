**CTADIRAC v1r55p1**
=================
The main change in this release is that it depends on DIRAC v7r0, which introduces several changes. Detailed informations can be found at https://github.com/DIRACGrid/DIRAC/wiki/DIRAC-v7r0.
The major change for the CTADIRAC client is that `Externals` and `Lcgbundle` packages are replaced by `DIRACOS` (https://github.com/DIRACGrid/DIRACOS). 
The supported platforms are SL6/CC7. Other linux platforms are regularly tested but no support is provided. 
Note that **MacOS is not supported anymore**.
For all platforms not supporting the native DIRAC client we recommend to use a docker or singularity container. An up-to-date singularity container with CTADIRAC v1r55p1 installed is available (see https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_Users_Guide#Run-the-CTADIRAC-singularity-container).
   `Using the CTADIRAC singularitycontainer <https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_Users_Guide#Run-the-CTADIRAC-singularity-container>`_    
Some DIRAC servers have been also migrated during this upgrade so that CTADIRAC client should be reconfigured (see below).

**Client update**
=================
For a fresh installation follow the usual procedure:
https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_Users_Guide#CTADIRAC-client-installation
To update an existing installation:

  `mv bashrc bashrc_backup`

  `(note that cshrc is not supported anymore)`

  `mv dirac-install.py  dirac-install_backup.py`

  `wget --no-check-certificate "https://github.com/DIRACGrid/DIRAC/raw/v7r0p7/Core/scripts/dirac-install.py"`

  `rm etc/dirac.cfg`

  `dirac-configure defaults-CTA.cfg`

  `python dirac-install.py -V CTA -v`
