### SSH Protocol

1. What is the Secure Shell (SSH) Protocol?

    - Secure Shell Protocol (SSH) is a network communication protocol that enables two computers to communicate and share data (remote login). Provides several alternatives options for strong authentication, communication security and integrity with strong encryption. A secure alternative to non-protected login protocols(telnet and rlogin) and insecure file transfer methods (FTP).

2. What are the typical uses of the SSH protocol?

    - Provide secure access for users and automated processes.
    - Intercative and automated file transfers.
    - Issueing remote commands.
    - Manage network infrastructure and other mission-critical system components.
    
3. How does the SSH protocol work?

    - In the client server model: connection is established by the SSH client connecting to the SSH server. 
    - SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. 
    - After setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanges between the client and the server. 

4. How is the data kept safe when transmitted between the SSH client and server?

    - Once the connection has been estanished between the SSH client and the server the data transmitted is encrypted according to the parameters negotiated in the setup. The negotioation between the client and server agree on the symmetric encryption algorithm to be used and generate the encryption key that will be used. 
    - The traffic between the communicating parties is protected with industry standard strong encryption algorithms such as Advanced Encryption Standard (AES) and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms such as Standard Hashing Algorithm (SHA-2).

5. What is SFTP?

    - SSH File Transfer Protocol (SFTP) most wideley used secure file transfer protocol that runs over SSH. 
    - A network protocol for securely accessing transfering and mamnaging large files and sensitive data. 


### What is RDP? and How To Use It
  


1. What is Windows Remote Desktop Connection?

    - The Windows Remote Desktop Connection is a tool that gives the users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving full access to the tools and software installed, made possible by Microsoft own Remote Desktop Protocol (RDP).

2. What is RDP?

    - Remote Desktop Protocol (RDP) allows remote users to see and use windows on a device in another location.

3. What is the RDP port number?

    - The RDP port number is 3389