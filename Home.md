The Hellfire SecureBoot  -- a fork of <a href=https://github.com/prplfoundation/prpl-secure-boot>prplSecureBoot&trade;</a> --
implements a secure boot process to ensure "trusted execution", anchored to a
root-of-trust, in embedded connected devices that power the Internet of Things. The current version
is targed to Microchip Technology’s PIC32MZ microcontrollers.

We define a secure boot process as one that utilizes a cryptographic public key to verify signed code,
ensuring the authenticity (that it is provided by the vendor/manufacturer) and integrity (that it has
not been modified) of the "main code" (e.g., next-stage bootloader or Hellfire Hypervisor) prior to execution.
This main code must perform the same kind of verification for other applications creating a chain-of-trust.

The Hellfire SecureBoot, Hellfire Hypervisor and its related technologies are part of the Hellfire Project
and are available as open source under the ISC License (<a href=https://opensource.org/licenses/ISC>https://opensource.org/licenses/ISC</a>).


***
Table of Contents

1. [[Supported boards | https://github.com/hellfire-project/hellfire-secureboot/wiki/Supported-Boards]]
2. [[Building environment | https://github.com/hellfire-project/hellfire-secureboot/wiki/Building-Environment]]
3. [[Secure Bootloader for PIC32MZ (step-by-step demo) | https://github.com/hellfire-project/hellfire-secureboot/wiki/Secure-boot-for-PIC32MZ-using-Hellfire-Bootloader]]
