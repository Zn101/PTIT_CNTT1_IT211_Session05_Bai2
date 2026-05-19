1. Lấy danh sách sách (có phân trang & lọc theo tác giả)

* Method: GET
* URL: `/books`
* Query params: `?page=1&limit=10&author=Nguyen Van A`
* Status thành công: `200 OK`
* Status lỗi: `400 Bad Request` (tham số sai)

---

2. Lấy chi tiết một sách

* Method: GET
* URL: `/books/{id}`
* Query params: Không có
* Status thành công: `200 OK`
* Status lỗi: `404 Not Found` (không tồn tại sách)

---

3. Thêm sách mới

* Method: POST
* URL: `/books`
* Query params: Không có
* Status thành công: `201 Created`
* Status lỗi: `400 Bad Request` (thiếu dữ liệu)

---

4. Cập nhật toàn bộ thông tin sách

* Method: PUT
* URL: `/books/{id}`
* Query params: Không có
* Status thành công: `200 OK`
* Status lỗi: `404 Not Found` (không tìm thấy sách)

---

5. Cập nhật số lượng sách (chỉ 1 trường)

* Method: PATCH
* URL: `/books/{id}`
* Query params: Không có
* Status thành công: `200 OK`
* Status lỗi: `400 Bad Request` (quantity âm)

---

6. Xóa sách

* Method: DELETE
* URL: `/books/{id}`
* Query params: Không có
* Status thành công: `204 No Content`
* Status lỗi: `404 Not Found` (không tồn tại sách)

---

7. Lấy danh sách thẻ mượn của một sách

* Method: GET
* URL: `/books/{id}/loans`
* Query params: Không có
* Status thành công: `200 OK`
* Status lỗi: `404 Not Found` (không tồn tại sách)

---

8. Tạo thẻ mượn mới

* Method: POST
* URL: `/loans`
* Query params: Không có
* Status thành công: `201 Created`
* Status lỗi: `400 Bad Request` (thiếu bookId hoặc borrowerName)

---

9. Lấy chi tiết một thẻ mượn

* Method: GET
* URL: `/loans/{id}`
* Query params: Không có
* Status thành công: `200 OK`
* Status lỗi: `404 Not Found` (không tồn tại thẻ mượn)

---

10. Trả sách (cập nhật ngày trả)

* Method: PATCH
* URL: `/loans/{id}`
* Query params: Không có
* Status thành công: `200 OK`
* Status lỗi: `404 Not Found` (không tồn tại thẻ mượn)
