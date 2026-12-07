# log --oneline
ca5a49e (HEAD -> main) merge feature/semantic-layout to main
9a4d41c (feature/semantic-layout) feat: change div to semantic tags
4a978f6 merge: feature/nav-menu to main
11b61f2 (feature/nav-menu) feat: upgrade navigation menu using ul li
9ae4c8c init: store legacy code
bafa834 init: README.md

# log --graph
   commit ca5a49ecb01261ad231de036f93a615ca7d920b6 (HEAD -> main)
|\  Merge: 4a978f6 9a4d41c
| | Author: hieupdm-cyber <sp.hieupdm@gmail.com>
| | Date:   Mon Dec 7 11:01:29 2026 +0700
| | 
| |     merge feature/semantic-layout to main
| | 
| * commit 9a4d41cf21487c80caaf58350d38b96f7b6b173a (feature/semantic-layout)
|/  Author: hieupdm-cyber <sp.hieupdm@gmail.com>
|   Date:   Mon Dec 7 11:00:48 2026 +0700
|   
|       feat: change div to semantic tags
|   
*   commit 4a978f660d40c30e5e4049915a1d6f38dd0c4a62
|\  Merge: 9ae4c8c 11b61f2
| | Author: hieupdm-cyber <sp.hieupdm@gmail.com>
| | Date:   Mon Dec 7 10:54:49 2026 +0700
| | 
| |     merge: feature/nav-menu to main
| | 
| * commit 11b61f2a39c1f4e787fcd84ee42f6b61f57c0f85 (feature/nav-menu)
|/  Author: hieupdm-cyber <sp.hieupdm@gmail.com>
|   Date:   Mon Dec 7 10:53:56 2026 +0700
|   
|       feat: upgrade navigation menu using ul li
| 
* commit 9ae4c8c2c8b90122f48f603b10fe271c5a20b307
| Author: hieupdm-cyber <sp.hieupdm@gmail.com>
| Date:   Mon Dec 7 10:48:32 2026 +0700
| 
|     init: store legacy code
| 
* commit bafa8344d48e98b0b88cdbcdb378d37ec2f65f05
  Author: hieupdm-cyber <sp.hieupdm@gmail.com>
  Date:   Mon Dec 7 10:47:53 2026 +0700
  
      init: README.md

# Discussion
1. Tại sao dùng <article> thay vì <section>?
Em dùng <article> vì mỗi dịch vụ có nội dung độc lập, có thể tồn tại và có ý nghĩa khi tách khỏi trang web. Trong khi đó, <section> dùng để nhóm các nội dung có chung chủ đề.

2. Nếu tạo nhánh thứ hai mà quên checkout về main thì sao?
Nhánh thứ hai sẽ kế thừa toàn bộ nội dung và lịch sử commit của nhánh thứ nhất. Điều này khiến hai tính năng không còn độc lập, gây khó khăn khi kiểm thử, review và merge code.

3. Khi nào sử dụng <ol> thay vì <ul> cho điều hướng?
Em sử dụng <ol> khi thứ tự các mục điều hướng có ý nghĩa. Ví dụ: quy trình mua hàng gồm Giỏ hàng → Thông tin giao hàng → Thanh toán → Xác nhận đơn hàng.
