Welcome to the Windows10-OpenSSH wiki!

1. Download OpenSSH client and server from Microsoft's PowerShell repository located at https://github.com/PowerShell/Win32-OpenSSH/releases/tag/v7.6.1.0p1-Beta 

2. Retrieve the contents in the zip file to "C:\Program Files\OpenSSH" directory

3. Optionally Install SSH daemon by executing the following command. 
`powershell.exe  -ExecutionPolicy Bypass -File "C:\Program Files\OpenSSH\install-sshd.ps1"`

`**[SC] SetServiceObjectSecurity SUCCESS**`

`**sshd and ssh-agent services successfully installed**`

4. Type ssh from the directory to see the usage for secure shell
`C:\Program Files\OpenSSH> ./ssh`
`usage: ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-b bind_address] [-c cipher_spec]`
           `[-D [bind_address:]port] [-E log_file] [-e escape_char]`
           `[-F configfile] [-I pkcs11] [-i identity_file]`
           `[-J [user@]host[:port]] [-L address] [-l login_name] [-m mac_spec]`
           `[-O ctl_cmd] [-o option] [-p port] [-Q query_option] [-R address]`
           `[-S ctl_path] [-W host:port] [-w local_tun[:remote_tun]]`
           `destination [command]`

5. Place the private key (the *.pem file) in the same folder where "**ssh.exe**" resides 

6. Using windows file explorer, right-click on the file and ensure that only the logged in user has read-only permissions, effectively setting *nix equivalent file permission of '400'

7. Type `ssh -i "keypairfile.pem" default-user@fqdnOfHost`

in my case I'm trying to log on to the Amazon Linux Machine Image (AMI), and lo and behold 

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|

`https://aws.amazon.com/amazon-linux-ami/2017.09-release-notes/`
`8 package(s) needed for security, out of 13 available`
`Run "sudo yum update" to apply all updates.`

