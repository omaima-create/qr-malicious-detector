# 🛡️ AI-Powered QR Code Security Scanner

QR codes can hide links to phishing pages and malware ("quishing"). This project uses machine learning to analyze the URL inside a QR code and warn you before you visit it.

## 🚀 Try it
(https://colab.research.google.com/github/omaima-create/qr-malicious-detector/blob/main/QR_Scanner_App.ipynb)

Click the badge, then **Runtime → Run all**. No installation needed.

## How it works
1. Upload a QR code image (or type a URL)
2. The QR code is decoded with pyzbar
3. 25+ URL features are extracted (length, IP address, suspicious words, risky TLDs, shorteners, entropy...)
4. A trained classifier predicts **SAFE** or **MALICIOUS** with a confidence score
5. A security report explains the result

## Results
- Dataset: YOUR_DATASET_NAME
- Accuracy: XX% | Precision: XX% | Recall: XX%

## Limitations
- It only analyzes the URL text, not the page behind it
- It can give false positives and false negatives

## Security note
Only load `.pkl` files from sources you trust, because pickle files can run code.

## Author
Omaima, Master's student in cybersecurity
