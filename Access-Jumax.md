The following procedure explains how to join the optima project and remotely connect to the Jumax system deployed by [Maxeler](https://www.maxeler.com/) at [Jülich Supercomputing Centre](https://www.fz-juelich.de/ias/jsc/DE/Home/home_node.html).

1. Register on https://judoor.fz-juelich.de/register with your email address

2. A Confirmation email gives you the link to the account registration

3. Once the account is created, you can log into it on this page: https://judoor.fz-juelich.de/login using
the username that is given to you in a second email

4. Enroll to the OPTIMA project by clicking on the following link: https://judoor.fz-juelich.de/projects/join/optima

5. Wait for the administrator to accept your demand

6. Now the project should appear on your account page. In the _Systems_ section you should see _jumax_
now.

7. Click on _Manage SSH-keys_

<div align=center>
    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/wiki1.png" alt="Manage-SSH-Keys" width="1000"/>
</div>

8. Open a new terminal and enter the following command:
`ssh-keygen -a 100 -t ed25519 -f ~/.ssh/id_ed25519`

    This will generate a secure key. When keygen asks for a passphrase, you should enter one to improve
security. The generated private key is in the `~/.ssh/id_ed25519` file. The generated <ins>public</ins> key is in
the `~/.ssh/id_ed25519.epub` file.

9. Back to your web browser, in the _Your public key and options string_ field (<span style="color:red">1</span>) of the page you opened at step 7, write the following:

    `from="your_ip_adress,*.zam.kfa-juelich.de,jumax" ssh-ed25519 AAAAC3N...`

    Replace _your_ip_address_ by yours shown in the blue field (<span style="color:red">2</span>). Also edit the end of the line so that it contains your own
public key. Finally validate your choice with the _Start upload of SSH-Keys_ button.

<div align=center>
    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/ssh_upload_keys.png" alt="Upload_SSH-Keys" width="700"/>
</div>

10. The upload of the key can take up to 15 minutes. It is possible that you can’t connect to jumax
directly even if you see the key on your account. For further information on the use and necessity of
SSH keys, go to : https://apps.fz-juelich.de/jsc/hps/juwels/access.html#key-upload-key-restriction

11. Now open your `~/.ssh/` folder. There may be a _config_ text file. If yes open it, if not create it as an
empty text file. Add the following lines to the file:
    
    _Host jumax<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;HostName jumax.zam.kfa-juelich.de<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;User user1<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;IdentityFile ~/.ssh/id_ed25519<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;IdentitiesOnly yes<br/>_
    _Host jumax-cpu jumaxbuild1 jumaxbuild2<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;HostName %h<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;User user1<br/>_
        _&nbsp;&nbsp;&nbsp;&nbsp;ProxyCommand ssh -q -W %h:%p jumax<br/>_
    _ForwardX11 yes_

    Replace _user1_ by your username.

12. Open a terminal and connect to jumax by executing the following command
`ssh jumaxbuild1` or `ssh jumaxbuild2` or `ssh jumax-cpu`. Jumax build 1 and 2 are used to compile software applications and build DFE applications, while Jumax CPU should be used to run DFE apps on the FPGAs.

To install Webots, head to: [compile Webots on Jumax](https://github.com/cyberbotics/optima/wiki/Compile-Webots-on-Jumax)