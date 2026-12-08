# Qwen-Image-2.1 Không Che — Hướng dẫn cài đặt và sử dụng

Chạy trên máy cá nhân bằng Stability Matrix + ComfyUI. Đã kiểm tra trên RTX 3060 12GB.

## 1. Download những thứ cần thiết

| Thứ cần tải | Link | Ghi chú |
|---|---|---|
| Stability Matrix | https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-win-x64.zip | Phần mềm quản lý và mở ComfyUI |
| Model Q6_K GGUF | https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized | Card 12GB lấy `qwen-image-2.1-step90000-Q6_K.gguf` |
| Model INT8 | https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized | Card 16GB lấy `qwen-image-2.1-step90000-INT8-ConvRot-comfy.safetensors` |
| Text encoder + VAE | https://huggingface.co/Comfy-Org/Qwen-Image-2.1 | Lấy `qwen3vl_8b_int8_convrot.safetensors` và `qwen_image_2.1_vae_bf16.safetensors` |
| Turbo LoRA 8 bước | https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-LoRA-v0.1 | Lấy `chatrlabs-omni-turbo-8step-fp32.safetensors` |
| Node đọc GGUF | https://github.com/leejet/ComfyUI-GGUF | Chỉ cần khi dùng bản Q6_K GGUF |
| Workflow dựng sẵn | Thư mục `workflows` trong repo này | Sửa ảnh và vẽ từ chữ, cấu hình cho RTX 3060 |

Tổng dung lượng tải khoảng 17-18GB. Chừa ít nhất 40GB trống trên SSD.

## 2. Hướng dẫn cài đặt

1. Giải nén Stability Matrix vào thư mục ngắn trên SSD, ví dụ `D:\AI`. Giữ Portable Mode.
2. Mở Stability Matrix, chọn **Don't Share Analytics**, cài gói **ComfyUI by Comfy-Org**. Bỏ qua các model gợi ý.
3. Đặt file đã tải vào thư mục dùng chung:
   - Model Q6_K hoặc INT8: `Data\Models\DiffusionModels`
   - Text encoder: `Data\Models\TextEncoders`
   - VAE: `Data\Models\VAE`
   - Turbo LoRA: `Data\Models\Lora`
4. Nếu dùng Q6_K GGUF: vào **Packages**, thẻ ComfyUI, biểu tượng mảnh ghép, bấm dấu **+**, dán `https://github.com/leejet/ComfyUI-GGUF`.
5. Khởi động lại ComfyUI, bấm **Open Web UI**.
6. Kéo file workflow trong thư mục `workflows` vào cửa sổ ComfyUI.

## 3. Hướng dẫn sử dụng

- **Sửa ảnh:** mở workflow `image-edit-turbo-8step-rtx3060.json`, tải ảnh mẫu vào hộp Load Image, sửa câu lệnh ở hộp chữ giữa, bấm **Run**.
- **Vẽ từ chữ:** mở workflow `text-to-image-turbo-8step-rtx3060.json`, gõ mô tả vào hộp chữ, bấm **Run**.
- Cài đặt sẵn trong workflow: Turbo 8 bước, CFG 1.0, LoRA strength 1.0, batch 1.
- Kích thước ảnh khoảng 1024x1024 hoặc 768x1152.
- Ảnh kết quả hiện ở hộp ngoài cùng bên phải và tự lưu trong thư mục output của ComfyUI.
- Card 16GB dùng bản INT8: thay node nạp GGUF bằng node nạp diffusion model thường, chọn file INT8.

## 4. Lưu ý

- Node GGUF bắt buộc dùng bản **leejet**. Bản gốc city96 không nhận Qwen-Image-2.1, báo lỗi Unknown model architecture. Chỉ cài một bản GGUF duy nhất.
- Workflow sửa ảnh phải tải ảnh mẫu trước khi bấm Run, không sẽ báo Media input missing.
- Node báo đỏ: file đặt sai thư mục hoặc chưa khởi động lại ComfyUI.
- Hết VRAM: đóng bớt phần mềm nặng, giữ batch 1, giảm kích thước ảnh, hoặc hạ xuống bản Q5_K_M.
- ComfyUI chưa có tiếng Việt: vào bánh răng, **Comfy**, **Locale**, **Language**, chọn English.
- Model này chỉ làm ảnh tĩnh. Làm video cần model riêng như Wan 2.2 trong cùng ComfyUI.
- Chạy hoàn toàn trên máy cá nhân, không cần đưa ảnh lên mạng.
- Giấy phép Qwen Research License thiên về nghiên cứu và đánh giá. Dùng thương mại cần kiểm tra lại điều khoản.
