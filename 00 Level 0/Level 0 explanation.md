# level 0


The goal: The goal of this level is for you to log into the game using SSH

عايزين بس نقدر نخش اللعبة فنعمل كدة ازاي؟

The host: bandit.labs.overthewire.org <br>
The username: bandit0 <br>
The password: bandit0

هو ادانا البيانات دي عشان نقدر نتصل بـ server اللعبة 
--------------------------------

عشان نقدر نحله لازم نفهم ايه هو الـ SSH ؟

SSH (Secure Shell): Think of it as a secure remote control: it lets you connect to the game server over the internet and type commands on it as if you were sitting right in front of it.

تخيلها كأنها جهاز تحكم عن بعد آمن فهي بتسمحلك الاتصال بسيرفر اللعبة عبر الانترنت وتكتب اوامرك عليه كأنك قدامه مباشرة

-----------
طب ليه هو مهم ما ممكن نستخدم حاجة تانية؟

 كانت الادوات القديمة زي Telnet بتبعت كل حاجة كنص واضح (Plaintext) فكدة اي حد يقدر يسرق البيانات اللي بتتبعت (كلمات مرورك واوامرك ومقاس بنطلونك لو موجود)
 فجه المنقذ SSH يحررنا من المشكلة دي عن طريق انه يعمل نفق مشفر بالكامل (encrypted tunnel) باستخدام خوارزميات تبادل مفاتيح زي ECDH فمحدش يقدر يشوف غير بيانات عشوائية مش مفهومة

----------------------

How to connect? `ssh bandit0@bandit.labs.overthewire.org -p 2220`

This command tells SSH three simple things: who you are (bandit0), where you want to go (bandit.labs.overthewire.org), and which door to knock on (-p 2220). By default, SSH uses port 22, so the -p flag switches it to the custom port the game listens on.

اول ما تنفذ امر الاتصال ده هيأكد عليك البصمة الفريدة للسيرفر بأنك تكتب `yes`

The first time you connect, SSH asks you to confirm the server's unique fingerprint by typing yes. It saves this fingerprint in ~/.ssh/known_hosts using a model called Trust On First Use (TOFU). If someone tries to impersonate the server later in a Man-in-the-Middle (MITM) attack, the fingerprint won't match and SSH will warn you immediately.

واخر خطوة هيطلبها منك انك تدخل الباسورد لليفل ده (الباسورد ده بيتبعت جوا النفق المحمي فقط مش في العلن)
-----------------------------
# Solution Steps
1- `ssh bandit0@bandit.labs.overthewire.org -p 2220`

![SSH Connect Command](Terminal/image-5.png)

2- password: bandit0

![Entering Password and Welcome Message](Terminal/image-2.png)

3- `ls` (lists the files and directories)

![Listing Files](Terminal/image-3.png)

4- `cat readme` (**cat** used to read, display, create, and combine the contents of text files)

![Reading Readme File](Terminal/image-4.png)

**Congratulations**