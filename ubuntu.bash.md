user@host:/home/user$ touch ubuntu
user@host:/home/user$ ls -l
total 0
-rw-r--r--  1 user user 0 

user@host:/home/user$ chmod ugo+rwx ubuntu
user@host:/home/user$ ls -l ubuntu
-rwxrwxrwx  1 user user
user@host:/home/user$