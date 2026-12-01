# Ảnh sinh bằng AI

## Hai lần sinh ảnh

### Lần 1 — Stable Diffusion v1.5 trên Colab

- Model: `stable-diffusion-v1-5/stable-diffusion-v1-5`, chạy bằng `diffusers`, `torch.float16`; ảnh 768×432.
- Prompt đã dùng:
  - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Đã sinh 25 ảnh; giữ lại 22 sau khi loại 3 ảnh lỗi nặng: `g2_03.png` (nhòe), `g3_04.png` (xe méo) và `g5_03.png` (vật thể tiền cảnh hòa hình).
- Bộ cuối lấy 5 ảnh G1 từ lần này; đổi tên từ `g1_00`–`g1_04` thành `g1_01`–`g1_05`.

### Lần 2 — ChatGPT ImageGen

- Đã sinh 25 ảnh, 5 ảnh mỗi nhóm; PNG 1672×941. Ảnh đều mở được và không phát hiện lỗi tệp.
- Prompt theo tình huống, mở rộng thêm góc nhìn dashcam ngang tầm mắt và bối cảnh đường phố Việt Nam:
  - G2: phố Hà Nội ban đêm, mưa lớn, người qua đường và phản chiếu trên mặt đường ướt.
  - G3: ngõ Việt Nam hẹp ban ngày, có xe đỗ và người đi bộ.
  - G4: đường có sương mù, xe buýt và xe con phía trước, người bên đường.
  - G5: phố đông giờ cao điểm, có xe buýt, ô tô và người đi bộ.
- Bộ cuối lấy 20 ảnh G2–G5; 5 ảnh G1 của lần này không dùng để giữ G1 từ lần sinh đầu như yêu cầu.

## Bộ ảnh nộp và kiểm tra

| Nhóm | Nguồn trong bộ cuối | Số ảnh |
|---|---|---:|
| G1 | Stable Diffusion v1.5, lần 1 | 5 |
| G2 | ChatGPT ImageGen, lần 2 | 5 |
| G3 | ChatGPT ImageGen, lần 2 | 5 |
| G4 | ChatGPT ImageGen, lần 2 | 5 |
| G5 | ChatGPT ImageGen, lần 2 | 5 |

- `ai_images/` có 25 ảnh, đủ 5 nhóm và mỗi nhóm có 5 ảnh. Kích thước giữ nguyên theo nguồn: G1 768×432; G2–G5 1672×941.
- `ai_images/boxes.xml` có đủ 25 ảnh, đúng tên và kích thước; XML đọc được, mọi box nằm trong biên ảnh và không có box nhỏ hơn 20×20 px.
- Tổng 156 box: 83 `person`, 56 `car`, 17 `bus`. Xe máy/xe đạp không được gán riêng; người lái xe hai bánh được gán `person` khi nhìn thấy rõ.
- G1 được rà và vẽ lại box thủ công. Các box nháp YOLO26n của G2–G5 được rà qua overlay; đã bỏ box xe trùng ở `g4_01.png` và box trùng trên ô tô đen ở `g5_02.png`. Box bus bị YOLO nhận nhầm thành truck ở `g4_03.png` đã được sửa thành `bus`.
- Box đã hiệu chỉnh thủ công có `source=fixed`; box còn lại giữ `source=auto` để ghi rõ nguồn YOLO26n. Box bị che đáng kể được đánh dấu `occluded`; vật chạm mép ảnh được đánh dấu `truncated`.

## Lỗi còn gặp và so với CARLA

- G1 từ Stable Diffusion có cấu trúc xe/người kém ổn định hơn bộ GPT; một số ảnh có trẻ em ở cạnh xe buýt/xe van thay vì thật sự bước ra từ sau xe.
- G2–G5 của ImageGen rõ và đồng nhất góc dashcam hơn, nhưng vẫn có cảnh đông làm người và xe chồng lấp; ảnh sương mù khiến vật thể xa khó phân biệt. Biển hiệu và chi tiết nền có thể bị méo.
- So với CARLA, bộ AI bổ sung bối cảnh phố Việt Nam, ngõ hẹp, mưa đêm, sương mù và giờ cao điểm. CARLA có nhãn/mask mô phỏng nhất quán hơn; ảnh AI tự nhiên hơn về cảnh đời thường nhưng hình học và độ che khuất không đồng đều.
- YOLO26n được dùng làm nhãn khởi đầu cho G2–G5, không phải ground truth. Đã rà overlay và sửa các lỗi rõ, nhưng các box trong cảnh đông hoặc có sương vẫn nên được người gán nhãn kiểm tra ở độ phân giải đầy đủ trước khi dùng huấn luyện.
