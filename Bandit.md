Level 0 :

<img width="1285" height="134" alt="Pasted image 20260124151441" src="images/00_20260124151441.png" />

Level 1 :

<img width="349" height="137" alt="Pasted image 20260124153451" src="images/01_20260124153451.png" />

to display the content of a hyphenated file name

A **hyphenated file** simply refers to a file that uses hyphens (dashes) to separate words in its filename instead of spaces or underscores

Level 3 :

<img width="377" height="92" alt="Pasted image 20260124154302" src="images/02_20260124154302.png" />

Level 4 :

<img width="476" height="235" alt="Pasted image 20260124160608" src="images/03_20260124160608.png" />

<img width="542" height="305" alt="Pasted image 20260124160704" src="images/04_20260124160704.png" />

Level 5 :

<img width="952" height="163" alt="Pasted image 20260124161751" src="images/05_20260124161751.png" />

<img width="1077" height="573" alt="Pasted image 20260124161853" src="images/06_20260124161853.png" />

<img width="578" height="274" alt="Pasted image 20260124161927" src="images/07_20260124161927.png" />

Level 6 :

<img width="946" height="431" alt="Pasted image 20260124205000" src="images/08_20260124205000.png" />

<img width="368" height="44" alt="Pasted image 20260124205039" src="images/09_20260124205039.png" />

Level 7 :

<img width="413" height="140" alt="Pasted image 20260124212509" src="images/10_20260124212509.png" />

***The true power of Linux is the " | " (pipe), which takes the output of the left command and gives it to the right command.*

Level 8 :

<img width="371" height="144" alt="Pasted image 20260125095508" src="images/11_20260125095508.png" />

Level 9 :

<img width="382" height="335" alt="Pasted image 20260125095809" src="images/12_20260125095809.png" />

Level 10 :

<img width="641" height="177" alt="Pasted image 20260125100525" src="images/13_20260125100525.png" />

The password was encoded so we decode it with -d option in base64 commande .

Level 11 :

<img width="400" height="315" alt="Pasted image 20260125101811" src="images/14_20260125101811.png" />

Level 12 :

We can make a directory in /tmp by this commend

<img width="383" height="36" alt="Pasted image 20260125131349" src="images/15_20260125131349.png" />

Or by (In working directory we have more permissions to make file modify ...)

<img width="891" height="143" alt="Pasted image 20260125131659" src="images/16_20260125131659.png" />

<img width="638" height="22" alt="Pasted image 20260126175058" src="images/17_20260126175058.png" />

after that we need a command to see what is the the type of file :

The command : file name_file

The file is hexdump so we need to reverse it and save it on a file :

<img width="958" height="261" alt="Pasted image 20260126175513" src="images/18_20260126175513.png" />

After that we see the file compressed with gzip  so we need to decompressed but before that we need to change the extension to gz :

<img width="959" height="173" alt="Pasted image 20260126175756" src="images/19_20260126175756.png" />

The same this with the bzip2 compressed file :

<img width="944" height="152" alt="Pasted image 20260126180327" src="images/20_20260126180327.png" />

After that we see another type of file it is tar archive so we do the same steps but instead of decompression we extract the file :

<img width="479" height="122" alt="Pasted image 20260126180951" src="images/21_20260126180951.png" />

And we do the same steps until we find an ASCII file that contain the password

Level 13 :

In bandit we can't connect from local host

<img width="944" height="451" alt="Pasted image 20260127120936" src="images/22_20260127120936.png" />

So we need to copy the privet key in our Kali Linux and connect externally

<img width="935" height="298" alt="Pasted image 20260127121303" src="images/23_20260127121303.png" />

we use this command to connect with the private key but before we need to let the private key read it only by our user :

Run this command in your terminal:

```
chmod 600 sshkey.private

```

### Why `600`?

* **6**: You (owner) can **Read** and **Write**.
* **0**: The group can do **nothing**.
* **0**: Others can do **nothing**.

```
ssh -i sshkey.private -p 2220 user@host 

```

After that we have permission read the file :

<img width="440" height="65" alt="Pasted image 20260127203816" src="images/24_20260127203816.png" />

Level 14&15 :

In the first we can use telnet or nc to connect to the port because it is unencrypted after that we enter the password for our current level but in the second we need to use the  openssl s_client command to connect to the SSL/TLS "handshake" and we enter the password

Level 16 :

We use this command to see the port open in this range

<img width="620" height="242" alt="Pasted image 20260128094315" src="images/25_20260128094315.png" />

After that we test to connect with port  we this command

```
openssl s_client -connect localhost:port -quiet

```

until the a port give us a credential that is a private key :

<img width="617" height="419" alt="Pasted image 20260129152849" src="images/26_20260129152849.png" />

So we copy it and nano it in a file and we change the permission


