1. Download and Install Git on Windows. Go to [Git Downloads](https://git-for-windows.github.io/)
2. Download and Install Putty for SSH
   Download these putty binaries using this [link](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
      puttygen.exe (a RSA and DSA key generation utility)
      plink.exe (a command-line interface to the PuTTY back ends)
      pageant.exe (an SSH authentication agent for PuTTY, PSCP, PSFTP, and Plink)
3. Generating SSH keys
   1. Create a folder (.ssh) in c:\Users\user folder to store your SSH private key.
      mkdir .ssh
   2. Run puttygen.exe and click generate. Copy the public key for pasting into OpenSSH authorized_keys file.
   3. Open SSH section in your Github Account and click on the New SSH button.
   4. Secure your private key with a strong key passphrase and save it in your .ssh folder
4. Setting up the SSH agent
   1. Add the key to pagent.exe
   2. Add plink.exe path in the environment variable
5. Test
   1. Go to folder in which plink.exe is downloaded and type plink.exe -v git@github.com in cmd.
   2. After that clone your repository and work with it.
      

