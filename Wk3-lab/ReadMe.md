# PASSWORD CRACKING WITH JTR

## PROJECT MODULE 1

### PROJECT REVIEW

John the Ripper (JTR) is a popular password cracking tool used by security professionals to test how strong passwords are. It started as a tool for Unix systems but now works on Windows, Linux, and Mac. It can check many types of password hashes and also unlock password protected files like PDF, ZIP, and Office documents.

Johnny is the graphical version of John the Ripper. It gives a simple point and click screen, so beginners can use JTR without typing long commands. Both tools are widely used in security testing and learning labs to understand password safety.
In this lab task you will use JTR John and JTR Johnny to recover the password of a protected PDF file. This exercise helps you learn how password cracking works and why it is important to use strong passwords for protection.


### PROJECT TASK

Crack the password of attached PDF file (My Locked PDF1.pdf) using JTR 
JOHN and JTR JOHNNY tools on your Windows PC.

- Download John the Ripper from official website on your windows PC:

```bash
https://www.openwall.com/john/
or https://distro.ibiblio.org/openwall/projects/john/1.9.0/
or you can download from Google Drive: 
https://drive.google.com/drive/u/1/folders/1aHtgOh7U9mQhkN8VHU7ctTyaDg5KbuJx
```

![JTR](./img/jtr/JTR.JPG)

- Download Johnny GUI from official website:

```bash
https://openwall.info/wiki/john/johnny
or you can download from Google Drive: 
https://drive.google.com/drive/u/1/folders/1aHtgOh7U9mQhkN8VHU7ctTyaDg5KbuJx
```
![GUI](./img/jtr/jtr-gui.JPG)

- Run the setup file & install Johnny as shown in below:

![Johnny-setup](./img/jtr/johnny-setup.JPG)

![Johnny-setup](./img/jtr/install-johnny.JPG)

![Johnny-setup](./img/jtr/name-johnny.JPG)

![Johnny-setup](./img/jtr/johnny-install.JPG)

![Johnny-setup](./img/jtr/finish-setup.JPG)

- Click on settings & browse

![Setting](./img/jtr/setting.JPG)

![Setting](./img/jtr/run.JPG)

![Setting](./img/jtr/john.JPG)

![Setting](./img/jtr/install-john.JPG)


- Download the encrypted PDF file to your PC: Open the hash website & upload your pdf file to find its hash:

```bash
https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php
```
![homepage](./img/jtr/hash-hm.JPG)

![homepage](./img/jtr/extract-hash.JPG)

![homepage](./img/jtr/notepad-hash.JPG)

![homepage](./img/jtr/hash-txt.JPG)


- Open Johnny again and click on ‘Open password file’:

![Passworded-file](./img/jtr/open-password-file.JPG)

- Browse to the hash1.txt file that you have just saved & click on Open:

![Passworded-file](./img/jtr/password-file.JPG)

- Click on ‘Start new attack’ and copy the generated password:

![Passworded-file](./img/jtr/start-attack.JPG)

- Open the file and input the generated password.

![Passworded-file](./img/jtr/open-file.JPG)

![Passworded-file](./img/jtr/congrats.JPG)


# PASSWORD CRACKING WITH NETWORKWALKS TOOLS

## PROJECT MODULE 2

### PROJECT REVIEW

Password cracking is the process of recovering a password from stored data or a protected file. Security professionals use it to test how strong a password is and to show why weak passwords are risky. If a password is short or common, it can be found quickly, which proves the need for strong passwords.

Many files like PDF, ZIP, and Office documents can be locked with a password. When a file is locked, its password is stored in the form of a hash. A hash is a scrambled value that represents the password. To recover the password, we first take out this hash from the file, and then run it through a cracking tool that tries different words until it finds a match.
In this lab you will use two free online tools made by Networkwalks. First you will use the Hash Calculator to take the hash out of a locked PDF file. Then you will use the Password Cracker to find the real password from that hash. Both tools run in your web browser, so you do not need to install anything.

This lab helps you understand how password cracking works step by step and why strong passwords are important for protection.

### PROJECT TASK

Crack the password of the attached PDF file (My Locked PDF1.pdf) using the 
Networkwalks Hash Calculator and Password Cracker tools on your Windows 
laptop.

- Download the encrypted PDF file (My Locked PDF1.pdf) to your laptop from the lab page:

```bash
https://networkwalks.com/project-task-lab-password-cracking-with-networkwalks-tools/
```

- Open the Networkwalks Hash Calculator in your web browser:

```bash
https://networkwalks.com/hash-calculator/
```

![Hash-calculator](./img/hash/hash-calculator.JPG)

- Upload the locked PDF file to the Hash Calculator. The tool will read the file and give you the hash value that starts with $pdf$...

![Select-file](./img/hash/select-file.JPG)

- Copy the full hash value.

Note: Copy the complete hash starting from $pdf$. Do not miss any part of it.

![PDF-hash](./img/hash/pdf-hash.JPG)

- Open the Networkwalks Password Cracker in your web browser:

```bash
https://networkwalks.com/password-cracker/
```

![Password-cracker](./img/hash/password-cracker.JPG)

- Paste the hash value into the Password Cracker and start the attack. The tool will try different passwords until it finds a match.

![Paste](./img/hash/paste.JPG)

- Wait for the tool to finish. The cracked password will be shown on the screen.

![cracked-password](./img/hash/cracked-password.JPG)

- Open the locked PDF file and enter the cracked password. Enter password1 (which you have just cracked):

![paste-password](./img/hash/paste-password.JPG)
