# 🔍 Linux Shell Script Lab – Conditional Logic & Decision Making

In this lab, I learned how to use **conditional logic in Bash** to make scripts behave differently depending on values, inputs, command results, and filesystem checks.
I enhanced an existing rocket launch script using `if` statements, created validation scripts, and built a full month-name lookup script using nested conditions.

---

## 📋 Lab Overview

**Goal:**

* Learn how to use **conditional logic in Bash scripts** (`if`, `elif`, `else`)
* Check values, validate inputs, and respond to different scenarios
* Add debugging logic to an existing automation script
* Build multiple decision-based scripts using real-world logic

**Learning Outcomes:**

* Understand conditional expressions and test operators (`=`, `-z`, `-d`, `-gt`, etc.)
* Use command substitution inside conditions
* Perform file and directory checks
* Create user-friendly error messages and validation rules
* Build multi-branch logic structures

---

## 🛠 Step-by-Step Journey

---

### **Step 1 — Add Conditional Logic to Rocket Launch Script**

Script path: `/home/bob/create-and-launch-rocket`

After the rocket completes its launch sequence, the script stores the launch status:

```bash
rocket_status=$(rocket-status $mission_name)
echo "The status of the launch is $rocket_status"
```

**Goal:** If the status is `"failed"`, run the debug command:

```bash
if [ "$rocket_status" = "failed" ]
then
    rocket-debug $mission_name
fi
```

✅ Script now intelligently runs debugging only when necessary.

---

### **Step 2 — Create `check_dir.sh` (Check if a Directory Exists)**

Script path: `/home/bob/check_dir.sh`

**Goal:** Print `"Directory exists"` or `"Directory not found"` based on `/home/bob/calston`.

```bash
if [ -d "/home/bob/calston" ]
then
    echo "Directory exists"
else
    echo "Directory not found"
fi
```

Run:

```bash
bash check_dir.sh
```

---

### **Step 3 — Create `check_greater.sh` (Compare Two Numbers)**

Script path: `/home/bob/check_greater.sh`

**Goal:** Script accepts two arguments `$1` and `$2` and prints the greater number.

```bash
if [ $1 -gt $2 ]
then
    echo $1
else
    echo $2
fi
```

Run:

```bash
bash check_greater.sh 10 7
```

Output:

```
10
```

---

### **Step 4 — Create `print-month-name.sh` (Month Lookup Script)**

Script path: `/home/bob/print-month-name.sh`

**Requirements:**

1. Must accept a month number as `$1`
2. If no number → print “No number given” and exit
3. If number not between 1 and 12 → print “Invalid month number”
4. Print correct month name

**Complete Script:**

```bash
month_number=$1

if [ -z $month_number ]
then
  echo "No month number given. Please enter a month number as a command line argument."
  echo "eg: ./print-month-name 5"
  exit
fi

if [[ $month_number -lt 1 ]] || [[ $month_number -gt 12 ]]
then
  echo "Invalid month number given. Please enter a valid number - 1 to 12."
  exit
fi

if [ $month_number -eq 1 ]
then
  echo "January"
elif [ $month_number -eq 2 ]
then
  echo "February"
elif [ $month_number -eq 3 ]
then
  echo "March"
elif [ $month_number -eq 4 ]
then
  echo "April"
elif [ $month_number -eq 5 ]
then
  echo "May"
elif [ $month_number -eq 6 ]
then
  echo "June"
elif [ $month_number -eq 7 ]
then
  echo "July"
elif [ $month_number -eq 8 ]
then
  echo "August"
elif [ $month_number -eq 9 ]
then
  echo "September"
elif [ $month_number -eq 10 ]
then
  echo "October"
elif [ $month_number -eq 11 ]
then
  echo "November"
elif [ $month_number -eq 12 ]
then
  echo "December"
fi
```

Run:

```bash
bash print-month-name.sh 5
```

Output:

```
May
```

---

## 🧠 Key Concepts Reinforced

| Concept                      | Description                                         |
| ---------------------------- | --------------------------------------------------- |
| **`if/elif/else` structure** | Controls logic flow based on conditions             |
| **String comparison**        | `[ "$var" = "value" ]`                              |
| **Numeric comparison**       | `-gt`, `-lt`, `-eq`, etc.                           |
| **File/directory test**      | `-d`, `-f`, `-e`                                    |
| **Empty variable check**     | `-z "$var"`                                         |
| **Exit codes**               | `exit` used to stop execution when input is invalid |

---

## 🧩 Conditional Operators Used

| Operator | Meaning           | Example                    |    |       |   |       |
| -------- | ----------------- | -------------------------- | -- | ----- | - | ----- |
| `=`      | String equals     | `[ "$status" = "failed" ]` |    |       |   |       |
| `-z`     | Variable is empty | `[ -z $1 ]`                |    |       |   |       |
| `-d`     | Directory exists  | `[ -d /path ]`             |    |       |   |       |
| `-gt`    | Greater than      | `[ $1 -gt $2 ]`            |    |       |   |       |
| `-lt`    | Less than         | `[ $num -lt 1 ]`           |    |       |   |       |
| `        |                   | `                          | OR | `[[ a |   | b ]]` |

---

## 💡 Notes / Tips

* Always quote variables (`"$var"`) in conditions to avoid errors.
* Use `[` `]` for basic tests and `[[` `]]` for more advanced conditions.
* When validating input, check **empty argument → invalid range → print result**.
* Conditional logic is essential for automation scripts that need to react to failures.
* Debugging with `echo` helps understand script flow.

---

## ✅ Summary Commands

| Task            | Command               |
| --------------- | --------------------- |
| Edit script     | `vi script.sh`        |
| Make executable | `chmod +x script.sh`  |
| Run script      | `bash script.sh args` |
| Check directory | `[ -d /path ]`        |
| Compare numbers | `[ $1 -gt $2 ]`       |

---

### 🏁 End of Lab

Successfully completed a full set of conditional scripting tasks:
✅ Added logic to respond to rocket launch failures
✅ Built scripts using directory checks, numeric comparisons, and input validation
✅ Created a full month-name lookup tool with multi-branch logic

This lab strengthens the foundation of **decision making in Bash**, a key step toward writing reliable automation scripts in real DevOps workflows.
