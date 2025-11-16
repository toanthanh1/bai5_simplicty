# SoC - Empty

The Bluetooth SoC-Empty example is a project that you can use as a template for any standalone Bluetooth application.

> Note: this example expects a specific Gecko Bootloader to be present on your device. For details see the Troubleshooting section.

## Getting Started

To learn the Bluetooth technology basics, see [UG103.14: Bluetooth LE Fundamentals](https://www.silabs.com/documents/public/user-guides/ug103-14-fundamentals-ble.pdf).

To get started with Silicon Labs Bluetooth and Simplicity Studio, see [QSG169: Bluetooth SDK v3.x Quick Start Guide](https://www.silabs.com/documents/public/quick-start-guides/qsg169-bluetooth-sdk-v3x-quick-start-guide.pdf).

The term SoC stands for "System on Chip", meaning that this is a standalone application that runs on the EFR32/BGM and does not require any external MCU or other active components to operate.

As the name implies, the example is an (almost) empty template that has only the bare minimum to make a working Bluetooth application. This skeleton can be extended with the application logic.

The development of a Bluetooth applications consist of three main steps:

* Designing the GATT database
* Responding to the events raised by the Bluetooth stack
* Implementing additional application logic

These steps are covered in the following sections. To learn more about programming an SoC application, see [UG434: Silicon Labs Bluetooth ® C Application Developer's Guide for SDK v3.x](https://www.silabs.com/documents/public/user-guides/ug434-bluetooth-c-soc-dev-guide-sdk-v3x.pdf).

## Designing the GATT Database

The SOC-empty example implements a basic GATT database. GATT definitions (services/characteristics) can be extended using the GATT Configurator, which can be found under Advanced Configurators in the Software Components tab of the Project Configurator. To open the Project Configurator, open the .slcp file of the project.

![Opening GATT Configurator](image/readme_img1.png)

To learn how to use the GATT Configurator, see [UG438: GATT Configurator User’s Guide for Bluetooth SDK v3.x](https://www.silabs.com/documents/public/user-guides/ug438-gatt-configurator-users-guide-sdk-v3x.pdf).

## Responding to Bluetooth Events

A Bluetooth application is event driven. The Bluetooth stack generates events e.g., when a remote device connects or disconnects or when it writes a characteristic in the local GATT database. The application has to handle these events in the `sl_bt_on_event()` function. The prototype of this function is implemented in *app.c*. To handle more events, the switch-case statement of this function is to be extended. For the list of Bluetooth events, see the online [Bluetooth API Reference](https://docs.silabs.com/bluetooth/latest/).

## Implementing Application Logic

Additional application logic has to be implemented in the `app_init()` and `app_process_action()` functions. Find the definitions of these functions in *app.c*. The `app_init()` function is called once when the device is booted, and `app_process_action()` is called repeatedly in a while(1) loop. For example, you can poll peripherals in this function. To save energy and to have this function called at specific intervals only, for example once every second, use the services of the [Sleeptimer](https://docs.silabs.com/gecko-platform/latest/service/api/group-sleeptimer). If you need a more sophisticated application, consider using RTOS (see [AN1260: Integrating v3.x Silicon Labs Bluetooth Applications with Real-Time Operating Systems](https://www.silabs.com/documents/public/application-notes/an1260-integrating-v3x-bluetooth-applications-with-rtos.pdf)).

## Features Already Added to the SOC-Empty Application

The SOC-Empty application is ***almost*** empty. It implements a basic application to demonstrate how to handle events, how to use the GATT database, and how to add software components.

* A simple application is implemented in the event handler function that starts advertising on boot (and on connection_closed event). This makes it possible for remote devices to find the device and connect to it.
* A simple GATT database is defined by adding Generic Access and Device Information services. This makes it possible for remote devices to read out some basic information such as the device name.
* The OTA DFU software component is added, which extends both the event handlers (see *sl_ota_dfu.c*) and the GATT database (see *ota_dfu.xml*). This makes it possible to make Over-The-Air Device-Firmware-Upgrade without any additional application code.

## Testing the SOC-Empty Application

As described above, an empty example does nothing except advertising and letting other devices connect and read its basic GATT database. To test this feature, do the following:

1. Build and flash the SoC-Empty example to your device.
2. Make sure a bootloader is installed. See the Troubleshooting section.
3. Download the **EFR Connect** smartphone app, available on [iOS](https://apps.apple.com/us/app/efr-connect/id1030932759) and [Android](https://play.google.com/store/apps/details?id=com.siliconlabs.bledemo).
4. Open the app and choose the Bluetooth Browser.
   ![EFR Connect start screen](image/readme_img2.png)
5. Now you should find your device advertising as "Empty Example". Tap **Connect**.
   ![Bluetooth Browser](image/readme_img3.png)
6. The connection is opened, and the GATT database is automatically discovered. Find the device name characteristic under Generic Access service and try to read out the device name.
   ![GATT database of the device](image/readme_img4.png)

## Troubleshooting

### Bootloader Issues

Note that Example Projects do not include a bootloader. However, Bluetooth-based Example Projects expect a bootloader to be present on the device in order to support device firmware upgrade (DFU). To get your application to work, you should either 
- flash the proper bootloader or
- remove the DFU functionality from the project.

**If you do not wish to add a bootloader**, then remove the DFU functionality by uninstalling the *Bootloader Application Interface* software component -- and all of its dependants. This will automatically put your application code to the start address of the flash, which means that a bootloader is no longer needed, but also that you will not be able to upgrade your firmware.

**If you want to add a bootloader**, then either 
- Create a bootloader project, build it and flash it to your device. Note that different projects expect different bootloaders:
  - for NCP and RCP projects create a *BGAPI UART DFU* type bootloader
  - for SoC projects on Series 2 devices create a *Bluetooth Apploader OTA DFU* type bootloader

- or run a precompiled Demo on your device from the Launcher view before flashing your application. Precompiled demos flash both bootloader and application images to the device. Flashing your own application image after the demo will overwrite the demo application but leave the bootloader in place. 
  - For NCP and RCP projects, flash the *Bluetooth - NCP* demo.
  - For SoC projects, flash the *Bluetooth - SoC Thermometer* demo.

**Important Notes:** 
- when you flash your application image to the device, use the *.hex* or *.s37* output file. Flashing *.bin* files may overwrite (erase) the bootloader.

- On Series 2 devices SoC example projects require a *Bluetooth Apploader OTA DFU* type bootloader by default. This bootloader needs a lot of flash space and does not fit into the regular bootloader area, hence the application start address must be shifted. This shift is automatically done by the *Apploader Support for Applications* software component, which is installed by default. If you want to use any other bootloader type, you should remove this software component in order to shift the application start address back to the end of the regular bootloader area. Note, that in this case you cannot do OTA DFU with Apploader, but you can still implement application-level OTA DFU by installing the *Application OTA DFU* software component instead of *In-place OTA DFU*.

For more information on bootloaders, see [UG103.6: Bootloader Fundamentals](https://www.silabs.com/documents/public/user-guides/ug103-06-fundamentals-bootloading.pdf) and [UG489: Silicon Labs Gecko Bootloader User's Guide for GSDK 4.0 and Higher](https://cn.silabs.com/documents/public/user-guides/ug489-gecko-bootloader-user-guide-gsdk-4.pdf).


### Programming the Radio Board

Before programming the radio board mounted on the mainboard, make sure the power supply switch is in the AEM position (right side) as shown below.

![Radio board power supply switch](image/readme_img0.png)


## Resources

[Bluetooth Documentation](https://docs.silabs.com/bluetooth/latest/)

[UG103.14: Bluetooth LE Fundamentals](https://www.silabs.com/documents/public/user-guides/ug103-14-fundamentals-ble.pdf)

[QSG169: Bluetooth SDK v3.x Quick Start Guide](https://www.silabs.com/documents/public/quick-start-guides/qsg169-bluetooth-sdk-v3x-quick-start-guide.pdf)

[UG434: Silicon Labs Bluetooth ® C Application Developer's Guide for SDK v3.x](https://www.silabs.com/documents/public/user-guides/ug434-bluetooth-c-soc-dev-guide-sdk-v3x.pdf)

[Bluetooth Training](https://www.silabs.com/support/training/bluetooth)

## Report Bugs & Get Support

You are always encouraged and welcome to report any issues you found to us via [Silicon Labs Community](https://www.silabs.com/community).

2. NỘI DUNG

2.1. Quảng bá (Advertisement)

Quảng bá cung cấp cho thiết bị Bluetooth Low Energy (BLE) khả năng quảng bá bản thân,
sau đó có thể hình thành kết nối hoặc broadcast dữ liệu theo danh sách service hỗ trợ.

Hình 1. Minh họa quá trình advertising và scanning.

Bảng 1. Một số thông số quảng bá.

Thông số                  Giá trị                         Miêu tả
Advertisement interval    20 ms đến 10240 ms              Định nghĩa khoảng thời gian giữa các sự kiện quảng bá.
Discoverability mode      Not discoverable                Định nghĩa cách thiết bị khác nhìn thấy thiết bị quảng bá.
                          Generic discoverable
                          Limited discoverable
                          Broadcast
Connectability mode       Not connectable                 Định nghĩa liệu thiết bị quảng bá có kết nối hay không.
                          Directed connectable
                          Undirected connectable
Payload                   0 đến 31-byte                   Kích thước dữ liệu.

2.2. Định dạng gói tin

Preamble      Access Address    Packet Data Unit (PDU)    CRC
(1 bytes)     (4 bytes)         (2-255 bytes)             (3 bytes)

Hình 2. Cấu trúc gói tin quảng bá.

Dữ liệu quảng bá (AdvData) bao gồm một hoặc nhiều phần tử dữ liệu quảng bá
(Advertising Data elements). Dữ liệu này tuân theo định dạng Length Type Value:

Byte    Thành phần    Mô tả
Byte 1  Length        Chiều dài của phần tử (không bao gồm chính nó)
Byte 2  Type          Loại dữ liệu (theo chuẩn Bluetooth SIG)*
Byte 3-32 Value       Dữ liệu quảng bá: một hoặc nhiều byte, dữ liệu này được định nghĩa theo AD type

* :Page 12/418 "Assigned Numbers" Bluetooth® Document [2].

Bảng 2. Một số AD type thường dùng.

Type  Name                                         Reference
0x01  Flags                                        Core Specification Supplement, Part A, Section 1.3 [3]
0x02  Incomplete List of 16-bit Service or Service Class UUIDs  Core Specification Supplement, Part A, Section 1.1 [3]
0x03  Complete List of 16-bit Service or Service Class UUIDs    Core Specification Supplement, Part A, Section 1.1 [3]
0x04  Incomplete List of 32-bit Service or Service Class UUIDs  Core Specification Supplement, Part A, Section 1.1 [3]
0x05  Complete List of 32-bit Service or Service Class UUIDs    Core Specification Supplement, Part A, Section 1.1 [3]
0x08  Shortened Local Name                         Core Specification Supplement, Part A, Section 1.2 [3]
0x09  Complete Local Name                          Core Specification Supplement, Part A, Section 1.2 [3]
0x1A  Advertising Interval                         Core Specification Supplement, Part A, Section 1.15 [3]
0xFF  Manufacturer Specific Data                   Core Specification Supplement, Part A, Section 1.4 [3]

Ví dụ:

Raw advertising data (28 bytes)
02010603030918091409546865726D6F6D65746572204578616D706C65

Same data split into AD elements:
020106               -> type = 0x01 = flags, value = 0x06 = b'00000110'
03030918             -> type = 0x03 = list of 16-bit services, value = 0x1809 (Health Thermometer)
1409546865726D6F6D65746572204578616D706C65
                     -> type = 0x09 = complete local name, Value: "Thermometer Example"

Hình 3. Ví dụ phân tích dữ liệu của gói tin quảng bá.

2.3. Chương trình demo

1. Mở công cụ Simplicity Studio 5.
2. Chọn thiết bị thực hành: “EFR32xG21 2.4 GHz 20 dBm Radio Board (BRD4180B)”.
3. Chọn “Simplicity SDK Suite v2024.6.2”.
4. Tạo “Bluetooth - SoC Empty” Project.
5. Thay thế file các file trong project hiện tại bằng các file trong link bên dưới. (Chọn Copy files -> Overwrite all)
   https://drive.google.com/drive/folders/1ZPqHl_kiD6fI-ZGd1EYJ_SNei6fRUlPt?usp=sharing
6. Cài đặt Log (Phụ lục, mục 1).

7. Nội dung thực hiện

Chương trình thực hiện thiết lập và quảng bá gói tin từ EFR32xG21 cho các thiết bị xung quanh
với nội dung: Cờ, Mã số sinh viên và Tên thiết bị quảng bá.
Bên scanner sử dụng ứng dụng “Simplicity Connect” trên điện thoại để quét và hiển thị thông tin quảng bá từ EFR32xG21.

Trình tự thực hiện quảng bá như sau:

Khởi tạo advertising handle, cái này được cấp phát bởi bluetooth stack.
static uint8_t advertising_set_handle = 0xff;

Khởi tạo
sl_bt_advertiser_create_set(uint8_t *handle);

Cấu hình thời gian quảng bá
sl_bt_advertiser_set_timing(uint8_t advertising_set,
                            uint32_t interval_min,
                            uint32_t interval_max,
                            uint16_t duration,
                            uint8_t maxevents);

Cấu hình kênh quảng bá
sl_bt_advertiser_set_channel_map(uint8_t advertising_set,
                                 uint8_t channel_map);

Cài đặt nội dung gói tin
sl_bt_legacy_advertiser_set_data(uint8_t advertising_set,
                                 uint8_t type,
                                 size_t data_len,
                                 const uint8_t* data);

Bắt đầu quảng bá
sl_bt_legacy_advertiser_start(uint8_t advertising_set,
                              uint8_t connect);

Lưu ý: Để hiểu thêm về các hàm các bạn có thể nhấn giữ “Ctrl” và click vào hàm cần tìm hiểu,
chương trình sẽ đưa bạn đến với file header chứa hàm gốc và có phần comment ngay trên hàm đó.

Gói tin quảng bá được thiết lập như sau:

Flag                  Manufacturer Specific Data          Shortened/ Complete Local Name
len_flags  Type_flags val_flags  len_manuf  type_manuf  companyID  Student ID  Length-Type-Value
02         01         06         07         FF          02 FF      student_id  Local_name
3 bytes                         2 bytes    2 bytes     4 bytes     Name_length

Total: 11 bytes + Length of Local Name.

Giải thích code:

1. Xây dựng gói tin

*custom_adv.h
// Định dạng cho gói tin quảng bá
typedef struct {
    uint8_t len_flags;
    uint8_t type_flags;
    uint8_t val_flags;

    uint8_t len_manuf;
    uint8_t type_manuf;
    uint8_t company_id[2];

    uint8_t student_id[4];

    uint8_t len_name;
    uint8_t type_name;
    char name[NAME_MAX_LENGTH];
} CustomAdv_t;

*custom_adv.c
void fill_adv_packet(CustomAdv_t *pData, uint8_t companyID, uint8_t student_id, char *name)
{
    // Flag
    pData->len_flags = 0x02;
    pData->type_flags = 0x01;
    pData->val_flags = 0x06;  // LE General Discoverable Mode, BR/EDR Not Supported

    // Manufacturer Specific Data
    pData->len_manuf = 0x07;
    pData->type_manuf = 0xFF;
    pData->company_id[0] = 0x02;  // Company ID: 0x02FF
    pData->company_id[1] = 0xFF;

    // Student ID (4 bytes)
    pData->student_id[0] = (student_id >> 24) & 0xFF;
    pData->student_id[1] = (student_id >> 16) & 0xFF;
    pData->student_id[2] = (student_id >> 8)  & 0xFF;
    pData->student_id[3] = student_id & 0xFF;

    // Local Name
    size_t name_len = strlen(name);
    if (name_len > (NAME_MAX_LENGTH - 1)) {
        name_len = NAME_MAX_LENGTH - 1;
    }
    strncpy(pData->name, name, name_len);
    pData->name[name_len] = '\0';

    if (name_len == strlen(name)) {
        pData->type_name = 0x09;  // Complete Local Name
        pData->len_name = name_len + 1;
    } else {
        pData->type_name = 0x08;  // Shortened Local Name
        pData->len_name = name_len + 1;
    }

    // Calculate total length of advertising data
    pData->adv_size = 3 + 9 + pData->len_name;
}

Vì dữ liệu trong CustomAdv_t được quản lý theo từng byte, nên dữ liệu đầu vào phải cắt thành từng byte trước khi gán vào biến tương ứng.

Local Name: Tên thiết bị quảng bá.
Dựa trên chiều dài của chuỗi dữ liệu để xác định type cho local name:
- Incomplete (0x08): Chuỗi dữ liệu bị cắt ngắn.
- Complete (0x09): Chuỗi đầy đủ.

2. Chương trình xử lý ngắt cho timer

// Tạo vùng nhớ cho timer
static app_timer_t update_timer;

// Khởi tạo timer
sl_status_t sc;
sc = app_timer_start(&update_timer,
                     1000,               // 1000 ms
                     update_timer_cb,
                     NULL,
                     true);              // repeat
app_assert_status(sc);

// Callback cập nhật giá trị
static void update_timer_cb(app_timer_t *timer, void *data)
{
    (void)data;
    (void)timer;

    // Cập nhật dữ liệu quảng bá
    uint32_t student_id = 20211234;
    fill_adv_packet(&sData, FLAG, COMPANY_ID, student_id, "CustomADV");
    app_log("Student_ID: %08x\r\n", (unsigned int)student_id);
}

3. Trình tự thực hiện quảng bá gói tin

static uint8_t advertising_set_handle = 0xff;

// Create an advertising set
app_assert_status(sl_bt_advertiser_create_set(&advertising_set_handle));

// Set advertising interval to 100 ms
app_assert_status(sl_bt_advertiser_set_timing(
    advertising_set_handle,
    160,    // min interval (160 * 0.625 ms = 100 ms)
    160,    // max interval
    0,      // duration (infinite)
    0));    // max events

// Set channel map
app_assert_status(sl_bt_advertiser_set_channel_map(advertising_set_handle, 7));

// Add data to adv packet
fill_adv_packet(&sData, FLAG, COMPANY_ID, student_id, "CustomADV");
app_log("fill_adv_packet completed\n\r");

// Start advertising
app_assert_status(sl_bt_legacy_advertiser_start(
    advertising_set_handle,
    sl_bt_legacy_advertiser_connectable));

4. Kết quả đạt được

Kết quả khi xem trên console của tool Simplicity/MobaXterm.
fill_adv_packet completed
Student_ID: 20211234

5. Kết quả bên scanner sử dụng điện thoại thông minh.
- Kích hoạt Bluetooth.
- Kích hoạt Location.
- Mở ứng dụng Simplicity Connect.
- Tìm kiếm tên thiết bị đã cài đặt. Trong demo, EFR32xG21 quảng bá với tên “CustomADV”.

Kết quả hiển thị trên ứng dụng:
Tên thiết bị: CustomADV
Địa chỉ MAC thiết bị: B4:E3:F9:0A:4E:FF
RSSI: -45 dBm
Chu kỳ quảng bá: 100 ms
Flags: 0x06: LE General Discoverable Mode, BR/EDR Not Supported
Manufacturer Specific Data: Company Code: 0x02FF, Data: 0x20211234
Complete Local Name: CustomADV

Bài chuẩn bị

1. Tìm hiểu về chế độ quảng bá của BLE.
2. Cho biết cấu trúc Payload của gói tin quảng bá.

Bài thực hành

1. Xây dựng ứng dụng quảng bá thông tin trạng thái LED 0 và LED 1 với ba thông tin chính:
   Tên thiết bị, trạng thái LED 0 (1 Byte), và trạng thái LED 1 (1 Byte).
   Trạng thái LED 0 và LED 1 được điều khiển lần lượt bằng BUTTON 0 và BUTTON 1.

2. Xây dựng ứng dụng quảng bá thời gian hoạt động của thiết bị (tính từ lúc thiết bị được cấp nguồn)
   với định dạng GIỜ:PHÚT:GIÂY.

Tài liệu tham khảo

[1] Silicon Labs, “UG427: EFR32xG21 2.4 GHz 20 dBm Radio Board User's Guide”, Rev. 2.0, 2022.
[Online]. Available: https://www.silabs.com/documents/public/user-guides/ug427-brd4180b-user-guide.pdf

[2] Bluetooth SIG., “Assigned numbers”. 2024. [Online]. Available:
https://www.bluetooth.com/specifications/assigned-numbers/

[3] Bluetooth SIG., “Core Specification Supplement”. 2024. [Online]. Available:
https://www.bluetooth.com/specifications/specs/core-specification-supplement-10/

Phụ lục

1. Cài đặt Log

1. Mở Project Configurator bằng cách double-click vào file .slcp.
2. Tìm kiếm “USART” →“IO Stream: USART“ → Install.
3. Giữ nguyên “INSTANCE NAME” → Done.
4. Tìm kiếm “Board Control” → “Board Control” → Configure.
5. Kích hoạt “Enable Virtual COM UART”.
6. Tìm kiếm “log” → “Log” → Install.

7. Cách sử dụng.
#include "app_log.h"
app_log_info(“...”);
app_log_warning(“...”);
app_log(“...”);
------------------------------
Ví dụ:
#include "app_log.h"
...
int a = 10;
app_log_info(“value: %d\r\n”, a);