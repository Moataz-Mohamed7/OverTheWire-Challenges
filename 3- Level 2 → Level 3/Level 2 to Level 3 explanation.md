# level 2 to level 3


The goal: The password for the next level is stored in a **hidden file** in the `inhere` directory.

خلصنا level 2 ودخلنا على اللي بعده، والمرة دي اللعبة قررت تلعب معانا استغماية! الباسورد مستخبي جوا ملف **hidden** جوا فولدر اسمه `inhere`.. هتخش الفولدر وتكتب `ls` هتلاقيه فاضي كأنه مدينة العلمين الجديدة  .. طب هنمسك الملف اللي عامل فيها  ده ازاي؟

The host: bandit.labs.overthewire.org <br>
The username: bandit3 <br>
The password: (الباسورد اللي طلعناه من ملف `--spaces in this filename--` في level 2)

نفس بيانات الاتصال مع تغيير اليوزرنيم لـ `bandit3` وبس.

--------------------------------

عشان نقدر نحله لازم نفهم يعني ايه ملف Hidden في Linux أصلاً؟

In Linux (and Unix-like systems), there is no special "hidden checkbox" like on Windows. Any file or directory whose name **starts with a dot (`.`)** is called a **dotfile** and is hidden from the default `ls` command! (That's why config files like `.bashrc` and `.profile` stay out of your way until you ask to see them.)

-----------
طب نظهر الملفات المخفية دي ازاي؟

By passing the **`-a`** (`--all`) flag to `ls`, you tell it to show **every** entry in the directory—including hidden dotfiles starting with `.`. Combined as **`ls -lah`**:
* **`-l`:** Long listing format (permissions, owner, group, file size, modified date).
* **`-a`:** Show all files, including hidden ones starting with `.` (as well as `.` for the current directory and `..` for the parent directory).
* **`-h`:** Human-readable sizes (like `4.0K` and `12K`).

فجه المنقذ **`-a`** يفضح اللعبة! لما تخش `inhere` وتكتب `ls -lah` هتلاقي الفولدر مكنش فاضي ولا حاجة، ده في ملف لابس طاقية الإخفا اسمه **`...Hiding-From-You`** 

----------------------
في السايبر سكيروتي مهمة ليه؟

عشان الهاكر بيحاول يعمل حاجة عكس الطبيعي عشان يغفل الادمن الكسلان اللي مش بيفحص كل الملفات وده هيخلي المخترق انه يحط اكواد خبيثة في ملفات متخفية زي دي

-----------------------------
# Solution Steps
1- `ssh bandit3@bandit.labs.overthewire.org -p 2220` (log in using the password we found in level 2's `--spaces in this filename--` file; `-p 2220` sets the custom SSH port instead of default `22`)

![Logging into bandit3 using SSH on port 2220](Terminal/image-1.png)

2- `ls` (lists visible items in the home directory and shows the `inhere` directory)

![Listing the home directory and finding the inhere folder](Terminal/image-2.png)

3- `cd inhere/` (**cd** = Change Directory, moves us into `inhere`) followed by `ls` — and surprise, it prints nothing because hidden files are ignored by default!

![Moving into inhere and seeing empty output from plain ls](Terminal/image-3.png)

4- `ls -lah` (**ls** with flags: `-l` long format | `-a` show hidden dotfiles starting with `.` | `-h` human-readable sizes)

لو بصينا على سطر الملف المخفي هنلاقيه: `-rw-r----- 1 bandit4 bandit3 33 Oct 25 13:37 ...Hiding-From-You` — يعني المالك `bandit4` والـ group هو `bandit3` ولينا صلاحية قراءة (`r`) عشان نطلع منه الباسورد اللي حجمه 33 بايت!

![Revealing the hidden file ...Hiding-From-You using ls -lah](Terminal/image-4.png)

5- `cat ...Hiding-From-You` (**cat** reads and displays the contents of the hidden dotfile — password redacted to avoid spoiling the level)

![Reading ...Hiding-From-You with password redacted](Terminal/image-5.png)

**Congratulations**
