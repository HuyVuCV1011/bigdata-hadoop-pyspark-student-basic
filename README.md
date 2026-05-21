# Tài Liệu Thực Hành Big Data: Hadoop, Pig, Hive & PySpark

Tài liệu hướng dẫn cài đặt, thực hành lab và bài tập thuộc khóa học xử lý và phân tích dữ liệu lớn (Big Data). Bộ bài giảng được thiết kế theo lộ trình từ nền tảng Hadoop, xử lý MapReduce với Apache Pig, truy vấn SQL-like với Hive cho đến phân tích dữ liệu nâng cao sử dụng Apache Spark (PySpark).

---

## 📋 Lộ Trình Học Tập (Lesson Order)

Các bài học được sắp xếp theo thứ tự từ cơ bản đến nâng cao để người học dễ dàng tiếp cận:

| Thứ tự | Chủ đề bài học | Tệp hướng dẫn | Công nghệ / Thư viện sử dụng |
| :--- | :--- | :--- | :--- |
| **01** | Cài đặt Hadoop & Hive 3.1.3 | [01_Hadoop_Hive_Guide.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/01_Hadoop_Hive_Guide.md) | Ubuntu, Java 8, Hadoop 3.4.2, Hive 3.1.3 (Derby Metastore) |
| **02** | Cài đặt và thực hành Apache Pig | [02_Hadoop_Pig_Latin_Guide.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/02_Hadoop_Pig_Latin_Guide.md) | Ubuntu, Apache Pig 0.17.0, Grunt Shell, HDFS |
| **03** | Bài tập thực hành Pig Latin | [03_Exercise_Pig_Latin.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/03_Exercise_Pig_Latin.md) | Pig Latin (Local mode & MapReduce mode) |
| **04** | Thực hành PySpark cơ bản | [04_PySpark_Basic_Guide.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/04_PySpark_Basic_Guide.md) | Google Colab, PySpark DataFrame, SparkSession |
| **05** | Bài tập PySpark & Spark SQL | [05_Exercise_PySpark_Basic.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/05_Exercise_PySpark_Basic.md) | PySpark API, Spark SQL, Window Functions |
| **06** | Case Study: Phân tích siêu thị | [06_Case_Study_Supermarket_Sales.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/06_Case_Study_Supermarket_Sales.md) | PySpark MLlib, K-Means Clustering, Linear Regression |
| **07** | Case Study: Phân cụm khách hàng | [07_Case_Study_Customer_Segmentation.md](file:///Users/mac/Data/MindX/teaching/hadoop-course-main/07_Case_Study_Customer_Segmentation.md) | PySpark ML, StandardScaler, StringIndexer, Matplotlib |

---

## 🛠️ Yêu Cầu Môi Trường (Prerequisites)

Tài liệu được xây dựng để thực hành trên hai môi trường chính:

### 1. Ubuntu (Khuyên dùng cho Phần 01, 02, 03)
*   **Hệ điều hành**: Ubuntu 20.04 LTS hoặc 22.04 LTS (khuyến nghị chạy trên WSL2 hoặc máy ảo VMware/VirtualBox).
*   **Java**: OpenJDK 8 (bắt buộc cho tương thích Hadoop 3.x và Hive/Pig).
*   **Hadoop**: Phiên bản 3.4.2.
*   **Hive**: Phiên bản 3.1.3 (sử dụng Derby Metastore).
*   **Pig**: Phiên bản 0.17.0.

### 2. Google Colab / Python (Khuyên dùng cho Phần 04, 05, 06, 07)
*   **Python**: Phiên bản 3.8 trở lên.
*   **Thư viện**: `pyspark`, `findspark`, `pandas`, `matplotlib`.
*   *Lưu ý: Bạn không cần cài đặt Hadoop cục bộ nếu thực hành phần PySpark trên Google Colab.*

---

## 💡 Lưu Ý Quan Trọng Khi Thực Hành
1.  **Sao lưu trước khi chỉnh sửa**: Trước khi sửa các file cấu hình như `core-site.xml`, `hdfs-site.xml` hay `hive-site.xml`, hãy luôn tạo bản sao lưu (`.bak`).
2.  **Định dạng file cấu hình**: Khi tạo file XML trên Linux, tránh copy-paste trực tiếp từ tài liệu Word/PDF vì dễ gây lỗi encoding. Hãy sử dụng lệnh `cat > filename.xml << 'EOF'` được cung cấp trong hướng dẫn.
3.  **Khởi động dịch vụ HDFS**: Apache Hive và Apache Pig (MapReduce mode) yêu cầu Hadoop Namenode và Datanode phải đang chạy (`jps` hiển thị đầy đủ dịch vụ).
4.  **Giải phóng tài nguyên Spark**: Luôn gọi `spark.stop()` ở cuối mỗi phiên làm việc PySpark để tránh rò rỉ tài nguyên hệ thống hoặc bộ nhớ.

---

**Tác giả:** Trần Huy Vũ  
**Ngày cập nhật cuối:** 06 Tháng 01, 2026  
**Phiên bản tài liệu:** 1.0  