<img width="367" height="116" alt="Pasted image 20260129153022" src="images/27_20260129153022.png" />


<img width="623" height="368" alt="Pasted image 20260129153052" src="images/28_20260129153052.png" />

And now we have permission to view the password of our current level :

<img width="742" height="302" alt="Pasted image 20260129153239" src="images/29_20260129153239.png" />

Level 18 :

### 🛠️ Common CTF Trick: The "Login Block"

If you log into a Bandit level and the connection immediately closes, a script in `.bashrc` or `.profile` might be exiting your session automatically. You can sometimes bypass this by forcing SSH to run a different shell: #commands

```
ssh banditX@localhost -t "/bin/sh"

```

<img width="590" height="291" alt="Pasted image 20260129175118" src="images/30_20260129175118.png" />

And we cat it

Level 19 :

##### Guide : [[Setuid binary]]

<img width="506" height="124" alt="Pasted image 20260130155017" src="images/31_20260130155017.png" />

<img width="380" height="38" alt="Pasted image 20260130155637" src="images/32_20260130155637.png" />

Level 20 :

The mistake that i do that i was trying to connect to a port that is already be used so i need to chose a port the isn't be used and listening not connecting because the other command that is trying to connect :

<img width="949" height="68" alt="Pasted image 20260131161139" src="images/33_20260131161139.png" />

So the first step to get the flag is to now what port are not used :

<img width="578" height="217" alt="Pasted image 20260131161300" src="images/34_20260131161300.png" />

After that we start listening to the port by netcat and connecting after that we send the password of the current level and we get the one of the next level :

<img width="394" height="100" alt="Pasted image 20260131161514" src="images/35_20260131161514.png" />

<img width="334" height="52" alt="Pasted image 20260131161551" src="images/36_20260131161551.png" />

Level 22 :

<img width="738" height="391" alt="Pasted image 20260201095901" src="images/37_20260201095901.png" />

<img width="507" height="58" alt="Pasted image 20260201100217" src="images/38_20260201100217.png" />

Level 23 :

<img width="734" height="453" alt="Pasted image 20260201101506" src="images/39_20260201101506.png" />

So i need to find a command that give me the same output as whoami in user bandit23 :

<img width="731" height="281" alt="Pasted image 20260201101636" src="images/40_20260201101636.png" />

Level 23 :

<img width="721" height="439" alt="Pasted image 20260202102847" src="images/41_20260202102847.png" />

##### Explication :

### **Line-by-Line Explanation**

1. **`myname=$(whoami)`**
* Since the cron job runs as `bandit24`, this variable becomes `bandit24`.


2. **`cd /var/spool/"$myname"/foo`**
* The script moves into the directory: **/var/spool/bandit24/foo**.
* *Note:* This is the "drop zone" where you need to put your payload.


3. **`for i in * .*;`**
* It starts a loop that looks at **every single file** in that directory, including hidden ones (starting with `.`).


4. **`owner="$(stat --format "%U" "./$i")"`**
* It checks who owns the file currently being looked at.


5. **`if [ "${owner}" = "bandit23" ]`**
* **The Vulnerability:** It checks if the file is owned by **YOU** (`bandit23`).
* If you (bandit23) put a script in there, this condition becomes `TRUE`.


6. **`timeout -s 9 60 "./$i"`**
* **The Execution:** If you own the file, the script (running as `bandit24`) executes your file!.
* It gives it a 60-second time limit before killing it.


7. **`rm -rf "./$i"`**
* **The Cleanup:** Immediately after trying to run the file, it **deletes it**.
* This happens whether the script ran successfully or not.



---

### **How to beat this level**

You (bandit23) cannot read the password for bandit24 directly. However, since **bandit24** is running this script, anything executed by this script runs with **bandit24's permissions**.

1. **Create a script** in a temporary folder (e.g., `/tmp/myscript.sh`) that copies the password to a place you can read.
* *Example command to put inside:* `cat /etc/bandit_pass/bandit24 > /tmp/password123`


2. **Make it executable:** `chmod 777 /tmp/myscript.sh`.
3. **Make it readable/writable:** Make sure the output file (`/tmp/password123`) is writable by everyone so the bandit24 user can write to it.
4. **Copy it to the spool:** Copy your script into `/var/spool/bandit24/foo`.
5. **Wait:** Within 60 seconds, the cron job will run your script, copy the password, and then delete your script.
6. **Read the password:** Check `/tmp/password123`.

Level 24 :

The first this i do is creating q script in /tmp/ to have the permission after that i execute it

<img width="413" height="112" alt="Pasted image 20260202111029" src="images/42_20260202111029.png" />

Level 25 :

### **The Problem**

The shell for user `bandit26` is not `/bin/bash` but a custom script that disconnects you immediately after showing you some ASCII art text. If you try to connect normally, the window closes right away.

