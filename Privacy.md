Since version 2.3.0 of the SeqAn library (which lambda uses extensively) applications can check SeqAn servers for application updates, this includes stable lambda versions since `1.0.2` and experimental versions since `1.9.3`. The functionality helps getting new versions out to users faster by suggesting an update (if available). It is also used to inform application developers of new versions of the SeqAn library which means that applications ship with less bugs.

The process of checking for a new version happens when you start lambda, but at most once a day. This involves transmitting the following necessary information to the SeqAn server:
  * The lambda version used and the SeqAn version that lambda was built with.
  * Operating system type (Linux, macOS or BSD) and CPU type (32 or 64bit)

The server may count the total number of version requests and may also resolve them to geographical regions, however **IP-Addresses are not stored permanently and there is no form of user identification and no tracking whatsoever. Lambda collects nothing related to your use of lambda like selected options and of course also nothing regarding your files!** All of our source code is open so you can verify this.

**And this is completely optional** –– if you still feel uncomfortable with the version check, you may 
  * disable it at run-time simply by setting `lambda2 --version-check OFF subcommand ...`; or
  * rebuild lambda and specify `-DCMAKE_CXX_ARGS="-DSEQAN_VERSION_CHECK_OPT_IN=YES"` to change the default value of `--version-check` to `OFF`; or even
  * rebuild lambda and specify`-DCMAKE_CXX_ARGS="-DSEQAN_DISABLE_VERSION_CHECK=YES"` to completely remove all codepaths related to this feature.