# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: Hoàng Văn Quân  Mã sinh viên: B24DTCN268

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Hai phần tử khớp liền nhau, xóa trúng `tail`, xóa hết danh sách về rỗng | `test_em_remove_all_lien_tiep_va_tail`, `test_em_remove_all_xoa_het_ve_rong` | Đỏ (`AssertionError` do bỏ sót node kế tiếp và không cập nhật `board.tail` khi xóa trúng cuối) | sửa | Luôn chạy `prev = prev.next` khi xóa và thiếu `if prev.next is board.tail: board.tail = prev`; sửa lại bỏ `prev = prev.next` ở nhánh xóa và cập nhật `board.tail` | Xanh (passed) |
| `count_with_prefix` | Bảng rỗng, đầu/cuối, khớp hết | Kiểm tra tay các trường hợp biên trên `count_with_prefix` | Xanh (passed) | giữ | Không có lỗi | Xanh (passed) |
| `oldest` | Bảng rỗng (`board.tail is None`) | `test_em_oldest_bang_rong` | Đỏ (`AttributeError: 'NoneType' object has no attribute 'value'`) | sửa | `return board.tail.value` lỗi khi `board.tail` là `None`; thêm `if board.tail is None: return None` | Xanh (passed) |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: 7 passed.

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

4 test mẫu của AI chỉ kiểm tra vài trường hợp cơ bản nên chưa đụng tới các trường hợp biên như bảng rỗng ở `oldest`, hai node khớp liền nhau hoặc xóa mất `tail` ở `remove_all`.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: Rà soát các trường hợp biên (bảng rỗng, đầu/cuối, khớp liền nhau, khớp toàn bộ) cho 3 hàm `remove_all`, `count_with_prefix`, `oldest` trên danh sách liên kết đơn.
- Chỗ không đồng ý và bằng chứng: AI gợi ý duyệt lại từ `head` sau mỗi lần xóa để tránh nhảy cóc, nhưng cách đó làm tốn công duyệt lặp; chỉ cần giữ nguyên `prev` sau khi xóa `prev.next` và cập nhật `board.tail` khi xóa trúng cuối là đủ.
