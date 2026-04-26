## Завдання 1. Ієрархія каталогів Linux

cd /
ls -la

cd /etc
ls -la

cd /home
ls -la

## Завдання 2. Файли, каталоги та посилання

mkdir ~/lab2

cd ~/lab2

touch file.txt

cp file.txt file_copy.txt

mv file_copy.txt file_renamed.txt

ln file.txt hard_link.txt

ln -s file.txt soft_link.txt

find ~/lab2 -name "file.txt"

## Завдання 3. Права доступу

ls -l file.txt

chmod 444 file.txt

chmod u+w file.txt

umask

umask 022

## Завдання 4. Користувачі

sudo useradd -m trainee

sudo passwd trainee

sudo usermod -aG sudo trainee

cat /etc/passwd | grep trainee
