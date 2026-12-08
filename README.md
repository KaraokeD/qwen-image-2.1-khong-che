# Quy trình cài Qwen-Image-2.1 Uncensored Omni trên Stability Matrix + ComfyUI

Đã cài đặt xong ngày 08/12/2026 trên máy công ty RTX 3060 12GB: ComfyUI khởi động được và nhận đủ 4 file model. Ảnh tạo đầu tiên chưa được xác nhận trong lúc viết bản này.

## 1. Các repo và link tải

- Model chính (bản nén sẵn): https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized
- Turbo LoRA 8 bước: https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-LoRA-v0.1
- Text encoder và VAE: https://huggingface.co/Comfy-Org/Qwen-Image-2.1
- Node đọc GGUF (bản leejet): https://github.com/leejet/ComfyUI-GGUF
- Stability Matrix: https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-win-x64.zip

## 2. Chọn file theo card đồ họa

### Card 12GB VRAM (ví dụ RTX 3060)
- Model: `qwen-image-2.1-step90000-Q6_K.gguf` (khoảng 6GB)
- Cần thêm node ComfyUI-GGUF bản leejet để đọc file GGUF.

### Card 16GB VRAM (ví dụ RTX 5080)
- Model: `qwen-image-2.1-step90000-INT8-ConvRot-comfy.safetensors` (khoảng 7,26GB)
- Không cần node GGUF.

### File dùng chung cho cả hai
- Text encoder: `qwen3vl_8b_int8_convrot.safetensors` (khoảng 9,35GB)
- VAE: `qwen_image_2.1_vae_bf16.safetensors` (khoảng 0,68GB)
- Turbo LoRA: `chatrlabs-omni-turbo-8step-fp32.safetensors` (671MB)

Tổng dung lượng tải khoảng 17-18GB. Nên chừa ít nhất 40GB trống trên SSD.

## 3. Cài đặt

1. Giải nén Stability Matrix vào thư mục ngắn trên SSD, ví dụ `D:\AI`. Giữ Portable Mode, kiểm tra Data Directory nằm trên ổ SSD muốn dùng.
2. Mở Stability Matrix, chọn Don't Share Analytics.
3. Cài gói **ComfyUI by Comfy-Org**. Bỏ qua các model gợi ý như Anima, Nova Anime XL.
4. Đặt file model vào thư mục dùng chung của Stability Matrix:
   - Model Q6_K hoặc INT8: `Data\Models\DiffusionModels`
   - Text encoder: `Data\Models\TextEncoders`
   - VAE: `Data\Models\VAE`
   - Turbo LoRA: `Data\Models\Lora`
5. Nếu dùng bản GGUF: vào Packages, thẻ ComfyUI, biểu tượng mảnh ghép, bấm dấu + và dán `https://github.com/leejet/ComfyUI-GGUF`.
   - Quan trọng: không cài bản ComfyUI-GGUF gốc của city96. Bản đó không nhận kiến trúc qwen_image21 và báo lỗi Unknown model architecture.
   - Chỉ cài một bản GGUF duy nhất, hai bản trùng tên node sẽ xung đột.
6. Khởi động lại ComfyUI sau khi cài node và đặt model.
7. Giao diện ComfyUI chưa có tiếng Việt. Vào bánh răng, Comfy, Locale, Language, chọn English.

## 4. Workflow và cài đặt chạy

Lấy workflow mẫu trong thư mục `ComfyUI_workflows` của repo model chính:
- Sửa ảnh: `Qwen-Image-2.1-Uncensored-Omni-Turbo-8step-i2i-example.json`
- Vẽ từ chữ: `Qwen-Image-2.1-Uncensored-Omni-Turbo-8step-t2i-example.json`

Workflow mẫu đang chọn sẵn model BF16 và encoder BF16, phải sửa lại:
- Node nạp model: bản GGUF dùng `Unet Loader (GGUF)` chọn file Q6_K. Bản INT8 dùng node nạp diffusion model thường chọn file INT8.
- CLIPLoader: chọn `qwen3vl_8b_int8_convrot.safetensors`, type `qwen_image`.
- VAELoader: chọn `qwen_image_2.1_vae_bf16.safetensors`.
- LoRA loader: chọn Turbo 8 bước, strength 1.0.
- Sampler: 8 bước, CFG 1.0, sampler euler, batch 1, dùng dãy sigma của workflow Turbo gốc qua node ManualSigmas. Không tự đổi sang scheduler simple: repo ChatR cho biết họ kiểm chứng Turbo LoRA với euler + ManualSigmas, các scheduler khác chưa được benchmark.
- Kích thước khoảng 1024x1024 hoặc 768x1152 tùy tỉ lệ ảnh.

## 5. Lỗi hay gặp

- Báo thiếu woman.png hoặc Media input missing: workflow sửa ảnh cần tải ảnh đầu vào trước khi bấm Run.
- Node model báo đỏ: file đặt sai thư mục hoặc chưa khởi động lại ComfyUI.
- Unknown model architecture: đang dùng node GGUF của city96, phải đổi sang bản leejet.
- Hết VRAM: đóng bớt phần mềm nặng, giữ batch 1, giảm kích thước ảnh, hoặc hạ xuống bản Q5_K_M.
- Da bị lốm đốm, mặt bị lệch: đổi seed, dùng ảnh mẫu rõ mặt và toàn thân, mỗi lần sửa ít thay đổi hơn, hoặc thử workflow 35 bước.

## 6. Lưu ý

- Model này chỉ làm ảnh tĩnh. Làm video cần model riêng như Wan 2.2 trong cùng ComfyUI.
- Chạy hoàn toàn trên máy cá nhân, không cần đưa ảnh lên mạng.
- Giấy phép Qwen Research License thiên về nghiên cứu và đánh giá, dùng thương mại cần kiểm tra lại điều khoản.

## Workflow dựng sẵn

Thư mục `workflows` có hai workflow Turbo 8 bước đã cấu hình cho card 12GB dùng Q6_K GGUF:
- `image-edit-turbo-8step-rtx3060.json`: sửa ảnh có sẵn.
- `text-to-image-turbo-8step-rtx3060.json`: vẽ ảnh từ chữ.

Kéo file JSON vào cửa sổ ComfyUI để mở. Với card 16GB dùng bản INT8, thay node nạp GGUF bằng node nạp diffusion model thường và chọn file INT8.
