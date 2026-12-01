# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đèn đường đủ sáng. Mặt đường chỉ hơi bóng và có vài mảng sẫm, không thấy giọt mưa. Xe buýt nằm ngang giữa ngã đường, một người đi bộ đi trước thân xe, che nhau rất ít. Khoảng sáng quanh bánh làm xe trông hơi nổi trên mặt đường. Đúng S-01 về bố cục, chưa đạt phần mưa.
- Nhận xét nhãn: Box và mask của bus (vis 0,99) và person #3 (vis 1,0) bám sát, gương xe nằm trong box bus. 14 đối tượng bị che hoàn toàn (11 car, 3 person) có bbox null, phải lọc khỏi tập train. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Bật hạt mưa nhìn thấy được và tăng độ đọng nước (precipitation_deposits, wetness lên khoảng 70–80). Thêm biến thể người mới ló ra từ đuôi xe thay vì đã đứng trọn trước thân xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cạnh tường đá, một đèn đường phía sau. Cây thông mọc xuyên qua đuôi xe buýt và bánh sau đè lên vỉa hè quanh gốc cây: lỗi đặt xe rõ nhất lô. Người đi bộ đứng trước bánh trước. Mưa không thấy, chỉ có vệt bóng trên đường. Không đạt vì va chạm vật thể.
- Nhận xét nhãn: Mask bus (vis 0,94) đã trừ đúng phần tán cây che phía trên. Box person #3 sát. 39 đối tượng ẩn (29 car, 10 person) cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm khi spawn xe buýt với cây và vỉa hè, loại frame này khỏi lô. Dời điểm đặt xe vào hẳn lòng đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã đường thoáng, có cột đèn, đèn giao thông đỏ phía xa và nhà trắng ở nền. Đường bóng nhẹ, không có mưa rơi. Người đi bộ ở trước nửa thân sau xe buýt, thấy trọn người. Đúng bố cục S-01, mưa quá yếu.
- Nhận xét nhãn: Bus (0,99) và person (1,0) có box sát. 5 car ẩn có bbox null. Không thấy xe hay người nào bị sót.
- Cần cải thiện kịch bản: Cho người đi bộ xuất phát khuất sau đầu hoặc đuôi xe để có ca ló một phần. Tăng mưa và thêm xe chạy ở làn bên.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn, sáng chủ yếu từ đèn đường và đèn tường. Thân cây che mép đuôi xe buýt. Người đi bộ đứng ở phía vỉa hè bên trái, chưa ra giữa lòng đường. Có một ô tô đỏ bật đèn ở đường phía phải. Bánh sau xe buýt nằm ở mép vỉa hè. Chỉ đạt một phần S-01 vì người chưa băng ngang trước xe.
- Nhận xét nhãn: Bus (0,93) mask trừ đúng tán lá. Car #16 (129×39 px, vis 1,0) nên giữ dù tối. Person #3 sát, nhưng quần áo sẫm chìm vào bánh xe nên là mẫu khó. 34 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Đặt quỹ đạo người đi bộ từ lề đi vào lòng đường và lấy frame khi người đã qua mép vỉa hè. Sửa vị trí xe buýt để không gác vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần, chiếm khoảng ba phần tư chiều ngang ảnh, nền là khoảng lát gạch có chậu hoa và nhà cao tầng. Bánh xe trông hơi nổi ở mép vỉa hè, một chậu hoa dính sát đầu xe. Đường ướt bóng nhẹ, không thấy mưa. Xe trông gần hơn nhiều frame khác, cần đối chiếu với mức 10–12 m.
- Nhận xét nhãn: Box bus và person sát. Car #4 chỉ 77×5 px, 55 pixel, vis 0,01: một dải mảnh dưới gầm xe, không nhận ra được, nên lọc. Vật đỏ cạnh đầu xe buýt giống quầy hàng, không thuộc 3 lớp nên không có nhãn là đúng.
- Cần cải thiện kịch bản: Kiểm tra lại khoảng cách 10–12 m sau khi spawn. Tránh điểm đặt có chậu hoa hoặc bậc vỉa hè dưới bánh xe. Lọc box có visibility dưới 0,2.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc đường cạnh nhà mái đỏ và tường rào, ánh sáng yếu. Mặt đường tiền cảnh gần như khô. Người đi bộ đi trước nửa đầu xe buýt, tương phản tốt nhờ nền thân xe trắng. Bố cục đúng S-01, thời tiết không giống đêm mưa.
- Nhận xét nhãn: Bus (0,99) và person (1,0) sát. 10 đối tượng ẩn (8 car, 2 person) cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng wetness để mặt đường phản chiếu rõ. Thêm frame người đi qua vùng nền tối (bánh xe, cửa kính) để người không phải lúc nào cũng nổi trên nền trắng.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngã đường cạnh nhà gạch đỏ, trời tối xanh xám. Ô tô xanh đậm đỗ ở bên trái, nhìn rõ, là điều ít gặp trong lô. Có quầng đỏ phản chiếu trên đường, không thấy mưa rơi. Xe buýt nằm sát mép vỉa hè trái. Đúng bố cục S-01.
- Nhận xét nhãn: Car #12 (207×71 px, vis 0,94, chạm mép trái) box sát, nên giữ. Car #7 (82×18 px, vis 0,18) chỉ là phần thấy qua gầm xe buýt, cạnh nhỏ dưới 20 px nên lọc. Bus và person đạt.
- Cần cải thiện kịch bản: Giữ kiểu cảnh có xe bên cạnh và thêm xe đang chạy ở các làn. Đặt lại xe buýt để cả hai trục bánh nằm trên lòng đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm, đèn trong hầm sáng, tường gạch trắng, trụ bê tông bên trái. Đường ướt phản chiếu thuộc loại rõ nhất lô. Trong hầm thì không thể có mưa và trời chập tối, nên sai bối cảnh S-01. Đầu xe buýt gần như chạm tường hầm. Người đi bộ đi trước nửa sau xe.
- Nhận xét nhãn: Bus (0,99) và person (1,0) sát. Car #2 38×9 px, 185 pixel, vis 0,03 nằm dưới gầm, nên lọc. 18 đối tượng ẩn cần bỏ.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm khỏi kịch bản đêm mưa, hoặc tách thành kịch bản hầm riêng. Dùng độ ướt như ảnh này cho các cảnh ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ngoài trời cạnh nhà trắng có cục nóng điều hòa, trụ gạch ở mép phải. Cảnh khá sáng, đường bóng ướt, không thấy mưa. Qua cửa kính thấy nhà phía sau. Người đi bộ đi trước nửa đầu xe. Bánh trước ở mép vỉa hè trông hơi nổi.
- Nhận xét nhãn: Box bus sát, mask gồm cả vùng kính nhìn xuyên qua (chấp nhận được vì kính thuộc xe). Box person sát. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Giảm độ sáng nền để ra đúng chập tối. Sửa độ cao spawn để bánh tiếp xúc mặt đường.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu nhà ở có cỏ và cây, đường cong, tối rõ. Người đi bộ mặc đồ sẫm đứng đúng trước bánh sau và vạch đen của xe nên khó tách khỏi nền. Đường chỉ hơi ẩm. Ca tương phản thấp có giá trị, đúng bố cục S-01.
- Nhận xét nhãn: Person (45×129 px, vis 1,0) box sát dù phần đầu khó nhìn bằng mắt, nên giữ làm mẫu khó. Bus đạt. Chỉ 3 đối tượng ẩn.
- Cần cải thiện kịch bản: Giữ mức ánh sáng này. Sinh thêm cùng cảnh với trang phục khác (áo mưa, áo sáng, đồ đen) và thêm mưa rơi.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch, cây lá vàng, cột đèn. Mặt đường ướt có mảng phản chiếu ở tiền cảnh, mặt đường chia thành các ô đổi tông trông nhân tạo. Không thấy giọt mưa. Người đi bộ hơi nhỏ (38×115 px) nhưng thấy trọn.
- Nhận xét nhãn: Box bus và person sát. Chỉ 1 car ẩn. Không thiếu nhãn.
- Cần cải thiện kịch bản: Sửa texture đường để bớt ô vuông lặp. Thêm người thứ hai nấp sau đuôi xe và tăng số xe trong tầm nhìn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố nhà cao tầng, cửa cuốn bên phải, xe buýt gần và lớn. Người đi bộ đứng trước bánh sau, đầu chồng lên chữ CARLA. Đường bóng nhẹ, không mưa, không thấy xe nào khác dù là phố đô thị. Đúng bố cục, thiếu mật độ.
- Nhận xét nhãn: Bus (0,98) và person (1,0) sát. 34 đối tượng ẩn (21 car, 13 person): dùng nguyên objects.json sẽ sinh nhãn ma, bắt buộc lọc bbox null. Trên ảnh không thiếu nhãn.
- Cần cải thiện kịch bản: Spawn actor trong vùng camera nhìn thấy thay vì rải khắp bản đồ. Thêm xe đỗ dọc lề phải.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tối, đèn đường chói, mảng sáng gắt trên tường đá bên phải. Đường ướt phản chiếu vừa. Bên trái đuôi xe buýt có một xe bật đèn ló ra. Xe buýt chắn gần hết lòng đường, đầu xe sát tường. Đúng S-01 ở mức khá.
- Nhận xét nhãn: Car #17 (23×29 px, 410 pixel, vis 0,27) vừa qua ngưỡng 20 px và còn thấy đèn: giữ, đánh dấu occluded. Car #2 (80×6 px, vis 0,03) là dải dưới gầm, lọc. Bus, person đạt.
- Cần cải thiện kịch bản: Thêm frame xe phía sau ló ra nhiều hơn (visibility 0,3–0,7) để học che khuất. Giảm vệt sáng gắt trên tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tối, tường đá có đèn hắt, cột đèn bên trái, ô tô đỏ bật đèn ở mép phải. Người đi bộ ở trước nửa thân sau xe. Đường ít phản chiếu, không thấy mưa. Có thêm xe nên cảnh tốt hơn đa số.
- Nhận xét nhãn: Car #14 (181×59 px, vis 0,97, chạm mép phải) nên giữ và đánh dấu truncated. Box bus, person sát. 30 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Giữ làm mẫu đủ 3 lớp trong một ảnh. Tăng độ ướt và thêm đèn pha xe ego chiếu lên người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đoạn đường cạnh tường đá, chỉ có một người và xe buýt. Bánh sau xe buýt nằm ở mép vỉa hè, cạnh bánh có khối đen lạ. Người đi bộ ở trước bánh trước, gần đầu xe. Đường ướt nhẹ. Bố cục đạt, vị trí xe chưa hợp lý.
- Nhận xét nhãn: Box bus, person sát. Khối đen cạnh bánh sau không thuộc 3 lớp. 41 đối tượng ẩn (30 car, 11 person), nhiều nhất lô, trong khi ảnh chỉ thấy 2 vật.
- Cần cải thiện kịch bản: Chỉnh transform xe buýt để không cắt vỉa hè. Đưa một phần actor đang ẩn vào tầm nhìn để mật độ thể hiện trên ảnh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu nhà đá, bụi cây, ghế và thùng rác. Có người thứ hai (áo xanh lá) đứng trên vỉa hè phải, người chính đi trước bánh trước. Một trong hai ảnh có 2 người nhìn thấy. Đường bóng nhẹ, không thấy mưa.
- Nhận xét nhãn: Person #7 (53×187 px) và #3 đều box sát, bus đạt. #7 đứng yên vẫn phải giữ nhãn. 4 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Nhân rộng kiểu cảnh này: thêm người chờ trên vỉa hè, đa dạng giới tính, tuổi, có trẻ em. Cho một người đứng khuất một phần sau đầu xe.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng, tường gạch, kết cấu thép đỏ phía xa. Xe buýt gần và hơi nghiêng trong khung. Mặt đường có mảng ướt sẫm bên trái, các ô mặt đường đổi màu rõ. Người đi bộ đứng trước nửa sau xe, đầu cạnh chữ CARLA. Không có xe khác nhìn thấy.
- Nhận xét nhãn: Bus (0,98) và person (1,0) sát. Chỉ 1 car ẩn. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe chạy tự do vì cảnh quá trống. Giữ mảng ướt nhưng làm mịn ranh giới ô texture và thêm mưa rơi.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố có cây xanh, rào gỗ trắng, đèn đường phía trên. Cảnh đủ sáng, đường ướt phản chiếu nhẹ. Xe buýt chiếm diện tích lớn nhất lô (169 nghìn pixel), bánh sau nằm ở mép vỉa hè. Người đi bộ thấy trọn, đang bước.
- Nhận xét nhãn: Box bus, person sát. 26 đối tượng ẩn (14 car, 12 person) cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng khoảng cách: thêm mức 15–25 m để người và xe buýt nhỏ hơn trong ảnh. Tránh gác bánh lên vỉa hè.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, dãy nhà gạch sáng cửa sổ. Xe buýt nằm ngang sau vạch kẻ ở giao lộ, bố cục tự nhiên hơn nhiều ảnh khác. Hai chấm xanh trong cửa kính trông giống lỗi render hoặc đèn xuyên qua. Đường ướt sẫm, không thấy mưa rơi.
- Nhận xét nhãn: Box person hẹp (27 px) vì dáng nghiêng và hai chân khép, vẫn sát. Bus đạt. 4 car ẩn cần lọc. Không thấy vật nào thuộc 3 lớp bị thiếu.
- Cần cải thiện kịch bản: Dùng ảnh này làm mẫu đặt xe ở giao lộ. Thêm xe dừng đèn đỏ ở làn bên.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn có dầm thép, nhà gạch và trụ bê tông bên phải. Ánh đèn vàng, đường bóng. Đầu xe buýt sát trụ, bánh sau trông không khớp mặt đường. Dầm cầu phía trên làm chuyện mưa ướt kém thuyết phục. Người đi bộ đi trước bánh trước.
- Nhận xét nhãn: Bus (0,99) và person (1,0) sát. 14 đối tượng ẩn cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Sửa độ cao spawn xe, giữ khoảng hở với trụ cầu. Giới hạn tỷ lệ frame dưới gầm cầu trong lô.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ gần cầu cạn, có đèn giao thông. Ô tô xanh đậm bật đèn ló ra sau đuôi xe buýt, đúng kiểu che khuất cần có. Người đi bộ đi trước nửa sau xe, to và rõ. Đường ướt phản chiếu đèn xe, không thấy mưa rơi.
- Nhận xét nhãn: Car #4 (vis 0,58) box và mask sát phần nhìn thấy: giữ, occluded. Car #2 chỉ 6×2 px, 9 pixel, vis 0,001: bắt buộc lọc. Bus, person đạt.
- Cần cải thiện kịch bản: Sinh thêm chuỗi frame xe phía sau lộ dần từ 0,2 đến 0,8. Lọc theo kích thước và số pixel khi xuất nhãn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ bê tông lớn bên trái che phần đuôi xe buýt. Đèn dài trên tường, đường ướt phản chiếu. Người đi bộ ở trước nửa đầu xe, thấy rõ. Hầm không phù hợp kịch bản đêm mưa ngoài trời.
- Nhận xét nhãn: Bus vis 0,86, mask trừ đúng trụ. Box bus chỉ bao phần nhìn thấy, đạt. Box person sát. 19 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Bỏ điểm spawn trong hầm khỏi S-01. Nếu giữ làm ca che khuất thì gắn thẻ tunnel để chia tập riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô (độ sáng trung bình khoảng 114/255): bụi cây, ghế, cửa kính xanh, dầm thép phía trên. Giống trời âm u có đèn mạnh hơn là đêm mưa. Đường chỉ bóng nhẹ. Người đi bộ rất rõ trên nền thân xe trắng. Lệch S-01 về ánh sáng.
- Nhận xét nhãn: Box bus, person sát. 1 car ẩn. Không thiếu nhãn. Đây là mẫu dễ.
- Cần cải thiện kịch bản: Cố định phơi sáng để độ sáng giữa các frame nhất quán. Giảm số mẫu dễ kiểu này.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, trụ bê tông chắn giữa ảnh, cắt xe buýt thành hai mảng. Người đi bộ đứng trước chân trụ trong vùng tối nên gần như tan vào nền: khó do thiếu sáng, không phải do bị che. Trụ và xe buýt đặt sát nhau. Sai bối cảnh đêm mưa.
- Nhận xét nhãn: Bus vis 0,66, một box bao cả hai mảng, đúng quy ước phần nhìn thấy; mask tách đúng quanh trụ. Person vis 1,0 nhưng tương phản rất thấp: visibility không đo độ khó nhìn. Giữ, gắn thêm cờ low-light.
- Cần cải thiện kịch bản: Thêm chỉ số tương phản bên cạnh visibility. Không đặt tình huống trong hầm. Nếu muốn ca tối ngoài trời thì cho đèn pha chiếu nhẹ để người còn nhận ra được.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Rất tối (khoảng 40/255), đúng không khí chập tối muộn, có vạch qua đường. Người đi bộ băng ở mép xa của vạch kẻ, đồ tối khó thấy. Có ô tô đỏ ló ra sau đầu xe buýt. Đường ướt sẫm, vẫn không thấy hạt mưa. Một trong những frame sát S-01 nhất.
- Nhận xét nhãn: Car #6 (57×36 px, vis 0,46) giữ, occluded. Car #2 chỉ 3×3 px, 7 pixel: lọc. Box person và bus sát.
- Cần cải thiện kịch bản: Dùng ảnh này làm chuẩn độ tối. Thêm mưa rơi, giọt nước trên kính và đèn pha xe ego. Tăng số frame có vạch qua đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới giàn thép đèn vàng, đường kéo dài về xa, ướt phản chiếu mạnh ở tiền cảnh. Bánh xe buýt không ăn khớp với mặt đường, trông như nổi. Người đi bộ rõ. Có một xe rất xa ở cuối đường bên trái. Không thấy mưa.
- Nhận xét nhãn: Car #4 chỉ 9×4 px, 27 pixel, vis 1,0: visibility cao nhưng quá nhỏ, nên phải lọc theo kích thước chứ không chỉ theo visibility. Bus, person sát.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc kép: cạnh nhỏ nhất từ 20 px và visibility từ 0,2. Sửa vị trí xe buýt cho bánh chạm đất.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (khoảng 31/255). Mảng tường tối chiếm khoảng một phần ba bên trái, che đuôi xe buýt. Người đi bộ ở sát mép tường, chỉ lờ mờ nhờ vệt sáng dưới chân. Đường ướt tối. Ca khó có giá trị nhưng mảng tường đen phẳng trông giả.
- Nhận xét nhãn: Bus vis 0,80, box dừng đúng mép tường. Person vis 1,0, box sát nhưng mắt người khó thấy: giữ, gắn cờ low-light và rà tay. 12 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Thêm đèn đường hoặc đèn pha đủ để tách người khỏi tường. Thêm biến thể người ló nửa thân từ sau mép tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố nhà cao tầng, đường rộng. Người chính đi ngang đầu xe buýt, che một phần đầu xe; người thứ hai mặc áo kẻ ở vỉa hè phải. Đường bóng nhẹ, không mưa. Vị trí người ở đầu xe gần với tình huống nguy hiểm của kịch bản.
- Nhận xét nhãn: Person #29 (40×92 px, vis 1,0) box sát, giữ. Person #3 và bus đạt, box bus chồng với box person là đúng. 35 đối tượng ẩn (22 car, 13 person) cần lọc.
- Cần cải thiện kịch bản: Thêm frame người chính mới ló một nửa khỏi đầu xe. Tăng số người đi bộ trong tầm nhìn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ tối, đèn giao thông vàng bên trái, cột trắng cạnh đầu xe. Đường ướt có phản chiếu, nền hơi mờ giống có sương. Người đi bộ đứng trước bánh sau, đầu che một phần chữ CARLA. Khá đúng S-01, chỉ thiếu mưa rơi.
- Nhận xét nhãn: Box bus, person sát. Thùng rác xanh phía xa không thuộc lớp cần gán. 10 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Giữ ảnh làm mốc, thêm một dải mức sương (12, 30, 50) và mưa rơi để đo ảnh hưởng.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường cạnh tường đá, mảng sáng gắt trên tường phải, cột đèn trái. Xe buýt nhỏ hơn đa số frame nên có vẻ ở xa hơn. Người đi bộ ở trước nửa đầu xe. Đường ướt nhẹ, không thấy mưa. Nền gần giống ảnh 13 và 15 (tường đá, tường rào đỏ).
- Nhận xét nhãn: Car #2 81×11 px, vis 0,09 dưới gầm xe buýt: lọc. Box bus, person sát. 34 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Giới hạn số frame lấy từ cùng một đoạn đường và đa dạng điểm spawn. Thêm xe phía sau buýt lộ rõ hơn.

## Tổng kết cả lô

Thống kê từ `labels_carla/objects.json`: 76 box nhìn thấy (30 bus, 32 person, 14 car). Cả 76 box khớp đúng với instance mask.

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không đạt "đêm mưa".** Không ảnh nào thấy rõ hạt mưa hay nước trên kính. Mặt đường dao động từ gần khô (316d1bd3) đến ướt rõ (40394169). Độ sáng trung bình chạy từ khoảng 31 đến 114/255. Một số cảnh nằm trong hầm (40394169, aa16401a, ba18d40f) hoặc dưới kết cấu cầu (a126bc19, d5f2d73a).
  2. **Thiếu đa dạng và thiếu mật độ.** Cùng một mẫu xe buýt trắng, gần như luôn nằm ngang, nhìn cùng một bên sườn. Người đi bộ chính là cùng một nhân vật, dáng nghiêng, ở cả 30 ảnh. Chỉ 2 ảnh có người thứ hai nhìn thấy (8a6f0943, e04b23dc). Không ảnh nào có người đang khuất một phần sau xe buýt. Kịch bản cho phép tối đa 40 xe và 20 người nhưng đa số ảnh chỉ thấy xe buýt và một người.
  3. **Đặt vật thể không hợp lý và nhãn thô cần lọc.** Cây xuyên thân xe (097fbf54), bánh gác vỉa hè hoặc trông như nổi (72f550e0, 2b359456, d5f2d73a). `objects.json` chứa nhiều actor bị che hoàn toàn (bbox null) và box vụn như 3×3 px, 6×2 px, 77×5 px.
- Quy tắc lọc nhãn đề xuất: bỏ bbox null; bỏ box có cạnh nhỏ nhất dưới 20 px hoặc visibility dưới 0,2; đánh dấu occluded khi visibility dưới 0,9. Visibility chỉ đo che khuất, không đo độ tối (ba18d40f, dc597ecd có person visibility 1,0 nhưng gần như không thấy), nên cần thêm cờ low-light.
- Tình huống còn thiếu: người khuất một phần sau xe buýt rồi ló ra; trẻ em; người che ô hoặc mặc áo mưa; chạy, dắt xe, đi theo nhóm; xe máy làm vật gây nhiễu; xe buýt đỗ sát lề hoặc đỗ chéo; đèn pha ngược chiều gây chói; mưa nặng hạt và sương dày; bối cảnh đường phố Việt Nam (ngõ hẹp, giờ tan tầm).
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: precipitation 60–90, precipitation_deposits và wetness 60–90, fog 10–40, mặt trời từ −15° đến −5°; cố định phơi sáng; kiểm tra bằng mắt vài frame xem hạt mưa có hiển thị trước khi chạy cả lô.
  - Spawn: loại điểm trong hầm và dưới cầu; kiểm tra va chạm và bánh xe chạm đất; không cắt vỉa hè.
  - Xe buýt: nhiều mẫu và màu, yaw lệch ±30° quanh vị trí ngang, thêm ca đỗ sát lề, khoảng cách 8–25 m.
  - Người đi bộ: nhiều blueprint gồm trẻ em; xuất phát khuất sau đầu hoặc đuôi xe; lấy frame ở visibility 0,2, 0,4, 0,6, 0,8 và 1,0.
  - Mật độ và nền: spawn một phần actor trong vùng nhìn của camera; thêm bản đồ ngoài Town03; giới hạn số frame trên mỗi đoạn đường.
