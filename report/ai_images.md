# Ảnh sinh bằng AI

- Model / công cụ:

  | Công cụ | Model, thông số | Ảnh giữ lại |
  |---|---|---|
  | Stable Diffusion XL | `stabilityai/stable-diffusion-xl-base-1.0`, steps 30, CFG 6.5, 1344×768, có negative prompt | `g3_01`–`g3_06`, `g4_01`–`g4_06`, `g5_01`, `g5_04`, `g5_06` (15 ảnh) |
  | Krea | Krea 3, 2736×1536 | `g1_01`–`g1_04` (4 ảnh) |
  | Tensor | Z-Image-Turbo. `g2_03`: 2736×1536; 4 ảnh còn lại: 512×768 (ảnh dọc) | `g2_03`–`g2_06`, `g5_02` (5 ảnh) |

  **Gán nhãn:** gán nháp bằng SAM 3 (`facebook/sam3`; ngưỡng person 0.45, car 0.45, bus 0.50; chạy cả ảnh và 6 tile), lọc box trùng và box nhầm, sau đó sửa bằng trình gán nhãn của lab. Xe van ở `g1_02` được gán `car`. Nhãn cuối nằm trong [ai_images/boxes.xml](../ai_images/boxes.xml).

  | Lớp | Số box cuối |
  |---|---:|
  | `person` | 111 |
  | `car` | 178 |
  | `bus` | 25 |
  | **Tổng** | **314** |

  So với bản nháp 350 box, bước sửa trên trình gán nhãn bỏ 38 box và thêm 2 box mới (tính cả box đổi tọa độ hoặc lớp). Các thay đổi về box nằm ở G1, G2 và G3; ở G4 và G5, lớp và tọa độ giữ nguyên như bản nháp.

  **Hạn chế của nhãn:** `g3_03` còn thiếu box cho hai người đi chung xe máy bên phải ảnh. Ở ảnh đông như G5, nhiều người và xe ở xa chưa có box; box nhỏ, bị che và cờ `occluded` chưa được kiểm tra hết từng cái.

- Prompt (ghi các prompt đã dùng): prompt và seed của từng ảnh nằm trong [ai_images/prompts.csv](../ai_images/prompts.csv). `g1_01` chưa lưu lại prompt. Prompt chính của mỗi nhóm:
  - G1 (Krea): `A narrow residential street in Vietnam ... A small Vietnamese child about 5 years old is stepping out from behind the rear of the bus into the road, half of the body still hidden by the bus.`
  - G2 (Tensor): `Hanoi street at night in heavy rain. One adult holding an umbrella in their hand is walking across the road from left to right, full body clearly visible.`
  - G3 (SDXL): `dashcam photo, view from car windshield, realistic, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4 (SDXL): `dashcam photo, view from car windshield, realistic, Vietnamese road in dense fog, bus and cars ahead, person on roadside`, và biến thể ngược sáng: `Vietnamese city road, strong low sun backlight, glare, bus, cars and pedestrian silhouettes`
  - G5 (SDXL, Tensor): `dashcam photo, view from car windshield, realistic, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`

- Số ảnh sinh ra: 39 (SDXL 30, Krea 4, Tensor 5), không tính các lần thử không lưu lại.
- Số ảnh giữ lại: 24 (G1: 4, G2: 4, G3: 6, G4: 6, G5: 4).

  15 ảnh SDXL bị loại: cả 6 ảnh G1 (không thấy trẻ em bước ra từ sau xe buýt), cả 6 ảnh G2 (không có người băng qua đường rõ ràng), và `g5_02`, `g5_03`, `g5_05` của đợt SDXL (góc nhìn từ trên cao, không giống dashcam). Tên các ảnh mới dùng lại số thứ tự của ảnh đã loại.

- Lỗi thường gặp ở ảnh AI:
  - **Không theo quan hệ không gian trong prompt:** SDXL không tạo được trẻ em ló ra từ sau xe buýt ở cả 6 ảnh. Nhiều ảnh thiếu người dù prompt có yêu cầu, kể cả `g4_01`–`g4_04` đang giữ lại (có sương nhưng không thấy người bên đường). `g4_01` không có vật thể nào để gán box.
  - **Vật thể vô lý:** một ảnh G2 đã loại có chiếc ô lơ lửng trên xe buýt, không có người cầm. Người ở xa hay bị nhòe hoặc méo (thấy rõ khi gán nhãn `g3_06`).
  - **Chữ và biển số giả:** biển hiệu là chữ vô nghĩa, biển số ở `g1_01` không đúng kiểu Việt Nam.
  - **Sai bối cảnh:** một số ảnh SDXL đã loại có chữ giống chữ Hán hoặc vô lăng bên phải. Xe buýt và biển số vàng ở `g2_06` không giống ở Việt Nam.
  - **Góc máy:** khi tả cảnh đông, SDXL hay đặt camera cao hơn tầm xe.
  - **Chưa đúng hẳn kịch bản (vẫn giữ):** ở `g1_01` trẻ gần như không bị che; ở `g2_06` người đi dọc hông xe buýt hơn là băng qua đường.
  - **Không đồng nhất kích thước:** 4 trong 5 ảnh Tensor là ảnh dọc 512×768, người và xe ở xa rất nhỏ, khó gán box.
  - **Lỗi khi gán nháp bằng SAM 3:** táp-lô, nắp capô hoặc khung nội thất xe bị nhận là `car`; người ngồi trong xe và mặt người trên biển quảng cáo bị nhận là `person`; một vật ở xa có hai box; mảng tối, đồ vật hoặc xe máy dựng bị nhận là người hoặc ô tô; xe lớn ở xa dễ lẫn giữa `car` và `bus`.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** có bối cảnh Việt Nam (ngõ hẹp, dây điện chằng chịt, xe máy, giờ tan tầm). Đa dạng hơn về xe buýt, người, phố và ánh sáng, trong khi lô CARLA lặp một mẫu xe buýt và một người đi bộ chính. Mưa rơi, giọt nước trên kính và mặt đường phản chiếu ở `g2_03` thể hiện rõ, điều lô CARLA không đạt. Có trẻ em, người che ô và người mặc áo mưa, là các tình huống CARLA còn thiếu.
  - **Kém:** không có nhãn sẵn. CARLA cho box và mask từ mô phỏng, còn ảnh AI phải gán nháp rồi rà tay, tốn công nhất ở ảnh đông như `g5_04`, và box vật nhỏ, bị che dễ sai hoặc sót. Không điều khiển được khoảng cách, góc camera, vị trí và mức che khuất; muốn đúng tình huống phải sinh lại và lọc. Khó tái lập, nhất là các ảnh không lưu seed. Hình học và vật thể ở xa có thể sai dù nhìn tổng thể giống ảnh thật.
