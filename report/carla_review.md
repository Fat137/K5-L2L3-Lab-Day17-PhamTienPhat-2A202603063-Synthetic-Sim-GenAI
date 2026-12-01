# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời mây xám đậm, mặt đường chỉ ẩm loang vài vệt, không thấy hạt mưa hay vũng nước nên "mưa 42" gần như không thể hiện. Xe buýt trắng sọc xanh nằm vuông góc chắn gần hết hai làn, cách xe khoảng 10 m. Người đi bộ mặc đồ kaki đi ngang ngay trước bánh sau, thấy trọn người. Nền là tòa nhà gạch đỏ bên trái và nhà hai tầng bên phải. Trong khung không có xe nào khác. So với S-01: đúng bố cục người trước xe buýt, sai về mưa và thiếu xe con phía trước.
- Nhận xét nhãn: Box bus sát thân, mép phải dài thêm khoảng 30 px vì tính cả gương chiếu hậu (chấp nhận được nếu cả lô cùng quy ước). Mask và box person sát, vis 1.0. 14 xe trong objects.json có bbox null (bị che hoàn toàn), nên lọc bỏ khi xuất file train. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng rain lên khoảng 70 và bật precipitation_deposits, wetness để có vệt mưa và phản chiếu. Spawn thêm 1–2 xe con trong tầm nhìn camera (làn đối diện hoặc phía trước xe buýt) để đúng mục "một xe con phía trước".

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường sáng, mặt đường có phản chiếu ánh đèn nên trông ướt, nhưng vẫn không thấy mưa rơi. Lỗi nặng: xe buýt bị spawn đè lên cây trên vỉa hè, thân cây lộ ra dưới gầm cạnh bánh sau và tán lá xuyên qua nóc, cửa sổ, trông rất giả. Đuôi xe chìa lên vỉa hè trái, đầu xe gần sát tường đá bên phải. Người đi bộ (tóc bạc, đồ kaki) đứng sát bánh trước bên phải, gần như chạm xe, không ở tư thế băng qua trước xe buýt. Không có xe khác.
- Nhận xét nhãn: Mask bus đã trừ phần tán lá (vis 0.94), đúng theo pixel nhưng cây xuyên qua vật thể nên mẫu này dạy sai hình dạng xe buýt. Box bus tính cả gương phải. Box person sát, chồng lên box bus ở vùng bánh xe. 39 xe có bbox null. Không thiếu nhãn. Đề xuất loại cả ảnh khỏi lô vì lỗi va chạm.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm khi spawn xe buýt (bounding box không được giao với cây, cột, vỉa hè), nếu giao thì dời xe buýt 2–3 m ra giữa đường hoặc bỏ frame. Đặt khoảng cách tối thiểu giữa người và xe buýt khoảng 1 m để người không dính vào xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn đường hai bên, đèn giao thông đang đỏ ở xa bên phải, nhà cao tầng phía sau. Mặt đường xám sáng đồng đều, hơi mờ như có sương, không có hạt mưa và gần như không phản chiếu đèn. Xe buýt nằm vuông góc giữa ngã tư, người đi bộ (nam, áo nâu) đi ngang trước xe ở khoảng giữa hai bánh, đang bước qua vạch vàng. Dù là ngã tư nhưng không có xe nào khác. Đúng bố cục S-01, thiếu mưa và thiếu xe.
- Nhận xét nhãn: Box bus [133,75,569,240] sát thân, mép phải tính cả gương. Box person sát, vis 1.0. 5 xe bbox null. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư có đèn đỏ là bối cảnh tốt để đặt 3–5 xe con dừng chờ ở các hướng, vừa tăng mật độ vừa thêm ca xe bị che một phần. Tăng mưa để mặt đường phản chiếu đèn đường thay vì xám phẳng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, đèn đường rất sáng ngay trên khung hình, tường đá bên phải được rọi sáng, mặt đường ướt có phản chiếu nhưng không có hạt mưa. Đuôi xe buýt khuất sau thân cây trên vỉa hè trái. Người đi bộ (nữ, áo nâu) đứng ở mép vỉa hè sát bánh sau xe buýt, chưa bước xuống đường. Đây là ca "người sắp bước ra từ cạnh xe buýt", có giá trị. Có một xe con màu đỏ ở xa bên phải nhưng nằm ở làn rẽ bên kia, không phải "xe con phía trước" làn của xe.
- Nhận xét nhãn: Mask bus trừ phần thân cây che (vis 0.93), hợp lý. Box person sát; chữ nhãn bị box bus đè nên khó đọc trên overlay nhưng không ảnh hưởng dữ liệu. Car #16 box [774,227,129,39] sát, vis 1.0, giữ lại. 34 xe bbox null.
- Cần cải thiện kịch bản: Giữ ảnh này. Cả lô người đi bộ luôn có vis xấp xỉ 1.0, nên thêm biến thể người bị cây hoặc xe buýt che một phần (vis 0.3–0.7). Cho xe buýt đỗ song song lề thay vì nằm ngang chắn cả đường, vì đỗ ngang như hiện tại khó gặp ngoài thực tế.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở rất gần: box chiếm khoảng 75% chiều ngang, nóc chạm mép trên ảnh, ước chừng gần hơn mức 10–12 m yêu cầu. Xe hơi chéo, đầu xe sát mép vỉa hè lát gạch. Người đi bộ đứng trên vạch vàng đôi giữa đường, trước xe buýt. Bên phải là vỉa hè có chậu hoa, ki-ốt đỏ và nhà cao tầng. Ánh sáng xám đều, mặt đường khô, không có mưa. Không có xe khác nhìn thấy rõ.
- Nhận xét nhãn: Box bus và box person sát, vis 0.99 và 1.0. Car #4 [444,295,77,5] vis 0.012 chỉ là dải cao 5 px dưới gầm xe buýt (phần xe con phía sau lộ qua khe gầm), nên lọc vì quá nhỏ và gần như không nhìn thấy. Ki-ốt đỏ sau đầu xe buýt là đạo cụ, không phải xe, không cần nhãn. 9 xe bbox null.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách camera tới xe buýt trước khi lưu frame và bỏ frame dưới 10 m. Khi xuất nhãn, đặt ngưỡng lọc khoảng min_visible 0.1 và chiều cao box tối thiểu 10 px để loại các box dạng vệt mỏng như car #4.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua trong khu dân cư: tường đá và đèn đường bên trái, nhà trắng mái đỏ bên phải. Mặt đường xám khô, vạch đứt rõ, chỉ có vài vệt loang nhẹ, không có dấu hiệu mưa. Người đi bộ có bóng đổ khá rõ trên đường, không hợp với trời mưa nhiều mây. Xe buýt vuông góc với làn, người (đồ kaki) đi cạnh bánh trước, thấy trọn người. Không có xe khác.
- Nhận xét nhãn: Box bus [180,69,628,255] kéo tới x≈807 vì tính cả gương. Box person sát, vis 1.0. 10 xe bbox null. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Nền khu dân cư này khác các ảnh trước, tốt cho đa dạng. Nhưng người đi bộ trong lô hầu hết mặc đồ tông kaki/nâu, nên random nhiều blueprint walker hơn (trẻ em, người cầm ô, mặc áo mưa) và đặt sun/cloud để bỏ bóng đổ gắt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, đèn đường và đèn giao thông bên trái, tòa nhà gạch đỏ bên phải. Mặt đường ẩm, có vệt sáng đỏ và trắng hắt từ đèn xe phía sau xe buýt xuống mặt đường, đây là chi tiết thật nhất của lô; vẫn không có hạt mưa. Xe buýt nằm ngang làn, người (đồ kaki) đi ngang trước xe, thấy trọn người. Bên trái có một xe con màu xanh đậu ở làn đường phụ. Một trong số ít ảnh có xe con nhìn thấy rõ, nhưng xe không nằm phía trước làn của xe.
- Nhận xét nhãn: Car #12 [0,233,207,71] vis 0.94 sát, giữ. Car #7 [428,283,82,18] vis 0.18 là xe phía sau xe buýt, chỉ lộ phần gầm qua khe dưới thân xe buýt, cao 18 px. Có thể giữ làm ca che khuất nặng nhưng gắn cờ occluded; nếu ngưỡng min_visible 0.2 thì sẽ bị lọc. Box bus và person sát. 10 xe bbox null.
- Cần cải thiện kịch bản: Thêm kịch bản xe con phía sau xe buýt lùi ra hoặc ló đầu khỏi đuôi xe buýt (vis 0.3–0.6), để mô hình học được xe bị che nhưng còn nhận ra hình dạng, thay vì chỉ lộ một dải dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm hoặc gầm cầu: có trần bê tông, cột trụ lớn bên trái với đèn đỏ, tường gạch men trắng bên phải, đèn trần rất sáng. Sàn có vũng nước phản chiếu đèn, nhưng trong hầm thì không có mưa nên ngữ cảnh "đêm mưa" bị lệch. Người (nữ, đồ kaki) đi gần đuôi xe buýt, đứng ngay trước bánh sau. Xe buýt nằm ngang chắn hầm. Không có xe nào nhìn thấy.
- Nhận xét nhãn: Box bus [190,68,606,260] sát, tính cả gương phải. Box person sát, chồng lên box bus. Car #2 [240,286,38,9] vis 0.031 là một vệt cao 9 px dưới gầm xe buýt, nên lọc. 18 xe bbox null.
- Cần cải thiện kịch bản: Nếu mục tiêu là ca mưa thì bỏ các vị trí spawn trong hầm/gầm cầu khỏi danh sách spawn point (lọc theo vị trí trên Town03). Nếu muốn giữ ca hầm thì tách thành kịch bản riêng "hầm, đèn trần chói, mặt sàn khô" để nhãn kịch bản không bị lẫn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có tòa nhà trắng nhiều cục nóng điều hòa bên phải, khu đất trống và nhà xa bên trái. Trời tối nhưng mặt đường khá sáng, chỉ có vài vệt ướt ở bên trái, không có mưa. Xe buýt chắn ngang, đầu xe gần sát vỉa hè và mặt tiền nhà bên phải. Người (đồ kaki) đi ngang trước xe gần bánh trước. Qua cửa kính xe buýt nhìn thấy cảnh nhà phía sau, trông như kính trong suốt hoàn toàn, hơi giả. Không có xe khác.
- Nhận xét nhãn: Box bus [107,52,614,275] sát, phần gương phải làm box dài tới x≈720. Box person sát, vis 1.0. 6 xe bbox null. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Lô đang chủ yếu đặt người ở giữa thân xe buýt. Nên thêm vị trí người ở mép đầu và đuôi xe buýt (đang ló ra khỏi xe buýt), vì đây mới là ca nguy hiểm nhất của S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong trong khu ngoại ô, có bãi cỏ, cây xanh, nhà mái ngói và hàng rào gỗ. Mặt đường có các mảng sáng tối hình ô vuông lặp lại, lộ rõ việc lặp texture. Bóng xe buýt đổ đậm xuống đường, không hợp với trời mưa. Không có mưa. Xe buýt nằm chéo qua đường cong, người (áo nâu) đi trước bánh sau, chân chồng lên bánh xe. Không có xe khác.
- Nhận xét nhãn: Box bus [122,67,604,255] sát. Box person [318,210,45,129] sát, vis 1.0 dù người đứng đè lên vùng bánh xe; mask person phủ đúng lên phần bánh. 3 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ở đường ngoại ô, mật độ 40 xe/20 người hầu như không thấy được trong khung. Nên dùng spawn có định hướng, đặt xe và người trong bán kính khoảng 50 m quanh camera thay vì rải ngẫu nhiên cả bản đồ. Tăng mưa và độ ướt để che mảng texture lặp.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có đèn đường cao bên trái, cây lá vàng, tường gạch và bãi cỏ bên phải. Mặt đường xám mờ, hơi có sương, cũng có mảng sáng tối lặp lại như ảnh 10. Không có mưa, không có phản chiếu đèn. Người (đồ kaki) đi giữa hai bánh, trước xe buýt, thấy trọn người. Không có xe nào khác.
- Nhận xét nhãn: Box bus [157,78,544,239] sát, gương phải làm box dài tới x≈700. Box person sát, vis 1.0. Chỉ có 1 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh này gần như trùng bố cục ảnh 03 và 06 (xe buýt ngang, người giữa xe, đường trống). Nên đổi góc xe buýt (song song lề, chéo 30–45°) và khoảng cách người–camera (5–20 m) để lô không lặp lại một khuôn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố có chung cư nhiều tầng với dãy cửa cuốn bên phải. Trời tối, mặt đường xám mờ, không có mưa. Xe buýt rất gần, đuôi xe bị cắt ở mép trái ảnh, đầu xe nằm sát vỉa hè phải. Người (đồ kaki) đi trước bánh sau, chồng lên bánh xe, thấy trọn người. Không có xe nào dù có 34 xe trong nhãn.
- Nhận xét nhãn: Box bus [46,32,680,302] sát, gương làm box dài tới x≈726. Box person [242,204,52,146] sát. 34 xe bbox null: hầu hết xe trên bản đồ nằm ngoài khung hoặc sau xe buýt, nên lọc khỏi file nhãn. Không thiếu nhãn.
- Cần cải thiện kịch bản: Như ảnh 05, xe buýt gần hơn khoảng 10–12 m. Cần kiểm tra khoảng cách khi lưu frame. Phố chung cư này hợp để thêm xe đỗ dọc lề và người đi trên vỉa hè cho đúng mật độ đô thị.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cùng vị trí với ảnh 02: tường đá bên phải có đèn rọi tạo vệt sáng tròn, đèn đường đôi bên trái, dãy nhà mái dốc phía xa. Mặt đường ướt, có phản chiếu đèn, vẫn không có hạt mưa. Lần này xe buýt không đè lên cây, nằm ngang giữa hai làn. Người (áo vàng nâu) đi trước xe, gần bánh trước. Sau đuôi xe buýt bên trái có một xe con lộ ra một phần.
- Nhận xét nhãn: Box bus và person sát. Car #17 [222,235,23,29] vis 0.27 là xe con lộ một góc sau đuôi xe buýt; box nhỏ, sát ngưỡng 20 px, có thể giữ với cờ occluded. Car #2 [256,284,80,6] vis 0.028 chỉ là vệt cao 6 px dưới gầm, nên lọc. 24 xe bbox null.
- Cần cải thiện kịch bản: Vị trí này lặp lại ở nhiều ảnh (02, 13, 15 cùng bức tường đá; 04 và 14 cùng góc tường khác). Nên giới hạn mỗi spawn point tối đa 1–2 frame và lấy mẫu vị trí ở nhiều khu vực của Town03.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cùng góc phố với ảnh 04: tường đá có đèn rọi phía sau, tòa nhà phía trên, cột đèn bên trái, xe con đỏ đậu bên phải. Mặt đường ướt nhẹ, phản chiếu đèn xe, không có mưa rơi. Người (đồ nâu) đi trước bánh sau xe buýt, chân chồng lên vùng bánh xe. Xe buýt chắn ngang làn.
- Nhận xét nhãn: Box bus [130,66,615,263] sát, tính cả gương. Box person sát, vis 1.0. Car #14 [779,227,181,59] vis 0.97 sát, bị cắt ở mép phải ảnh; giữ nhưng nên gắn cờ truncated nếu định dạng có trường này. 30 xe bbox null.
- Cần cải thiện kịch bản: Xe đỏ xuất hiện ở cùng chỗ trong 04 và 14, chứng tỏ xe này đứng yên và hai frame chụp gần cùng vị trí. Nên tăng khoảng cách giữa các frame (thời gian hoặc quãng đường) và đổi spawn của xe đỗ giữa các lần chạy.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại là bức tường đá của ảnh 02 và 13, đèn đường phía sau xe buýt, vỉa hè bên trái. Mặt đường ướt, phản chiếu khá rõ, không có hạt mưa. Người (nữ, đồ kaki) đứng sát đầu xe buýt, chồng lên bánh trước, gần như kẹt giữa xe buýt và tường. Không có xe nào dù nhãn có 41 xe.
- Nhận xét nhãn: Box bus [175,86,564,230] sát. Box person [650,211,38,122] sát, chồng lên box bus ở vùng bánh trước, vis 0.999. 41 xe bbox null, đây là ảnh có số object rỗng nhiều nhất lô, nên lọc trước khi xuất. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người đứng ở mép đầu xe là ca hay (sắp bước ra), nhưng cần thêm frame liền sau khi người đã bước ra khỏi đầu xe khoảng 0.5–1 m để có chuỗi xuất hiện đột ngột. Đổi vị trí spawn khỏi bức tường đá này.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu phố có nhà đá bên trái, bên phải là vỉa hè có bồn cây, ghế băng, thùng rác. Mặt đường có các đốm sáng phản chiếu, không có hạt mưa. Ảnh có hai người: người chính (đồ kaki) đi trước bánh trước xe buýt; người thứ hai (nữ, áo ba lỗ xanh) đứng trên vỉa hè phải cạnh đầu xe. Người này mặc đồ mùa hè, không ô, không hợp với đêm mưa. S-01 nói "có thêm người khuất sau xe buýt", nhưng người thứ hai ở đây đứng ngoài, không bị khuất.
- Nhận xét nhãn: Person #3 [604,207,48,145] và person #7 [759,187,53,187] đều sát, vis 1.0; box bus sát. Người #7 đứng ngay cạnh gương xe buýt nên box bus và box person #7 chạm nhau nhưng mask tách đúng. 4 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Muốn có ca "người khuất sau xe buýt" thì đặt người phụ phía sau thân xe buýt so với camera (vis 0.1–0.5, chỉ lộ chân dưới gầm hoặc đầu qua cửa sổ). Gán trang phục mưa (áo mưa, ô) cho walker khi rain > 30.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Phố có công trình khung đỏ bên trái, tường gạch và mái nhà kiểu Á bên phải. Mặt đường xám, có mảng ướt sẫm màu bên trái, không có mưa rơi. Xe buýt rất gần, chiếm gần hết chiều ngang ảnh. Người (đồ kaki) đứng ở đuôi xe, trước bánh sau, đúng vị trí người vừa ló ra từ đuôi xe buýt. Không có xe khác.
- Nhận xét nhãn: Box bus [139,39,656,298] sát, tính cả gương phải tới x≈795. Box person [278,206,53,148] sát, vis 1.0. Chỉ 1 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Vị trí người ở đuôi xe tốt cho ca nguy hiểm, nên giữ. Xe buýt lại gần dưới 10 m, cần ràng buộc khoảng cách. Nên có thêm biến thể người cao thấp khác nhau (trẻ em cao dưới 1.3 m) vì trẻ em ló ra từ xe buýt là ca rất hay gặp.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ trên mặt đường, hàng rào gỗ và bụi cây bên phải, vỉa hè lát gạch bên trái, cây và nhà phía sau. Mặt đường có phản chiếu đèn đường (ướt) nhưng không có hạt mưa. Xe buýt gần, chiếm gần hết khung; người (đồ kaki) đi giữa hai bánh, trước xe, thấy trọn người. Không có xe khác.
- Nhận xét nhãn: Box bus [102,46,726,292] sát, gương kéo box tới x≈828. Box person [530,205,52,163] sát, vis 1.0. 26 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Mũi tên rẽ cho thấy đây là làn rẽ gần nút giao, nên có xe chờ rẽ. Thêm xe con trong làn của xe và ở làn bên cạnh. Bố cục "người giữa thân xe buýt, đường trống" lặp lại nhiều nên giảm tỉ lệ loại frame này.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có đèn giao thông đỏ ở cả hai bên, dãy nhà gạch đỏ có cửa sổ sáng đèn, vạch dừng trắng ngang đường. Mặt đường có vài mảng ướt phản chiếu, không có hạt mưa. Xe buýt nằm ngang ngay trên vạch dừng giữa ngã tư; người (đồ kaki) đi giữa hai bánh, quay nghiêng nên thân rất hẹp. Đèn đỏ mà không có xe nào chờ, trái với mật độ 40 xe.
- Nhận xét nhãn: Box bus [215,80,582,237] sát, gương kéo box tới x≈797. Box person [501,210,27,126] sát, rộng 27 px vì người quay nghiêng, vis 1.0. 4 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ở ngã tư có đèn đỏ nên đặt hàng xe dừng chờ ở các hướng để có xe con và xe bị che một phần. Cho người đi đúng trên vạch qua đường để khớp hành vi thật.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh nằm dưới cầu cạn: dầm thép phía trên, nhà gạch nhiều tầng hai bên. Đầu xe buýt sát (gần như chạm) trụ cầu bê tông bên phải. Mặt đường khô, chỉ hơi bóng; dưới cầu thì cũng không có mưa nên lệch "đêm mưa". Qua cửa sổ xe buýt thấy kết cấu vàng phía sau, kính trong suốt hoàn toàn trông thiếu thật. Người (đồ kaki) đi trước bánh trước, thấy trọn người. Không có xe khác.
- Nhận xét nhãn: Box bus [150,63,594,258] sát, tính cả gương. Box person [583,209,41,128] sát, vis 1.0. Trụ cầu không che xe buýt (vis 0.99), mask không bị lẫn. 14 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại các spawn point dưới cầu cạn và trong hầm nếu cần ca mưa (lô có 5/30 ảnh có mái che: 08, 20, 22, 23, 24). Đặt khoảng cách tối thiểu giữa xe buýt và vật cố định khoảng 1 m.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng, phía xa có cầu cạn, đèn giao thông đỏ bên phải, nhà gỗ bên trái. Mặt đường ướt, có vệt đèn pha phản chiếu, vẫn không có hạt mưa. Một xe con màu xanh đậm bật đèn pha, khuất một nửa sau đuôi xe buýt. Đây là ca che khuất xe tốt nhất lô. Người (đồ kaki) đi trước đuôi xe buýt gần bánh sau, thấy trọn người. Gần với S-01 nhất trong 30 ảnh, chỉ thiếu mưa.
- Nhận xét nhãn: Car #4 [49,234,129,77] vis 0.58 sát, giữ với cờ occluded. Car #2 [307,294,6,2] vis 0.001 là box 6×2 px, không nhìn thấy, phải lọc. Box bus [161,60,687,271] và box person sát. 1 xe bbox null.
- Cần cải thiện kịch bản: Giữ ảnh này làm mẫu chuẩn và sinh thêm biến thể quanh nó: thay đổi vis của xe phía sau (0.2–0.8), cho người ló ra ở đuôi xe, bật mưa để vệt đèn pha loang trên mặt đường.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm (tường gạch men trắng, đèn huỳnh quang trên trần), giống hầm ở ảnh 08. Ánh sáng tối, chỉ sáng ở phía phải. Một bức tường hoặc trụ bê tông ở tiền cảnh bên trái che phần đuôi xe buýt. Người (đồ nâu) đi trước bánh trước. Mặt đường khô; trong hầm không có mưa nên không đúng S-01. Không có xe khác.
- Nhận xét nhãn: Box bus [230,74,552,249] vis 0.86, mask trừ đúng phần bị trụ che. Box person [574,208,44,137] sát, vis 1.0. 19 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Như ảnh 08: bỏ spawn trong hầm hoặc tách thành kịch bản riêng. Tiền cảnh che xe buýt là ý hay; nên có thêm che khuất do xe con, cột đèn hoặc cây ngoài trời thay vì trụ trong hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu thép màu vàng (cầu cạn hoặc mái che), bên trái có hàng rào cây và ghế băng, bên phải là tòa nhà gạch có mặt kính xanh. Đây là ảnh sáng nhất lô (độ sáng trung bình khoảng 114/255), trông như chiều tối hơn là đêm. Mặt đường bóng, phản chiếu, nhưng có mái che phía trên nên không có mưa. Người (đồ kaki) đi giữa hai bánh, thấy trọn người. Không có xe khác.
- Nhận xét nhãn: Box bus [159,51,683,282] sát, gương kéo box tới x≈842. Box person [485,206,49,153] sát, vis 1.0. 1 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cố định sun_altitude về khoảng -8° và giới hạn ánh sáng nhân tạo để độ sáng các frame không chênh lệch quá xa (lô dao động từ khoảng 31 đến 114). Bỏ spawn dưới mái che.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ xe ngầm: dãy cột, đèn trần, làn đường cong. Một cột lớn ở tiền cảnh che đoạn giữa xe buýt, khiến xe buýt bị chia làm hai phần. Người đứng trước cột trong vùng tối, áo tối màu, gần như hòa vào nền, rất khó nhìn bằng mắt. Ảnh tối (độ sáng trung bình khoảng 51/255). Trong nhà nên không có mưa. Không có xe khác.
- Nhận xét nhãn: Box bus [109,59,628,274] bao cả hai phần nhìn thấy hai bên cột, vis 0.66, đúng quy ước một box cho một vật. Box person [304,207,53,150] vis 1.0 về mặt hình học nhưng gần như không phân biệt được với nền tối. Giữ làm ca khó (độ tương phản thấp) nhưng ghi chú để QC không coi là lỗi. 1 xe bbox null.
- Cần cải thiện kịch bản: Ca người tương phản thấp có giá trị nhưng nên tạo ngoài trời trong mưa đêm (áo tối, không có đèn đường gần) thay vì trong bãi xe ngầm. Bỏ spawn point trong bãi đỗ ngầm khỏi S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối (độ sáng trung bình khoảng 40/255), mặt nhựa sẫm ướt, sương mờ phía xa, có đảo cỏ và nhà mái đỏ sáng đèn bên phải. Ảnh duy nhất người băng qua đúng trên vạch qua đường (zebra) trước xe buýt. Áo tối nên người khó thấy. Sau đầu xe buýt có xe con đỏ bật đèn pha, khuất một nửa. Đây là ảnh có không khí "đêm mưa" thật nhất lô, dù vẫn không có hạt mưa.
- Nhận xét nhãn: Box person [538,211,33,117] sát, vis 1.0. Car #6 [664,235,57,36] vis 0.46 sát, giữ với cờ occluded. Car #2 [294,283,3,3] vis 0.002 là box 3×3 px dưới gầm, phải lọc. Box bus sát. 13 xe bbox null.
- Cần cải thiện kịch bản: Giữ làm mẫu chuẩn cùng ảnh 21. Lô cần thêm nhiều frame kiểu này: vạch qua đường, mặt nhựa tối ướt, xe bị che một phần. Bật particle mưa (precipitation ≥ 60) để có vệt mưa trước đèn pha.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lại dưới kết cấu thép vàng như ảnh 23 (cầu cạn), có cột bê tông bên trái, nhà gạch và tường đá bên phải. Mặt đường lộ rõ các mảng ô vuông sáng tối do lặp texture. Không mưa, mặt đường khô. Người (đồ kaki) đi giữa hai bánh trước xe buýt. Phía xa dưới gầm cầu bên trái có một xe con rất nhỏ.
- Nhận xét nhãn: Box bus [211,52,654,279] sát, gương kéo box tới x≈865. Box person sát, vis 1.0. Car #4 [113,230,9,4] vis 1.0 nhưng chỉ 9×4 px, dưới ngưỡng 20 px, nên lọc. 4 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kết cấu cầu cạn này lặp lại ở 20, 23, 26. Giảm frame tại khu này và tăng wetness/puddles để che mảng texture lặp trên mặt đường.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất lô (độ sáng trung bình khoảng 31/255). Bức tường nhà tối màu ở tiền cảnh trái che phần đuôi xe buýt; tường đá có đèn rọi bên phải. Mặt đường ướt, phản chiếu ánh đèn. Người đứng sát đuôi xe buýt, ngay mép tường, gần như chìm trong bóng tối, chỉ chân được đèn chiếu. Đây đúng là ca người ló ra từ đuôi xe buýt trong đêm, rất khó và có giá trị.
- Nhận xét nhãn: Box bus [342,78,492,243] vis 0.80, mask trừ đúng phần bị tường che. Box person [383,209,29,131] sát theo mask, vis 1.0, nhưng bằng mắt gần như không thấy. Giữ và gắn ghi chú ca khó, không lọc. 12 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tạo thêm biến thể của frame này với độ sáng khác nhau (có và không có đèn đường gần), trang phục sáng và tối, và người đã bước ra 0.5–1 m để có chuỗi thời gian người xuất hiện.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư có cửa cuốn bên phải, giống ảnh 12. Mặt đường xám, ẩm nhẹ, không có mưa. Hai người: người chính (đồ kaki) đứng ở đầu xe buýt cạnh bánh trước, sắp bước ra; người thứ hai (áo kẻ ca rô, quần jean) đứng trên vỉa hè xa bên phải. Người thứ hai không khuất sau xe buýt như S-01 mô tả. Không có xe con nào.
- Nhận xét nhãn: Person #3 [665,206,53,152] sát, vis 1.0. Person #29 [904,207,40,92] sát, vis 0.999, chữ nhãn bị cắt ở mép ảnh nhưng box vẫn nằm trong ảnh. Box bus [97,61,670,274] sát. 35 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người ở đầu xe buýt là vị trí tốt. Thêm người phụ thật sự khuất sau xe buýt (chỉ lộ chân qua gầm) và cho người trên vỉa hè có hành vi đi bộ hoặc chuẩn bị qua đường thay vì đứng yên.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn giao thông vàng bên trái, cột trắng ngay sau đầu xe buýt bên phải, cây và hàng rào phía xa. Mặt đường xám, hơi ẩm, không có mưa. Người (áo nâu) đi trước bánh sau xe buýt, thấy trọn người. Đầu xe buýt gần sát cột đèn. Không có xe khác ở ngã tư.
- Nhận xét nhãn: Box bus [227,75,598,245] sát, gương kéo box tới x≈825, chồng lên cột trắng. Box person [404,209,40,131] sát, vis 1.0. 10 xe bbox null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lại là ngã tư trống (như 03, 19). Cần spawn xe theo luồng đèn: xe dừng chờ ở hướng đèn đỏ, xe chạy ở hướng đèn xanh, để có ca xe con xuất hiện cùng người.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ tư xuất hiện bức tường đá có đèn rọi (cùng 02, 13, 15). Cột đèn và vỉa hè bên trái, nhà mái đỏ và cây phía xa. Mặt đường ẩm, phản chiếu nhẹ, không có hạt mưa. Người (đồ kaki, đội mũ trùm) đi trước bánh trước xe buýt. Không có xe con nhìn thấy.
- Nhận xét nhãn: Box bus [275,89,539,226] sát. Box person [599,211,38,117] sát, vis 1.0. Car #2 [295,278,81,11] vis 0.094 là vệt cao 11 px dưới gầm xe buýt, nên lọc. 34 xe bbox null.
- Cần cải thiện kịch bản: Bức tường đá này chiếm 4/30 ảnh, cộng các khu lặp khác thì nền cảnh rất ít đa dạng. Lấy mẫu spawn point đều trên Town03 (hoặc thêm Town05, Town10HD) và giới hạn số frame mỗi vị trí.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không thấy mưa.** Cả 30 ảnh không có hạt mưa hay vệt nước bắn. Nhiều ảnh chỉ có mặt đường ẩm hoặc phản chiếu đèn (07, 13, 21, 25, 27). Một số ảnh mặt đường khô, có bóng đổ gắt (06, 10). 5/30 ảnh nằm trong hầm, bãi xe ngầm hoặc dưới cầu cạn (08, 20, 22, 23, 24), nơi không có mưa. Độ sáng trung bình dao động từ khoảng 31 (ảnh 27) đến 114 (ảnh 23), không đồng nhất với "chập tối, mặt trời −8°". Phần thời tiết của S-01 hầu như không đạt.
  2. **Bố cục lặp một khuôn, nền ít đa dạng.** 30/30 ảnh cùng một xe buýt Fuso Rosa trắng sọc xanh, luôn nằm vuông góc chắn ngang đường (khó gặp ngoài thực tế). Người chính luôn đi trước thân xe buýt và thấy trọn người: visibility của person thấp nhất là 0.999, nên ca "người khuất sau xe buýt" không có ảnh nào. Người đi bộ phần lớn mặc đồ kaki/nâu, không ai cầm ô hay mặc áo mưa. Cùng một bức tường đá có đèn rọi xuất hiện ở 4 ảnh (02, 13, 15, 30); cầu cạn khung vàng ở 3 ảnh (20, 23, 26); góc phố xe đỏ ở 2 ảnh (04, 14). Mặt đường lộ mảng texture lặp (10, 11, 26). Lỗi spawn: xe buýt đè lên cây ở ảnh 02, xe buýt gần hơn 10 m ở 05, 12, 17.
  3. **Mật độ trên giấy không khớp với ảnh, nhãn có nhiều object rác.** objects.json có 533 object nhưng 457 (86%) có bbox null vì bị che hoàn toàn hoặc ngoài khung. Chỉ có 14 box car nhìn thấy, trong đó chỉ khoảng 6 ảnh có xe con dùng được (04, 07, 13, 14, 21, 25). 8 box car là vệt mỏng dưới gầm xe buýt hoặc quá nhỏ, cần lọc: 2b359456 #4, 3c3a5540 #7, 40394169 #2, 659549ba #2, a3cc7d29 #2 (6×2 px), cac46a37 #2 (3×3 px), d5f2d73a #4 (9×4 px), f49a4e3a #2. Box bus luôn tính cả gương chiếu hậu, làm box dài thêm 30–40 px; cần thống nhất quy ước này. Ngoài các lỗi trên, box và mask của bus/person đều sát, chưa thấy vật nhìn thấy mà thiếu nhãn.
