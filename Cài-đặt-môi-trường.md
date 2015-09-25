Tài liệu này mô tả về việc cài đặt môi trường cho một dự án. 
## Mục tiêu
- Tránh các lỗi cơ bản thường gặp về môi trường
- Giảm thiểu thời gian cài đặt khi có thành viên mới tham gia vào dự án. 

## Khái niêm môi trường dự án
Môi trường dự án là một server, một máy tính cá nhân hoặc một máy ảo đã được cài đặt các phần mềm, các công cụ cần thiết để có thể chạy được một bộ source code mà không có lỗi. Một dự án thường sẽ có nhiều môi trường khác nhau, tối thiểu là 2 môi trường `local` và `production`, ngoài ra còn có thể có thêm `staging`, `testing` hoặc các môi trường khác. Các thông số về môi trường bao gồm:
- Có bao nhiêu server, cấu trúc, mối liên quan giữa các server
- Chạy trên hệ điều hành nào và phiên bản của hệ điều hành đó
- Cài đặt những ngôn ngữ nào và phiên bản của nó
- Cài đặt những phần mềm, tool nào và  phiên bản của nó
- Cài đặt những cấu hình nào

Những thông số này thường sẽ được quy định trước khi bắt đầu dự án, và rất ít thay đổi trong suốt quá trình phát triển.

## Các yêu cầu cơ bản về môi trường dự án

##### Phải có tài liệu mô tả về môi trường

- Mô tả các thông số của (các) server
- Hướng dẫn cách cài đặt để sao cho khi một thành viên mới tham gia họ có thể nhanh chóng cài đặt được ở local

##### Các thành viên trong cùng một dự án phải có cùng một môi trường giống nhau.
Không thể xảy ra trường hợp các thành viên dùng phiên bản php khác nhau, phiên bản apache khác nhau hoặc trường hợp có thành viên dùng apache trong khi thành viên khác lại dùng nginx. 

## Cài đặt và sử dụng [Vagrant](https://www.vagrantup.com/)

Vagrant là một công cụ rất hữu ích giúp giải quyết được các vấn đề kể trên. Khi sử dụng vagrant lập trình viên sẽ không cần phải cài đặt môi trường lên máy tính của họ, mọi thứ sẽ được cài đặt trên một máy tính ảo, máy ảo này có thể dễ dàng export ra một file (.box) và gửi cho các thành viên khác để import hoặc cũng có thể chia sẽ lên [Vagrant Cloud](https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1) để những người khác có thể download về sử dụng. 

Như vậy mọi việc trở nên rất đơn giản, với mỗi dự án sẽ có một cái box chuẩn đã được cài đặt đầy đủ các phần mềm và công cụ cần thiết, box này sẽ được chia sẽ với tất cả thành viên trong team. Vagrant chạy được trên nhiều hệ điều hành khác nhau, nên không cần quan tâm đến máy local sử dụng hệ điều hành nào miễn là có sử dụng chung một box vagrant, một thành viên sử dụng mac trong khi thành viên khác sử dụng windows hay ubuntu vẫn có thể làm việc chung với nhau trong cùng một dự án mà không hề có vấn đề gì xảy ra về mội trường cài đặt cả. 

Ghi nhớ rằng Vagrant không tạo ra và chạy máy ảo, nhiệm vụ đó thuộc về một bên khác gọi là provider. Nhiệm vụ chính của vagrant là tương tác với máy ảo được sinh ra bởi provider như khởi động/tắt máy ảo, login ssh vào máy ảo ... Vagrant có thể làm việc được với nhiều provider khác nhau như Virtualbox, VMware,aws... Virtualbox là provider được khuyên dùng vì nó hoàn toàn miễn phí và chạy được trên tất cả các hệ điều hành khác nhau. 

Tóm lại mọi developer trong cùng một dự án sẽ có môi trường phát triển hoàn toàn giống nhau.

### Cài đặt

