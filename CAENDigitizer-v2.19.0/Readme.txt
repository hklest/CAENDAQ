    -----------------------------------------------------------------------------

                   --- CAEN SpA - Computing Systems Division ---

    -----------------------------------------------------------------------------

    CAENDigitizer Library

    Installation and Use Instructions

    -----------------------------------------------------------------------------

  
 The complete documentation can be found in the User's Manual on CAEN's web
 site at: https://www.caen.it.


 Content 
 -------

 Readme.txt         : This file.
 ReleaseNotes.txt   : Release Notes of the last software release.
 lib                : Directory containing the library binary file
                      and an install script.
 include            : Directory containing the relevant header files.
 samples            : Directory with five folders containing the source
                      code of examples that show how acquire with this
                      library (one example for Standard Firmware and one
                      for each DPP type) and a folder containig the
                      algorithms for x742 boards offline corrections.


 System Requirements
 -------------------
 - CAENComm (version 1.6 or greater)
 - Linux glibc (version 2.19 or greater)


 Installation notes
 ------------------
 
  - Go to the lib directory

  - Execute: 
      sh install               to install the 32bit version of the library 
      sh install_x64           to install the 64bit version of the library 
      sh install_arm64         to install the arm 64bit version of the library 


 Support
 ------

 For technical support, go to https://www.caen.it/mycaen/support/ (login and
 MyCAEN+ account required).

 If you don't have an account or want to update your old one, find the instructions
 at https://www.caen.it/support-services/getting-started-with-mycaen-portal/.