### **The Solution Step-by-Step**

#### **1. Shrink your terminal**

This is the crucial step. The script uses the `more` command to display the text. `more` only stops (pauses) if the text is **longer** than the height of your window.

* Before running the SSH command, resize your terminal window so it is very small (about 5 or 6 lines high).

#### **2. Connect**

Start the connection using the SSH key you found in the previous level (in `bandit25`):

Bash

```
ssh -i bandit26.sshkey bandit26@localhost

```

*(If you are on your Kali machine and not on the bandit25 server, connect to bandit25 first).*

#### **3. Trap "more"**

Because your window is tiny, the text will not be able to display entirely.

* You will see `--More--` at the bottom of the screen. The script is now paused, waiting for you to press Space.
* **DO NOT PRESS SPACE.**

#### **4. Launch `vi**`

The `more` command has a hidden feature: if you press **`v`**, it launches the text editor **`vi`** on the file currently being read.

* Press the **`v`** key. You are now inside the `vi` editor.

#### **5. The Escape (Jailbreak)**

Once inside `vi`, you can execute system commands.

* Type `:set shell=/bin/bash` and press **Enter**.
*(This sets the default shell of `vi` to Bash).*
* Type `:shell` and press **Enter**.
*(This launches the shell you just configured).*

<img width="420" height="136" alt="Pasted image 20260202142519" src="images/43_20260202142519.png" />

Level 27 :

<img width="626" height="196" alt="Pasted image 20260202142746" src="images/44_20260202142746.png" />

Level 28 :

<img width="755" height="314" alt="Pasted image 20260202182244" src="images/45_20260202182244.png" />

<img width="545" height="220" alt="Pasted image 20260202182313" src="images/46_20260202182313.png" />

Level 29 :

<img width="733" height="292" alt="Pasted image 20260202182819" src="images/47_20260202182819.png" />

<img width="391" height="352" alt="Pasted image 20260202182840" src="images/48_20260202182840.png" />

The password is hided so we try to see the other versions of this note to see if the ode was righted by mistake

<img width="762" height="321" alt="Pasted image 20260202183017" src="images/49_20260202183017.png" />

Level 30 :

<img width="680" height="289" alt="Pasted image 20260203094632" src="images/50_20260203094632.png" />

<img width="533" height="311" alt="Pasted image 20260203094731" src="images/51_20260203094731.png" />

Level 31 :

<img width="587" height="377" alt="Pasted image 20260203101507" src="images/52_20260203101507.png" />

Level 32 :

<img width="524" height="482" alt="Pasted image 20260203105110" src="images/53_20260203105110.png" />

So here we have a git ignore that that filter certain files such that they are not pushed

So we will use a command that force to add a file with the txt extension

<img width="626" height="379" alt="Pasted image 20260203105600" src="images/54_20260203105600.png" />

<img width="586" height="263" alt="Pasted image 20260203105630" src="images/55_20260203105630.png" />

Every time you save a snapshot (commit) in Git, it stamps it with the author's **Name** and **Email**. Since this is the first time you are running Git on this machine, you haven't configured this "Identity Card" yet

<img width="574" height="475" alt="Pasted image 20260203105757" src="images/56_20260203105757.png" />

Level 33 :

### **The Problem: The Uppercase Shell**

When you log in, you are trapped in a special shell. Whatever you type is instantly converted to **UPPERCASE** before being executed.

* If you type `ls`, the shell runs `LS`.
* Since Linux commands are case-sensitive (`ls` is not `LS`), every command returns an error like: `sh: 1: LS: not found`.

### **The Solution**

You need to trick the shell into running a command that spawns a *new* standard shell. We do this using a shell variable.

**Step 1: The Magic Command**

Type the following character sequence and press Enter:

Bash

```
$0

```

**Step 2: Verify**

You will see a normal prompt (usually just `$`).

Try typing `ls` or `id`. If it works without errors, you have escaped!

### **How it works**

* **`$0`** is a special variable in Linux that holds the **name of the current program** (the shell itself).
* Usually, the underlying shell is `sh` or `bash`.
* When you type `$0`, the shell expands the variable *first*. It sees `sh` (which is lowercase).
* It then executes `sh`.
* This launches a **new** shell instance inside the restricted one. This new shell does not have the "force uppercase" script running, so you are free.

<img width="360" height="64" alt="Pasted image 20260203113005" src="images/57_20260203113005.png" />

<img width="707" height="152" alt="Pasted image 20260203113040" src="images/58_20260203113040.png" />

There is a simple method that is :

<img width="301" height="101" alt="Pasted image 20260203113146" src="images/59_20260203113146.png" />

Level 34 :

<img width="959" height="547" alt="Pasted image 20260203114658" src="images/60_20260203114658.png" />
