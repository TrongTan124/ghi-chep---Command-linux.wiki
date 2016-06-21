-command: useradd
==> error: bash: useradd: command not found
==> fix: 
- Kiểm tra biến môi trường: echo $PATH
==> nếu không có /usr/sbin/ trong đường dẫn thì cần add lại. hoặc gọi trực tiếp lệnh useradd bằng cách sau:
/usr/sbin/useradd username

