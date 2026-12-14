# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1\. current ở đâu? prev\_song() hiện tại đi theo chiều nào?

Sau play\_first(), current ở ZM001; sau next\_song(), nó ở ZM002.  
Mã cũ của prev\_song() lại dùng self.current.next, nên chuyển tới ZM003  
thay vì lùi về ZM001.

## 2\. Dòng lệnh cần sửa trong prev\_song

Đổi self.current = self.current.next thành  
self.current = self.current.prev.

## 3\. Lần bấm "Bài trước" thứ hai và AttributeError

Sau lần bấm trước đó, mã cũ để current ở ZM003. Lệnh gán  
self.current = self.current.next khiến current thành None, vì ZM003  
là bài cuối và next của nó không có node. Dòng return đọc  
self.current.value, tức None.value, nên báo  
AttributeError: 'NoneType' object has no attribute 'value'.

Sau đó trình phát không còn biết bài nào đang phát vì current đã bị gán  
thành None. Cần kiểm tra biên trước khi dời con trỏ để giữ nguyên bài hiện  
tại nếu không thể chuyển.

## 4\. Điều kiện nhận biết hai đầu danh sách

Khi current khác None, current.next is None nghĩa là đang ở bài cuối;  
current.prev is None nghĩa là đang ở bài đầu.

## 5\. Trình phát mới mở

current ban đầu là None. Mã cũ của next\_song() truy cập  
self.current.next ở dòng gán self.current = self.current.next, nên báo  
AttributeError: 'NoneType' object has no attribute 'next'.

## 6\. Danh sách trống

play\_first() gán current = head, nên khi danh sách trống, current là  
None; mã cũ sau đó đọc self.current.value và báo AttributeError.  
Phương thức cần trả về Danh sách phát đang trống. nếu current là None.

## 7\. Số bước mỗi lần bấm

Danh sách liên kết đôi cho phép chuyển qua next hoặc prev trong O(1)  
bước, dù danh sách có 3 hay 3.000 bài. Với danh sách liên kết đơn, muốn lùi  
phải đi từ đầu danh sách để tìm node đứng trước current, nên tốn O(n) bước  
trong trường hợp xấu nhất.

## Bảng trạng thái

| Thao tác | current trước | current sau | Thông báo trả về |
| --- | --- | --- | --- |
| play\_first() | None | ZM001 | Đang phát: ZM001 |
| next\_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev\_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev\_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next\_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |