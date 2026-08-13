# Hạn chế & Hướng phát triển

## Hạn chế hiện tại

- **Dữ liệu ít**: Data thu thập còn hạn chế, đặc biệt microsleep rất khó diễn, dễ lẫn với awake → AI vẫn còn nhầm lẫn
- **Độ phân giải cố định**: Resolution cố định 640 x 480, không linh hoạt với điều kiện ánh sáng
- **FPS chưa tối ưu tối đa**: FPS chỉ dao động 20-30fps
- **Phụ thuộc AI**: Hiện tại đa phần sử dụng AI để detect

## Hướng phát triển

- Collect video từ nhiều người khác nhau (50+ người)
- Dùng HDR processing (tone mapping) để cải thiện chất lượng ảnh
- Thêm face detection confidence filter: skip frames có low confidence
- Thêm tỉ lệ nhắm/mở mắt, tần suất nháy mắt để bắt chính xác hơn
