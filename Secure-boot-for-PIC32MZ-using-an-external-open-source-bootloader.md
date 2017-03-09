
# Install the dependencies

```bash
apt-get install git
apt-get install make
apt-get install gcc
apt-get install libssl-dev
```

# Obtaining the prplSecureBoot source code

```bash
git clone https://github.com/prplfoundation/prpl-secure-boot
```

The prpl-secure-boot directory should be created. Then, checkout the master branch. 

```bash
cd prpl-secure-boot
git checkout master
```

# Build and install the prplSecureBoot tools

```bash
make && make test
```

Add prpl-secure-boot/bin to user PATH.

# Generate the pair of keys:

Example:

```bash
gen_keypair 
Generating RSA private key ...
.....................+++
................................+++
Extracting RSA public key ...
writing RSA key
Changing file permission ...
RSA keypair sucessfully generated:
-rw------- 1 veiga veiga 1704 Mar  9 03:54 private_key.pem
-rw-rw-r-- 1 veiga veiga  451 Mar  9 03:54 public_key.pem
```


