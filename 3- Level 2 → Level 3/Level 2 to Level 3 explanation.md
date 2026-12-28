# level 2 to level 3


The goal: The password for the next level is stored in a file called `--spaces in this filename--` located in the home directory.

خلصنا level 1 ودخلنا على اللي بعده، والمرة دي اللعبة قررت تلعب معانا لعبة حلوة حطتلنا الباسورد جوا ملف اسمه `--spaces in this filename--` (يعني بيبدأ بشرطتين `--` وكمان فيه مسافات).. طب نخلص من الحوار ده ازاي؟

The host: bandit.labs.overthewire.org <br>
The username: bandit2 <br>
The password: (level 1 password)

نفس بيانات الاتصال مع تغيير اليوزرنيم لـ `bandit2` وبس.

--------------------------------

عشان نقدر نحله لازم نفهم ايه المشكلة في اسم الملف ده؟

There are actually **two traps** combined in `--spaces in this filename--`:
1. **Leading double dashes (`--`)**: Just like `-` in the previous level, command-line tools treat anything starting with `--` as a **long option/flag** (like `--help` or `--version`), NOT a filename.

2. **Spaces inside the name**: Bash splits command arguments wherever it sees a space (**Word Splitting**). So if you type the filename bare without quotes, `cat` tries to open four separate files: `--spaces`, `in`, `this`, and `filename--`—and obviously none of them exist!
 
 يعني كدا عندنا كذا مشكلة لازم نحلهم

-----------
طب نحل الحوار ده ازاي ونخلّي `cat` يقراه كملف واحد حقيقي؟

We solve both traps in one shot with **`cat -- '--spaces in this filename--'`**:
* **`--` (End-of-Options marker):** Tells `cat` (and most Linux utilities) "stop reading flags/options; treat everything after me literally as a filename."

* **Single quotes (`'...'`):** Tell Bash to keep the spaces together as **one single argument**—and unlike double quotes, single quotes also prevent variable (`$var`).

فجه المنقذين **`--`** و **`'...'`** ينقذونا من المطب ده في سطر واحد!
علامة `--` بتقول لـ `cat`: "خلاص بطّل حوارات واقرأ كل اللي بعدي كاسم ملف حتى لو أوله شرطتين"، و**علامات التنصيص المفردة `'...'`** بتقول للـ Bash: "امسك الجملة دي كلها على بعضها حتة واحدة متقطّعهاش عند المسافات".

ولو عايز طرق تانية شيك لنفس الحل:
* `cat ./'--spaces in this filename--'` (استخدم ./ زي الليفيل اللي فات مع التنصيص)
* `cat -- "--spaces in this filename--"` (بعلامات تنصيص مزدوجة)
* `cat -- --spaces\ in\ this\ filename--` ( -- بس )

-----------------------------
في السايبر سكيورتي مهمة جدا 

Option Injection:
الهاكرز بيسموا اسامي ملفات غريبة وقابلة للتنفيذ عشان يعملوا مشاكل غير متوقعة لو بتتعامل عادي مع الاسامي

------------------------------------------
# Solution Steps
1- `ssh bandit2@bandit.labs.overthewire.org -p 2220` (log in using the password we found in level 1's `-` file; `-p 2220` connects to the custom SSH port instead of default `22`)

2- `ls` (lists the files in the home directory and reveals `--spaces in this filename--` — output line shown below)

![Output of ls showing the filename with spaces and double dashes](Terminal/image-1.png)

3- `ls -lah` (**ls** with flags: `-l` long listing showing permissions, owner, group, size, and date | `-a` show hidden files starting with `.` | `-h` human-readable sizes like `4.0K` and `24K`)

لو بصينا على سطر الملف هنلاقيه: `-rw-r----- 1 bandit3 bandit2 33 Oct 25 13:37 --spaces in this filename--` — ده معناه إن المالك `bandit3` والـ group هو `bandit2` ولينا صلاحية قراءة (`r`) عشان نطلع منه الباسورد اللي حجمه 33 بايت

![Listing file details and permissions with ls -lah](Terminal/image-2.png)

4- `cat -- '--spaces in this filename--'` (**`--`** مع التنصيص زي ما شرحنا فوق)

![Reading the file using -- and single quotes with password redacted](Terminal/image-3.png)

**Congratulations**
