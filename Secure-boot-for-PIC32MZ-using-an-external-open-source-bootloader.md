
# Install the dependencies

```bash
apt-get install git
apt-get install make
apt-get install gcc
apt-get install libssl-dev
```

# Obtain the prplSecureBoot source code

```bash
git clone https://github.com/prplfoundation/prpl-secure-boot
```

The prpl-secure-boot directory should be created. Then, checkout the master branch. 

```bash
cd prpl-secure-boot
git checkout master
```

# Build prplSecureBoot tools

```bash
make && make test
```

Add prpl-secure-boot/bin to user PATH.

# Generate the pair of keys:

First, generate the keys. For example:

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

Then, export the public key to be used as root key within the bootloader.

```bash
gen_rootkey public_key.pem > rootkey.h
```

# Obtain the PIC32-avrdude-bootloader source code

```bash
git clone https://github.com/mvneves/PIC32-avrdude-bootloader
```

The PIC32-avrdude-bootloader directory should be created. Then, checkout the secureboot branch. 

```bash
cd PIC32-avrdude-bootloader
git checkout secureboot
```

# Build the bootloader in secure mode


Copy rootkey.h file to the bootloader directory:

```bash
cp rootkey.h PIC32-avrdude-bootloader/bootloaders/secureboot/
```

Build the bootloader (for now, we only support Microchip PIC32MZ Starter Kit):
```bash
cd PIC32-avrdude-bootloader/bootloaders
make  microchip-eth-sk-uart-secureboot
ls Microchip_Eth_Starter_Kit_UART_SecureBoot.hex
```

The resulting bootloader image will be at **Microchip_Eth_Starter_Kit_UART_SecureBoot.hex**
Use the MPLAB IPE tool to flash the 

