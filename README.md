# 🛡️ Báo cáo kiểm thử xâm nhập hệ thống mạng đơn giản  

## 📌 Nội dung báo cáo  
Báo cáo tập trung vào việc **xây dựng hệ thống mạng giả lập** và tiến hành **kiểm thử xâm nhập (Pentest)** để phát hiện, khai thác lỗ hổng và đưa ra biện pháp khắc phục.  
Hai lỗ hổng trọng tâm:  
- **CVE-2024-27348** – Apache HugeGraph RCE  
- **CVE-2022-21907** – Windows HTTP Protocol Stack RCE (IIS)  

---

## ⚙️ Công cụ sử dụng  
- **Firewall**: pfSense  
- **Hệ điều hành**: Ubuntu, Windows 10, Kali Linux  
- **Công cụ Pentest**: Nmap, Burp Suite, Nikto, Gobuster, Curl, Wireshark  

---

## 🌐 Thiết kế mạng  
Mạng giả lập gồm 3 vùng:  
- **WAN (172.20.0.0/24)**  
- **DMZ (100.20.0.0/24)**  
- **LAN (100.20.20.0/24)**  

Thành phần chính:  
- **Attacker**: Kali Linux  
- **Web Server**: Windows 10 (IIS)  
- **Database Graph Server**: Ubuntu (Apache HugeGraph)  
- **Firewall**: pfSense (cấu hình NAT, Floating IP, Rules)  

---

## 🔎 Quá trình kiểm thử  
1. **Thu thập thông tin & quét hệ thống** bằng Nmap, Gobuster, Nikto.  
2. **Xác định mục tiêu**:  
   - IIS Web Server (100.20.0.60)  
   - HugeGraph Server (100.20.20.45)  
3. **Khai thác lỗ hổng**:  
   - CVE-2024-27348: Tạo **reverse shell** và **backdoor** trên HugeGraph Server  
   - CVE-2022-21907: Làm **crash dịch vụ IIS** qua HTTP.sys  

---

## 🚨 Hậu quả & Biện pháp khắc phục  
- **Hậu quả**:  
  - RCE → Chiếm quyền điều khiển, đánh cắp dữ liệu, cài backdoor  
  - DoS → Làm gián đoạn dịch vụ web  
- **Biện pháp khắc phục**:  
  - Nâng cấp HugeGraph lên phiên bản 1.3.0+  
  - Cập nhật bản vá Microsoft (01/2022)  
  - Bật xác thực, cấu hình danh sách trắng IP/Port  
  - Kiểm soát firewall & lọc truy vấn độc hại  

---

## 📷 Minh họa  
Các hình ảnh quá trình thiết lập và kiểm thử được lưu trong thư mục **`images/`**.  

