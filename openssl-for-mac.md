### Issue while building libssh
```java
Mickde-MacBook-Pro:build micklin$ cmake ..
-- Could NOT find OpenSSL, try to set the path to OpenSSL root folder in the system variable OPENSSL_ROOT_DIR (missing:  OPENSSL_INCLUDE_DIR) 
-- Could NOT find NaCl (missing:  NACL_LIBRARIES NACL_INCLUDE_DIRS) 
-- Could NOT find ARGP (missing:  ARGP_LIBRARIES ARGP_INCLUDE_DIR) 
-- Could NOT find Doxygen (missing:  DOXYGEN_EXECUTABLE) 
```
### Solution
```java
brew install --force openssl
brew link --force openssl # get the openssl root path here 
echo 'export OPENSSL_ROOT_DIR="/usr/local/opt/openssl"' >> ~/.bash_profile
source ~/.bash_profile
cmake ..
```