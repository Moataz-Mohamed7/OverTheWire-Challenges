# level 1 to level 2


The goal: The password for the next level is stored in a file called `-` located in the home directory.

خلصنا level 0 ودخلنا على اللي بعده، وهنا اللعبة بتستظرف علينا وبتقولنا إن الباسورد متخبي جوا ملف في الـ home directory اسمه `-` (أيوه شرطة وبس).. طب نحل الاستظراف ده ازاي؟

The host: bandit.labs.overthewire.org <br>
The username: bandit1 <br>
The password: (الباسورد اللي طلعناه من ملف readme في level 0)

هو نفس بيانات الاتصال اللي فاتت مع تغيير اليوزرنيم لـ `bandit1` بس.. ولو داخل من نفس الجهاز مش هيسألك تكتب `yes` تاني لأن بصمة السيرفر خلاص اتحفظت في `~/.ssh/known_hosts`
--------------------------------

عشان نقدر نحله لازم نفهم ايه المشكلة مع الملف اللي اسمه `-` ؟

In Linux, `-` is a special character for command-line tools. Most commands (like `cat`) treat a standalone `-` as **Standard Input (`stdin`)**, meaning "read whatever the user types on the keyboard" instead of opening a file. And anything starting with `-` (like `-l`, `-a`, `-h`, `-p`) is read as an **option/flag**.

في لينكس، الشرطة `-` لوحدها مش بتتعامل كاسم ملف عادي؛ أغلب الأوامر زي `cat` بتفتكرها **Standard Input (`stdin`)** يعني "استنى اليوزر يكتبلك كلام من الكيبورد"، وأي كلمة أولها `-` بتتقري على إنها **flag** (زي `-p` في أمر `ssh`)!
فلو كتبت `cat -` هتلاقي التيرمنال سكتت وباصالك مستنياك تحكيلها قصة حياتك، ولا هتطلعلك أي باسورد (وساعتها لازم تدوس `Ctrl + C` عشان تخرج منها).

-----------
طب نحل الحوار ده ازاي ونقنع `cat` إنه ملف حقيقي؟

By specifying a **relative path (`./-`)**, you tell `cat` explicitly: "look inside the current directory (`.`) for a file literally named `-`." Because the argument now starts with `./` instead of `-`, `cat` stops treating it as `stdin` or a flag and reads the file normally.

فجه المنقذ `./` يخلّصنا من الأزمة! النقطة `.` معناها "الفولدر اللي أنا واقف فيه دلوقتي"، والـ `/` فاصل المسار؛ فلما تكتب `cat ./-` إنت بتقوله بصريح العبارة: "بص يابويا ده ملف حقيقي اسمه `-` جوا الفولدر ده مش flag ".

ولو عايز طرق تانية شيك لنفس الحل:
* `cat -- -` (العلامة دي معناها ان اي حد بعدي اتعامل معاه انه عادي مش flag)
* `cat /home/bandit1/-` (باستخدام المسار الكامل — Absolute Path)

----------------------

ليه مهم في السايبر سكيورتي؟
 
الحتة دي اسمها **Option Injection** الهاكرز بيستخدموها عشان ينفذوا اوامر خبيثة بسبب ان ال ' - ' بيشتغل بكذا طريقة 
 
-----------------------------
# Solution Steps
1- `ssh bandit1@bandit.labs.overthewire.org -p 2220` (log in using the password we found in level 0's `readme` file , with port `-p 2220`)

![how to login](Terminal/image-5.png)

2- `ls` (lists the files and directories — and boom, there is a file named `-`)

![Showing the dash file using ls](Terminal/image-1.png)

3- `ls -lah` (**ls** with flags: `-l` long format showing permissions, owner, group, size, and date | `-a` show hidden files starting with `.` | `-h` human-readable sizes like `4.0K` and `24K`)

لو بصينا على سطر الملف `-` هنلاقيه: `-rw-r----- 1 bandit2 bandit1 33 Oct 25 13:37 -` — ده معناه إن صاحبه `bandit2` لكن الـ group بتاعه هو `bandit1` ولينا صلاحية قراءة (`r`) عشان نطلع منه الباسورد اللي حجمه 33 بايت

![Listing file details and permissions with ls -lah](Terminal/image-2.png)

4- `cat -` (the trap! `cat` treats `-` as `stdin` and hangs waiting for keyboard input, so we hit `Ctrl + C` (`^C`) to cancel it)

![cat - hanging waiting for stdin and aborted with Ctrl+C](Terminal/image-3.png)

5- `cat ./-` (**`./`** forces `cat` to read `-` as a file in the current directory instead of `stdin` or a flag — password hidden to avoid spoiling the level)

![Reading the dash file with cat ./- with password redacted](Terminal/image-4.png)

**Congratulations**