#### Virtualbox
Download và cài đặt phiên bản mới nhất của Virtualbox tại [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

#### Vagrant
Download và cài đặt phiên bản mới nhất của Vagrant tại [http://www.vagrantup.com/downloads](http://www.vagrantup.com/downloads). Nếu cài đặt thành công thì có thể chạy được lệnh `vagrant` ở terminal.  

### Vagrant Cloud
Vagrantcloud là nơi lưu trữ box. Chúng ta có thể upload một box lên vagrantcloud để cho các thành viên khác download về để sử dụng. Ngoài ra vagrantcloud còn có thể quản lý được phiên bản của box, ví dụ khi cần cài thêm một phần mềm vào box, chúng ta upload lại box và nâng cấp version lên, các thành viên khác sẽ được tự động cập nhật phiên bản mới nhất của box đó. Tên một box trên vagrantcloud sẽ có dạng `USER/BOX_NAME`, trong đó USER là username của tài khoản user đó trên vagrantcloud.

### Sử dụng Vagrant

##### Khởi tạo dự án
```bash
mkdir vagrant_demo
cd vagrant_demo
vagrant init
```
Lệnh `vagrant init` sẽ sinh ra một file có tên là `Vagrantfile` lưu trữ các cấu hình của vagrant, khi chạy các lệnh khác của vagrant trong thư mục này nó sẽ dưa vào `Vagrantfile` để load các cấu hình cần thiết. 

##### Boxes
Box có thể hiểu đơn giản là một file nén của máy ảo. Sau khi chạy lệnh `vagrant init` chúng ta phải báo cho vagrant biết dự án đó sẽ sử dụng box nào. Đây là chỗ khai báo box trong `Vagrantfile`
```
config.vm.box = "base"
```
Ví dụ thay thế tên box `base` thành `ubuntu/trusty64`, box này sử dụng hệ điều hành ubuntu cơ bản chưa được cài đặt phần mềm gì cả, chúng ta có thể sử dụng box này để cài đặt thêm các thứ cần thiết rồi tạo ra một box mới trên vagrantcloud.

Chúng ta cũng có thể khởi tạo một dự án và khai báo luôn tên box cho dự án đó bằng cách
```
vagrant init ubuntu/trusty64
``` 

###### Quản lý box

- Thêm box mới
```
vagrant box add box_name duong_dan_den_file_box
```
Lệnh này sẽ thêm một box mới vào máy local bằng cách import một file box trong `duong_dan_den_file_box`, nếu không có tham số này vagrant sẽ tìm kiếm trên dựa theo tên box trên vagrantcloud về lưu trữ trên máy local để lần sau có thể sử dụng.

- Xóa box 
```
vagrant box remove box_name
```
Lệnh này remove một box khỏi máy local.

- Xem danh sách các box hiện có

```
vagrant box list
```
Lệnh này liệt kê tất cả các box đã được download hoặc import vào máy local.

- Export box
```
vagrant package
```
Lệnh này sẽ export máy ảo thành một box lưu trữ ở thư mục gốc của dự án. Các tham số : 
``` 
--base NAME        Tên của provider
 --output NAME      Tên của file sau khi export
 --include FILE...  Các file khác muốn export kèm với box
 --vagrantfile FILE Đưa vagrantfile vào luôn trong box
```

###### Làm việc với máy ảo

- Khởi động máy ảo
```
vagrant up
```

- Tắt máy ảo
```
vagrant hatl
```

- Khởi động lại máy ảo
```
vagrant reload
```

###### Đồng bộ thư mục
Chúng ta có thể cấu hình để đồng bộ giữa hai thư mục giữa máy thật và máy ảo, khi có bất kì thay đổi nào ở máy thật vagrant sẽ tự động đồng bộ vào máy ảo và ngược lại. Thư mục đầu tiên cần quan tâm nhất đó chính là source code, chúng ta không thể nào viết code trong máy ảo được do đó phải cài đặt để sao cho mỗi lần chỉnh sửa code sẽ được tự động cập nhật vào trong máy ảo.

```
config.vm.synced_folder "thu_muc_tren_may_that", "thu_muc_tren_may_ao"
```
Xem thêm [tại đây](https://docs.vagrantup.com/v2/synced-folders/index.html)

###### Networking
- Chuyển cổng
```
config.vm.network "forwarded_port", guest: 80, host: 8080
```
Ý nghĩa của config trên là khi chạy cổng 8080 trên máy thật thì tự động forward đến cổng 80 trên máy ảo.

- Private IP
```
config.vm.network "private_network", ip: "192.168.33.10"
```
Xem thêm các cấu hình khác về networking [tại đây](https://docs.vagrantup.com/v2/networking/index.html)

