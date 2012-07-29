Bài viết dựa trên:
+ http://learn.github.com/p/setup.html
+ http://vn.360plus.yahoo.com/bluedream-lonelysky/article?mid=23&fid=-1

Một số thuật ngữ cơ bản dùng trong Git:
- repository: là thư mục mà git quản lý, bên trong chứa các file lưu trữ của đề án.
- commit: là thao tác xác nhận các thay đổi về dữ liệu bên trong repository trước khi dữ liệu được submit lên hosting.
- push: là thao tác submit dữ liệu lên hosting.
- fetch/pull: là thao tác lấy dữ liệu từ trên hosting về nơi lưu trữ repository trên máy tính của mình (local).
- clone: là thao tác copy repository trên hosting về máy tính (local).
- remote: là địa chỉ hosting mà thông qua đó dữ liệu được submit.

Hướng dẫn chi tiết:

I. Đầu tiên vẫn là cài git

 http://help.github.com/set-up-git-redirect/ đã có đầy đủ hướng dẫn.

Tiếp theo đó là config thông tin về mình.

git config —global user.name “thedreamstudio”
git config —global user.email "thedreamstudio2015@gmail.com"

II. Tạo 1 Repository ở máy nhà.

 Có 2 trường hợp:

1. Clone từ 1 repository có sẵn.

git clone git://github.com/thedreamstudio/TheDreamStudio.git

Ở đây git://github.com/thedreamstudio/TheDreamStudio.git là đường dẫn được cung cấp. có thể là http:// ssh:// https://

Khi đó folder munger sẽ được tạo ở máy nhà.

2. Tạo 1 repository ở nhà trước rồi up lên. (Dành cho repository còn mới tinh)

mkdir myproject

cd myproject

git init

<code, code, code>

git add .

git commit -m ‘first commit’

git remote add github git://github.com/thedreamstudio/TheDreamStudio.git

ở đây github là tên mình gán cho link git://github.com/thedreamstudio/TheDreamStudio.git dùng cho tiện. Có thể thay đổi tùy ý.

git push -u github master

III. Đã chỉnh sửa và muốn upload thay đổi repository lên.

git add .

để cập nhật thay đổi vào local repository
git status -s

để xem những thay đổi

git commit -m “da thay doi”

để xác nhận thay đổi

git push -u github master

 upload lên mạng. Giả sử mọi người đã chạy lệnh git remote add github … ở trên. Nếu chưa có, mọi người có thể chạy lại.

IV. Cập nhật repository trên mạng về.

git fetch github
 download code của mọi người về. Giả sử mọi người đã chạy lệnh git remote add github … ở trên. Nếu chưa có, mọi người có thể chạy lại.

git pull github
Lệnh trên cũng tương đương fetch nhưng còn có tác dùng merge nữa, nếu như repository trên mạng khác repository ở nhà.