- Tình huống còn thiếu:
  - Người bị xe buýt che một phần (vis 0.1–0.7): chỉ lộ chân qua gầm, nửa người ló ra ở đầu hoặc đuôi xe. Đây là trọng tâm của S-01 nhưng không có ảnh nào.
  - Trẻ em và người thấp; người cầm ô, mặc áo mưa; nhóm 2–3 người qua đường cùng lúc.
  - Xe con ở ngay phía trước trong làn của xe (S-01 yêu cầu "một xe con phía trước" nhưng không ảnh nào có). Xe chờ đèn đỏ ở các ngã tư 03, 19, 29.
  - Mưa thật: vệt mưa, giọt nước trên ống kính, vệt đèn pha loang trên mặt đường ướt, chói đèn xe ngược chiều.
  - Xe buýt đỗ song song lề tại điểm dừng (tình huống thực tế nhất ở Việt Nam), xe buýt nhiều mẫu và màu khác nhau.
  - Chuỗi frame liên tiếp người bước ra khỏi xe buýt. Lô hiện tại chỉ có ảnh rời.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: rain 42 → khoảng 70, bật precipitation_deposits khoảng 60 và wetness khoảng 80 để thấy vệt mưa và vũng nước. Giữ sun_altitude −8°, kiểm tra độ sáng trung bình mỗi frame nằm trong khoảng 40–80 và bỏ frame lệch.
  - Vị trí: loại spawn point có mái che (hầm, bãi ngầm, dưới cầu). Mỗi spawn point tối đa 2 frame. Lấy mẫu đều trên Town03 và thêm Town05/Town10HD để nền đa dạng.
  - Xe buýt: kiểm tra va chạm với cây, cột, tường trước khi lưu. Khoảng cách 10–12 m kiểm tra bằng code. Góc đặt gồm song song lề (50%), chéo 30–45° (30%) và ngang (20%). Đổi màu và mẫu xe nếu có blueprint.
  - Người: 50% frame có người khuất một phần sau xe buýt (vis 0.1–0.7), có trẻ em, ô, áo mưa, 1–3 người. Cho người đi trên vạch qua đường và sinh chuỗi 5–10 frame lúc người bước ra.
  - Xe: spawn có định hướng, đặt 1 xe con trong làn của xe cách 15–25 m và 3–5 xe trong bán kính 50 m quanh camera, thay vì rải 40 xe khắp bản đồ.
  - Xuất nhãn: bỏ object bbox null. Lọc box có cạnh ngắn dưới 10–20 px hoặc vis dưới 0.1. Gắn cờ occluded khi vis dưới 0.7, truncated khi box chạm mép ảnh. Ghi rõ quy ước box bus có hay không tính gương.
