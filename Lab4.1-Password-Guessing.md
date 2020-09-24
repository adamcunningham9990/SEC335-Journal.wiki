# CEWL

**A tool used for generating custom word lists from a website**

### Usage
cewl -w <output> <website>

example: `cewl -w /home/student/Desktop/list1.txt 192.168.4.243/bios/Dunston.html`

### Tips / Issues
Remember you need to cut down this list in order to keep a low number of results!

### Useful Links
[CeWL Kali Page](https://tools.kali.org/password-attacks/cewl)


# rsmangler

**A tool used for mangling passwords into different styles (reverse, l33t speak, numbers, exclamation points, etc.)

### Usage
rsmangler [options] --file [input file] --output [output file]

example: `rsmangler --min 9 --max 12 --file Goldstein --output GoldsteinMangled`

This specific example mangles the words in the file Goldstein, making the minimum length of the mangles 9 and the maximum 12.

### Tips / Issues

Remember to use the --min and --max flags to set the lengths of the password you want

Use the command wc -l <filename> to check how many lines the mangled output file is. Should be <1500 lines

### Useful Links

