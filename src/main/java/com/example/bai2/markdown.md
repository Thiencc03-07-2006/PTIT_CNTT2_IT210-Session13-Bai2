### 1. Vì sao Hibernate bắt buộc phải có @Id?
Hibernate hoạt động theo mô hình **Entity Identity**:

* Mỗi object ↔ 1 dòng duy nhất trong bảng
* **Hibernate cần một khóa chính để:**
    * Phân biệt các entity trong Persistence Context
    * Theo dõi trạng thái (Transient → Persistent → Detached)
    * Thực hiện update, delete, merge

**Nếu không có @Id:**
* Hibernate không biết object nào tương ứng với row nào
* Không thể generate SQL UPDATE / DELETE
* **=> lỗi:** `"No identifier specified for entity"`

### 2. Làm sao đổi tên bảng trong DB?
Hibernate mặc định:
`Class: Medicine` → `Table: Medicine`

Nhưng bạn cần:
`medicines`

**Giải pháp:**
`@Table(name = "medicines")`

Annotation này cho phép:
* Override tên bảng
* Tránh phụ thuộc naming strategy mặc định