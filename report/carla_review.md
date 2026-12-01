# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang gần kín phần đường; một người lớn ở giữa thân xe, hoàn toàn lộ ra. Mặt đường có ánh phản chiếu dưới đèn nhưng không thấy hạt mưa; hợp cảnh đêm có xe buýt chắn tầm nhìn, song không thấy xe con.
- Nhận xét nhãn: Overlay bus và person khớp khá sát; người cao khoảng 128 px nên nhãn rõ. Các xe khác trong JSON đều không có pixel nhìn thấy, vì vậy ảnh chưa thể hiện xe con phía trước như kịch bản.
- Cần cải thiện kịch bản: Tạo thêm frame liên tiếp lúc người còn sau xe buýt, chỉ ló ra một phần rồi mới bước vào làn; thêm mưa nhìn thấy được và một xe con có phần thân rõ trong ảnh.
## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt ở rất gần, chiếm gần hết khung; người đi bộ đứng sát phía trước xe, lệch phải. Đường tối có vẻ ẩm và tường sáng kiểu hầm; không thấy mưa, cũng không thấy xe con rõ.
- Nhận xét nhãn: Box bus và person ăn theo hình trong overlay; người không bị che. Hình xe buýt lớn làm cảnh nguy hiểm có, nhưng nhãn không có vật thể nhỏ nào để kiểm tra trường hợp bị khuất.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt xa hơn ở một phần ảnh và sinh chuỗi người ló ra từ sau đầu xe; thay một số cảnh hầm bằng đường phố Town03 ngoài trời có mưa rõ.
## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh đường đô thị mở, xe buýt chắn ngang; một người đi bộ ở gần giữa khung và lộ toàn thân. Đèn đường bật nhưng mặt đường không có dấu mưa rõ; nền nhà và xe buýt khá sáng so với trời tối.
- Nhận xét nhãn: Mask và box của bus/person khớp viền nhìn thấy; không thấy xe hoặc người nào khác cần nhãn. Người đứng trước thân xe chứ chưa ở pha vừa xuất hiện khỏi vùng khuất.
- Cần cải thiện kịch bản: Đổi vị trí người sang phía sau đầu hoặc đuôi xe buýt rồi lấy nhiều frame khi người bước qua; thêm biến thể mưa vừa/nặng để kiểm tra ảnh hưởng lên độ tương phản.
## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt chắn ngang gần một thân cây; người đi bộ hiện ở phía trái xe. Một xe con nhỏ ở xa bên phải, đường bóng nhẹ dưới đèn; bối cảnh tối nhưng không có mưa nhìn thấy.
- Nhận xét nhãn: Bus/person có mask và box sát vật. Xe con đỏ phía phải cũng được gán nhãn; đây là một trong số ít ảnh có xe khác đủ phân biệt để đối chiếu.
- Cần cải thiện kịch bản: Tăng số ảnh có xe con ở nhiều cự ly và góc khác nhau; cho người đi bộ bắt đầu khuất sau thân cây hoặc xe buýt thay vì luôn đứng trọn vẹn trước xe.
## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, bị cắt sát mép trái và gần phủ hết chiều ngang; người đi bộ đứng rõ ở giữa làn. Vỉa hè có chậu cây, mặt đường sáng bóng nhẹ; không thấy mưa hay xe con rõ.
- Nhận xét nhãn: Box bus/person nhìn khớp. Có một nhãn car chỉ cao khoảng 5 px, visibility 0.01, hiện thành một vệt dưới gầm xe; nên xem đây là ca gần như bị che hoàn toàn, không dùng như mẫu xe con rõ.
- Cần cải thiện kịch bản: Giữ ảnh này trong nhóm ca che khuất nếu mục tiêu là kiểm tra nhãn, nhưng tách khỏi mẫu huấn luyện chính hoặc áp dụng ngưỡng visibility nhất quán; bổ sung frame xe con ló ra đủ để có box ổn định.
## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt nằm ngang giữa đường khu dân cư, một người ở trước phần giữa xe; hai bên có hàng rào và nhà. Đường có ánh bóng nhưng không có mưa rõ, cảnh và vị trí người gần với nhiều ảnh khác trong lô.
- Nhận xét nhãn: Overlay bus và person khớp sát, người nhìn thấy toàn thân. Không có xe con nào hiện rõ; ảnh chủ yếu cung cấp lại cặp bus–person.
- Cần cải thiện kịch bản: Đổi hướng và khoảng cách xe buýt, thay vị trí người từ giữa sang phía sau đầu xe, đồng thời thêm xe con chạy ngang để tăng biến thiên thay vì lặp cùng bố cục ngang.
## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn đường cạnh vỉa hè; người đi bộ ở gần đầu xe. Một xe con xanh bị cắt ở mép trái, và có vật thể rất nhỏ nằm dưới gầm; nền đô thị tối, mặt đường hơi bóng nhưng không thấy mưa.
- Nhận xét nhãn: Bus/person được phủ nhãn đúng. Xe con ở trái có box bám vùng nhìn thấy; một nhãn car khác chỉ cao 18 px, visibility 0.18, nên cần đánh dấu là vật thể nhỏ/bị che nhiều thay vì xem như nhãn chắc chắn.
- Cần cải thiện kịch bản: Giữ xe con mép trái làm ca cắt khung, nhưng tạo thêm phiên bản xe hiện đầy đủ; rà riêng các box thấp hơn ngưỡng visibility trước khi đưa vào tập huấn luyện.
## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Đây là cảnh hầm/nhà xe sáng đèn, xe buýt nằm ngang sát camera và người đi bộ ở phía trước gần bánh sau. Mặt sàn phản sáng rõ, nhưng không thấy mưa; không khí trong nhà khác bối cảnh mưa ngoài đường của S-01.
- Nhận xét nhãn: Box bus và person khá sát. Có nhãn car chỉ khoảng 38×9 px, visibility 0.03, gần như một dải ở dưới xe; cần xem là ca cực khó hoặc loại khỏi nhãn xe hữu ích.
- Cần cải thiện kịch bản: Giảm số cảnh nhà xe kín, ưu tiên đường ngoài trời Town03; nếu muốn giữ vật thể này thì sinh thêm frame xe con không bị xe buýt che gần hết.
## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn ngang giữa phố có nhà cao tầng; người đi bộ ở trước thân xe, hơi lệch phải. Cảnh sáng hơn một số ảnh khác và đường khá khô/không thấy mưa; không có xe khác nổi bật.
- Nhận xét nhãn: Overlay bus và người bám hình tốt, không thấy thiếu nhãn nào rõ ràng. Người ở gần bus nhưng vẫn lộ trọn thân, chưa tạo được pha bị che khuất.
- Cần cải thiện kịch bản: Bổ sung khung người bị xe buýt che một phần và xe con ở khoảng cách trung bình; giữ ít cảnh sáng như mẫu cân bằng cho nhóm đêm mưa.
## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong và lề cỏ tạo bố cục khác hơn; xe buýt vẫn chắn ngang, người đi bộ ở gần bánh sau. Mặt đường ướt phản chiếu đèn, không thấy giọt mưa; không có xe con rõ trong khung.
- Nhận xét nhãn: Bus/person có mask và box hợp lý. Người khá rõ dù ở sát xe; không có nhãn xe khác để kiểm tra độ đầy đủ của lớp car.
- Cần cải thiện kịch bản: Khai thác đường cong này với bus ở xa hơn và người vừa bước khỏi vùng khuất; thêm một xe con đi ngược chiều để mô phỏng mật độ giao thông yêu cầu.
## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt ngang đường trong khu có cây và nhà; một người đứng giữa làn, toàn thân rõ. Đèn đường chiếu lên mặt đường nhưng không có mưa thấy được; bố cục gần giống nhiều ảnh bus–người khác.
- Nhận xét nhãn: Overlay bus/person khớp với hình, nhãn không bị thiếu rõ ràng. Chỉ có một người và không có xe con nhìn thấy.
- Cần cải thiện kịch bản: Thay đổi số người, trang phục và pha chuyển động; chụp thêm trước/sau thời điểm người đi ra từ sau xe buýt để tránh một khung đơn lẻ lặp lại.
## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở gần và lệch trái; người đi bộ chồng lên vùng bánh sau nên một phần cơ thể khó tách bằng mắt. Nền là phố có nhà cao tầng, mặt đường sáng dưới đèn, không thấy mưa rõ.
- Nhận xét nhãn: Box person bao trọn người theo overlay, bus cũng khớp viền. Đây là ca hữu ích để kiểm tra chồng lấp người–xe; cần chắc mask person không lấn sang bánh/thân xe ở ranh giới.
- Cần cải thiện kịch bản: Tạo thêm các mức che khuất có kiểm soát (thấp, vừa, cao), ghi visibility theo phần thực sự nhìn thấy và thêm frame người bước ra khỏi vùng bánh xe.
## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt ở xa hơn trong đoạn đường tối; đèn chiếu vào tường bên phải gây vùng chói mạnh. Người ở giữa đường còn thấy được, nhưng xe cộ phụ chỉ xuất hiện thành mảnh nhỏ; không có dấu mưa trực tiếp.
- Nhận xét nhãn: Bus/person có nhãn rõ. Có một car khoảng 23×29 px, visibility 0.27, và một car dạng vệt 80×6 px, visibility 0.03; cả hai đều cần gắn cờ vật thể rất nhỏ/bị che.
- Cần cải thiện kịch bản: Giữ ảnh làm ca glare/occlusion có chọn lọc; thêm xe con lớn hơn trong vùng sáng và đặt ngưỡng xử lý nhất quán cho các mảnh xe dưới vài chục pixel.
## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn ngang; người đi bộ ở gần giữa thân xe và một ô tô đỏ hiện rõ ở mép phải. Cảnh phố tối dưới đèn, mặt đường bóng nhẹ nhưng không thấy mưa rơi.
- Nhận xét nhãn: Overlay gán bus, person và car đỏ đúng vùng nhìn thấy; xe con có kích thước đủ dùng (visibility 0.97). Nhãn phù hợp hơn các ảnh chỉ có vệt xe khuất.
- Cần cải thiện kịch bản: Tạo thêm tình huống xe con bị bus che một phần rồi lộ ra, đồng thời dịch người về sau đầu xe để thể hiện rõ nguy cơ người băng qua bất ngờ.
## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt cắt ngang một đoạn đường có lề cao; người đi bộ đứng sát góc trước bên phải của xe. Không có xe khác rõ và không thấy mưa; đường cong/lề tạo biến thể nhỏ so với cảnh phố thẳng.
- Nhận xét nhãn: Box bus và person có vẻ bám đúng đối tượng; người vẫn nguyên vẹn, visibility 1.0. Khoảng cách người–đầu xe gần nhưng chưa có che khuất đáng kể.
- Cần cải thiện kịch bản: Bố trí người ở sau đầu xe, chỉ lộ một phần đầu hoặc vai trong một số frame; thêm phiên bản xa bus hơn để đa dạng kích thước người trong ảnh.
## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt chắn ngang đường khu dân cư; có hai người: một người sát bánh trước và một người đứng trên lề bên phải. Người trên lề mặc áo xanh nổi bật; cảnh có cây/nhà và không thấy mưa.
- Nhận xét nhãn: Overlay nhận diện đủ cả hai person; box/mask riêng biệt và bus khớp hình. Đây là một trong ít ảnh có nhiều người, nhưng cả hai đều lộ trọn người, không phải người ló ra từ sau xe.
- Cần cải thiện kịch bản: Giữ biến thể hai người nhưng chuyển một người ra sau đầu xe buýt, giảm độ tương phản trang phục ở vài ảnh và thêm trẻ em để phủ nhóm rủi ro đã nêu trong bài.
## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt lớn chắn ngang, người đi bộ sát bánh sau bên trái; hàng rào và nhà ở phía sau. Ánh sáng thấp và trời tối, nhưng người vẫn hiện toàn thân; không thấy mưa hay xe con.
- Nhận xét nhãn: Bus/person được khoanh sát; không có thiếu nhãn nhìn thấy rõ. Cỡ người tương đối lớn và gần bus nên chưa đại diện người đi bộ ở xa hoặc chỉ lộ một phần.
- Cần cải thiện kịch bản: Tạo cặp ảnh cùng bối cảnh với người ở xa hơn và bị thân xe che 30–70%; thêm phản xạ mưa/đèn xe mà vẫn giữ chi tiết người.
## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chắn ngang gần lề; một người đi bộ bước qua phần trước ở giữa khung. Vạch cong trên đường giúp nhận ra giao lộ, ánh sáng khá đều; không có mưa hoặc xe khác rõ.
- Nhận xét nhãn: Overlay bus/person khớp tốt, người tách khỏi nền. Người vẫn lộ toàn thân nên nhãn không kiểm tra được trường hợp che khuất sau xe buýt.
- Cần cải thiện kịch bản: Thu thập chuỗi trước–trong–sau lúc người đi ra từ phía khuất của bus; thêm một xe con trong hậu cảnh và mưa nhìn thấy trên kính/mặt đường.
## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Phố có dãy nhà và đèn nền; xe buýt nằm ngang giữa ảnh, một người ở phía trước thân xe. Mặt đường có vệt sáng, không thấy mưa; xe buýt và vị trí người tương tự phần lớn lô.
- Nhận xét nhãn: Box bus/person ôm đối tượng, không thấy nhãn thiếu. Không có xe con nhìn thấy dù kịch bản yêu cầu có xe phía trước/xe lưu thông.
- Cần cải thiện kịch bản: Đổi seed, góc xe buýt và vị trí người; tăng mật độ xe có kiểm soát để ảnh bổ sung không chỉ lặp bố cục một người trước xe.
## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt ở giữa đường cạnh tường/nhà cũ; người đi bộ đứng gần đầu xe phía phải. Bối cảnh ngoài trời tối, mặt đường có ánh phản chiếu nhẹ nhưng không thấy mưa rơi.
- Nhận xét nhãn: Nhãn bus/person khớp với hai vật thể chính. Người khá rõ; không có xe khác xuất hiện để đánh giá nhãn car.
- Cần cải thiện kịch bản: Cho người bắt đầu khuất sau đầu xe hoặc vật ven đường, và thay seed để tạo các nền phố khác nhau; bổ sung xe con hiện rõ trong một số frame.
## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt rất gần chắn giao lộ; người đi bộ ở phía trái và ô tô xanh bị cắt ở mép trái. Đèn đường và vạch sơn tạo cảnh đô thị rõ hơn, nhưng không có mưa nhìn thấy.
- Nhận xét nhãn: Bus/person được gán đúng; car mép trái có box cho phần nhìn thấy, visibility 0.58. Có thêm nhãn car gần như không thấy (6×2 px, visibility 0.00), cần lọc hoặc rà theo quy tắc che khuất.
- Cần cải thiện kịch bản: Giữ xe mép trái như ca vật thể cắt khung; bổ sung xe con nằm trọn trong ảnh và các frame cùng xe đi sau thân bus để so sánh visibility.
## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm với cột bê tông lớn che gần nửa xe buýt; người ở phía trước xe vẫn nhìn rõ. Sàn bóng và đèn trần sáng, nhưng đây không phải cảnh mưa ngoài trời của S-01.
- Nhận xét nhãn: Bus mask/box theo phần thân nhìn thấy (visibility 0.86), person có box rõ. Đây là ví dụ che khuất bus tốt; nên kiểm tra ranh mask ở chỗ cột giao với thân xe.
- Cần cải thiện kịch bản: Dùng thêm vật cản ngoài trời như xe đỗ/cột ven đường, còn hầm kín chỉ giữ vài ảnh; thêm các mức bus bị khuất khác nhau và mưa ngoài trời.
## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang phố có nhà thấp và vỉa hè; người ở giữa tiền cảnh. Cảnh sáng tương đối, mặt đường khô hoặc ít phản chiếu, không thấy mưa và không thấy xe con.
- Nhận xét nhãn: Box/mask bus và person bám sát. Chỉ có một người, dáng đứng gần như toàn thân nên chất lượng nhãn tốt nhưng giá trị tăng cường dữ liệu hạn chế.
- Cần cải thiện kịch bản: Đa dạng hóa hướng đi và dáng người, thêm xe con và người đang bước ra khỏi vùng khuất; ghi lại nhiều frame thay vì lặp một trạng thái đứng.
## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh nhà xe/hầm rất tối; cột lớn ở tiền cảnh che phần giữa xe buýt và làm người đi bộ gần như chìm vào bóng tối. Sàn có phản sáng nhưng không có mưa; độ tương phản thấp.
- Nhận xét nhãn: Bus bị che một phần, overlay ghi visibility 0.66; person lại ghi 1.00 dù khó nhìn rõ trên ảnh gốc. Cần rà mask/visibility person ở vùng cột tối để xác nhận nhãn chỉ phủ phần thực sự nhìn thấy.
- Cần cải thiện kịch bản: Giữ làm ca ánh sáng thấp sau khi xác nhận nhãn; sinh thêm frame cùng vị trí với exposure tốt hơn và các mức người lộ ra rõ ràng để đối chiếu visibility.
## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối có vạch qua đường, sương/mù nhẹ và phản xạ trên mặt đường; xe buýt chắn ngang, người ở gần bánh trước và xe con đỏ phía phải. Đây là một trong các ảnh gần với ca đêm ẩm ướt nhất.
- Nhận xét nhãn: Bus/person và car bên phải được gán đúng; car này visibility 0.46 nên vẫn là ca bị che một phần hữu ích. Có một car khác visibility 0.00 không có box, không nên tính là xe nhìn thấy.
- Cần cải thiện kịch bản: Tăng sáng có kiểm soát để giữ chi tiết người, thêm mưa/sương ở nhiều cường độ và lấy frame người bước lên vạch qua đường từ sau xe buýt.
## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt chắn ngang trong hầm/nhà xe sáng; một người đứng trước thân xe. Mặt sàn phản chiếu ánh đèn, nhưng cảnh trong nhà không thể hiện mưa; bố cục vẫn gần với bus ngang và người lộ toàn thân.
- Nhận xét nhãn: Bus/person có mask và box sát; nhãn car chỉ cao khoảng 4 px dù visibility ghi 1.00, nên độ hữu ích của car rất thấp và metadata visibility cần kiểm tra.
- Cần cải thiện kịch bản: Rà lại các đối tượng nhỏ có visibility cao bất thường; bổ sung cảnh ngoài trời mưa và xe con đủ kích thước, thay vì dựa vào các dải pixel sát mép.
## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn hầm tối, xe buýt chắn gần hết chiều ngang; một người ở sát đuôi xe, cạnh mép tường/cột lớn. Nhiều vùng ảnh đen và sàn phản sáng nhẹ; không thấy mưa.
- Nhận xét nhãn: Box bus theo phần xe nhìn thấy, visibility 0.80. Person rất khó tách khỏi bóng trên ảnh gốc dù metadata ghi 1.00; nên kiểm tra mask và cách tính visibility ở ảnh tương phản thấp.
- Cần cải thiện kịch bản: Bổ sung exposure/đèn đường hợp lý để người không nhập vào nền tối; giữ một số ca tối cực đoan riêng và ghi rõ ngưỡng visibility.
## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chắn ngang phố; một người ở sát đầu xe và một người khác đứng xa bên phải trên lề. Đây là bố cục hai người ngoài trời, đường có phản sáng nhẹ nhưng không thấy mưa.
- Nhận xét nhãn: Overlay gán đủ hai person riêng và bus; box người xa bên phải vẫn ôm đúng dáng. Cả hai đều nhìn thấy toàn thân, nên chưa thử được người bị bus che.
- Cần cải thiện kịch bản: Giữ hai người nhưng cho một người xuất hiện sau đầu xe, thêm biến thể trẻ em và xe con đang lưu thông; lấy frame khoảng cách khác nhau để tránh người luôn cùng kích thước.
## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt ở bên phải giao lộ, người đi bộ gần bánh sau; nền có nhà và đèn đường. Ánh sáng tương đối đều, không thấy mưa hay xe khác; tình huống lại có người hiện rõ cạnh thân xe.
- Nhận xét nhãn: Nhãn bus/person vừa với hình, không thấy lỗi rõ. Ảnh không có đối tượng car nhìn thấy và người không bị che.
- Cần cải thiện kịch bản: Đổi quỹ đạo người để người đi ra từ sau đuôi bus, thêm xe con ở làn bên cạnh và tạo cảnh mưa để kiểm tra nhãn trong điều kiện giảm tương phản.
## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt chắn ngang sát tường đá; một người đứng trước phía phải xe. Có vệt xe nhỏ dưới/ngoài thân bus ở mép trái, nền tối và đường có phản chiếu nhẹ; mưa không nhìn thấy rõ.
- Nhận xét nhãn: Bus/person được gán tốt. Nhãn car có box khoảng 81×11 px, visibility 0.09, là mảnh rất nhỏ bị bus che; cần tách khỏi các mẫu car quan sát rõ.
- Cần cải thiện kịch bản: Tạo frame xe con lộ ra nhiều hơn trước/sau khi bus đi qua; đánh dấu riêng các đối tượng visibility dưới 0.1 và bổ sung người ở pha vừa ló khỏi xe buýt.
## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) xe buýt cùng kiểu thường nằm ngang và chiếm phần lớn khung; (2) người đi bộ thường chỉ có một người lớn, lộ toàn thân, chưa có chuỗi xuất hiện từ sau xe; (3) mưa không thấy rõ, xe khác thưa hoặc chỉ còn vài pixel. Một số ảnh chuyển sang hầm/nhà xe tối nên lệch cảnh đường ngoài trời S-01.
- Tình huống còn thiếu: trẻ em; người đi bộ bị xe buýt che một phần rồi bước ra; nhiều mức visibility; xe con nhìn rõ ở nhiều cự ly; mưa rơi rõ trên kính/đường; biến thiên mật độ giao thông và góc xe buýt.
- Đề xuất kịch bản cho lần chạy sau: giữ S-01 làm lõi nhưng lấy chuỗi frame trước–trong–sau lúc người băng qua; chủ động chia mức che khuất thấp/vừa/cao; đổi seed, khoảng cách và góc bus; thêm mưa ướt/đêm theo nhiều cường độ và xe con có thể quan sát được. Giới hạn cảnh hầm kín, rà các nhãn car visibility dưới 0.1 và các nhãn có kích thước chỉ vài pixel trước khi dùng huấn luyện.
