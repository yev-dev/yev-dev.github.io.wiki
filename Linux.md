
Environment variables of a running process in Linux

```
ps faux | grep 'your_process'

cat /proc/28818/environ 

parse the null character (\0) and replace them by new lines (\n) for readability.
cat /proc/28818/environ | tr '\0' '\n' 

you can add the e modifier to ps to also show all environment variables
ps e -ww -p 28818
```