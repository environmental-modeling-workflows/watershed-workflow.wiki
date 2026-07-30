This is for both users and developers...

# FAQ

**Q:** _When I run jupyter lab in the docker container, my tokens aren't recognized and I get prompted for a password or token._

**A:** For some reason, it seems that having jupyter lab servers open on the local system before starting the docker container can break the token processing.  Try closing any jupyter lab/notebook servers on the local system before starting the docker container's jupyter lab.

**Q:** _All of my downloads are failing with self-signed certificate errors._

**A:** First, try updating your `certifi` package via `mamba update certifi`.  If that doesn't work, it is likely you are a lab employee and your lab is managing certificates for you.  Frequently this does not play nicely with python-based packages, which don't detect the certificates.  First you have to find the certificates, which is likely OS and tool specific.  ORNL, for instance, uses Netskope, which places certificates in `/Library/Application\ Support/Netskope/STAgent/data/nscacert.pem`.  When you find the relevant pem file, place it in the following environment variables:

    export SSL_CERT_FILE=/Library/Application\ Support/Netskope/STAgent/data/nscacert.pem
    export REQUESTS_CA_BUNDLE=/Library/Application\ Support/Netskope/STAgent/data/nscacert.pem

Hopefully this does the trick!


# Release Process

See Release-Process

