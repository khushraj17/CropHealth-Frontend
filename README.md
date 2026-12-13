# 🌱 CropSense – Frontend

**An AI-powered crop disease detection platform.**

CropSense is a web-based platform designed to help users identify crop diseases through image analysis. Users can upload an image of an affected plant and receive an AI-generated disease prediction with a confidence score.

This repository contains the frontend application built using React and Vite.

> 🚧 **Project Status: Work in Progress**

## ✨ Features

- **Landing Page:** Introduction to CropSense and its purpose.
- **Crop Scanner:** Interface for uploading crop images and initiating disease analysis.
- **AI Prediction Results:** Displays the predicted disease and confidence score returned by the backend.
- **Dashboard:** Dedicated dashboard interface for the crop health workflow.
- **Responsive UI:** Designed to provide a usable experience across different screen sizes.
- **API Integration:** Communicates with the FastAPI backend using Axios.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend UI |
| Vite | Development server and build tool |
| JavaScript | Application logic |
| Axios | API communication |
| React Router | Client-side routing |
| Lucide React | Icons |
| CSS | Styling and layouts |

## 🏗️ Project Structure

```text
CropHealth-Frontend/
│
├── public/
│   ├── favicon.svg
│   └── icons.svg
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── dashboard/
│   │   ├── landing/
│   │   └── scanner/
│   │
│   ├── context/
│   │   └── ThemeContext.jsx
│   │
│   ├── hooks/
│   │
│   ├── pages/
│   │   ├── LandingPage/
│   │   └── ScannerPage/
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── .env
├── package.json
└── vite.config.js
```


## 🔗 Backend Integration

The frontend communicates with the CropSense backend through REST APIs.

**Backend Repository:**

https://github.com/khushraj17/CropHealth-backend

**Main API Endpoint:**

```http
POST /api/v2/scans/upload
```

The image is uploaded as multipart form data, and the backend returns the prediction information.

## 🚀 Live Demo

**Frontend:** https://crop-health-chi.vercel.app/

## 🔮 Future Improvements

- Improve the crop scanning experience.
- Add more crop types and disease categories.
- Improve prediction result presentation.
- Add scan history and detailed disease information.
- Improve error handling and loading states.
- Enhance accessibility and mobile responsiveness.

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

If you find a bug or have an idea for improvement, feel free to open an issue or submit a pull request.

## 👨‍💻 Contributors

- Khushraj Rane
- Priyansh
- Kishan

---

**Built with the goal of exploring how AI can contribute to smarter agriculture.**