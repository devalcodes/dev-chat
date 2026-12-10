# Dev Chat

**Dev Chat** is a real-time chat application designed for developers to collaborate, share ideas, and communicate efficiently. Built with simplicity, speed, and developer-friendly features in mind, Dev Chat is the perfect tool for teams and communities.

---

## Features

- **Real-Time Messaging**: One-to-one chats delivered instantly over Socket.IO.
- **Image Sharing**: Send images in a chat (stored on Cloudinary).
- **Online Status**: See who is online, and filter the contact list to online users only.
- **Profiles**: Sign up, log in and set a profile picture.
- **Themes**: Pick a theme on the Settings page, light and dark included.

---

## Installation

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB (for backend database)

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/devalcodes/dev-chat.git
   cd dev-chat

2. Install dependencies:
      ```bash
   npm run build

3. Set up environment variables:
   Create a `.env` file in the `backend` folder and add the following:
   ```bash
    PORT=5001
    MONGODB_URI=
    JWT_SECRET=
    NODE_ENV=development
    CLOUDINARY_CLOUD_NAME=
    CLOUDINARY_API_KEY=
    CLOUDINARY_API_SECRET=

5. Start the backend and the frontend, each in its own terminal:
   ```bash
   npm run dev --prefix backend
   npm run dev --prefix frontend

6. Open your browser and navigate to:
   ```bash
   http://localhost:5173

---

## Usage

1. **Sign Up**: Create an account or log in with your existing credentials.
2. **Pick a Contact**: Choose someone from the sidebar to open a chat.
3. **Send Messages and Images**: Type a message or attach an image.
4. **Change the Look**: Choose a theme on the Settings page.

---

## Tech Stack

- **Frontend**: React, Tailwind CSS, daisyUI, Zustand
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Authentication**: JSON Web Tokens (JWT)
- **Real-Time Communication**: Socket.IO
- **Image Storage**: Cloudinary

---

## Contributing

We welcome contributions! To contribute:

1. Fork the repository.
2. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name

3. Commit your changes:
   ```bash
   git commit -m "Add your message here"

4. Push to your branch
   
5. Open a Pull Request

## Contact

For questions or support, feel free to reach out:

- **Email**: devalcodes@gmail.com
- **GitHub**: [Dev Chat Repository](https://github.com/devalcodes/dev-chat)

## Author

Dev Chat was built by **Devalnath Manikandan (Deval Nath)**, an organic growth marketer and software engineer, as one of his early full-stack projects. His name is also written as one word, devalnath or devalnathmanikandan.

- Website: [devalnath.com](https://www.devalnath.com)
- GitHub: [@devalcodes](https://github.com/devalcodes)
