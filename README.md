# 🖼️ AWS Image Pixelation Pipeline (Serverless)

## 📌 Overview
This project is a fully serverless image processing pipeline built using **AWS Lambda and S3**.  

When an image is uploaded to the source S3 bucket, a Lambda function is triggered automatically. The function processes the image using the **Pillow (PIL) library** and generates multiple pixelated versions.

---

## ⚙️ Architecture


S3 (Source Bucket)
↓
AWS Lambda (Trigger)
↓
Image Processing (Pillow)
↓
S3 (Processed Bucket)


---

## ✨ Features

- Event-driven architecture using S3 triggers
- Serverless processing with AWS Lambda
- Image pixelation in multiple resolutions:
  - 8x8
  - 16x16
  - 32x32
  - 48x48
  - 64x64
- Automatic storage of processed images in S3
- Scalable and cost-efficient design

---

## 🛠️ Tech Stack

- AWS Lambda
- Amazon S3
- Python 3.10
- Pillow (PIL)
- boto3

---

## 📂 Project Structure


image-pixelation-aws-project/
│
├── backend/
│ └── lambda_function.py
│
├── frontend/
│ └── index.html
│
├── output/
├── examples/
└── README.md


---

## 🚀 How It Works

1. Upload an image to the **source S3 bucket**
2. S3 event triggers the **Lambda function**
3. Lambda downloads the image
4. Image is processed into multiple pixelated versions
5. Processed images are uploaded to the **processed S3 bucket**

---

## 📸 Output Example

Processed images will be stored as:


pixelated-8x8-image.jpg
pixelated-16x16-image.jpg
pixelated-32x32-image.jpg
pixelated-48x48-image.jpg
pixelated-64x64-image.jpg


---

## 🔐 Permissions Required

Lambda execution role must have:

- s3:GetObject (source bucket)
- s3:PutObject (processed bucket)

---

## 👩‍💻 Author

Reshika Dhakal  
BSc Computer Science Student  
AWS Cloud & Data Enthusiast

---

## ⭐ Future Improvements

- Real frontend with S3 signed URL upload
- Image preview before/after processing
- React-based UI
- CI/CD deployment pipeline