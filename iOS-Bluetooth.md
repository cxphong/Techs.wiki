1. **iOS có support bluetooth classic (2.0) không?**

    Có, nhưng phải thông qua MFI. Hiện tại iOS chỉ support SDK CoreBluetooth & SDK này chỉ dùng cho ble.

2. **iOS có support 4.2 không?**

    Chỉ suppport từ iphone 6 về sau (Chưa kiểm chứng)
    http://appleinsider.com/articles/15/10/09/apple-officially-adds-bluetooth-42-support-to-iphone-6-6-plus-ipad-air-2

3. **Số lượng connection tối đa mà iOS có thể thực hiện?**

    Không giới hạn.

4. **BLE có chạy trên máy ảo iOS được không?**

   Không.

5. **Cách tăng tốc độ write trên iOS?**

   Write với type **No Response** iOS sẽ gửi 4 packets với mỗi connection interval.

   Ví dụ: 

        1 connection interval là 20 ms, 1 packet là 20 bytes
        Khi đó tốc độ là: (1000/20) * 200 * 4 = 4000 bytes/s = 3.9 KB/s

6. **Thông tin về connection inverval?**

    https://developer.apple.com/library/content/qa/qa1931/_index.html

    https://developer.apple.com/hardwaredrivers/BluetoothDesignGuidelines.pdf

6. **Hành vi của iOS khi app chạy ngầm & app bị kill?**
    
    
