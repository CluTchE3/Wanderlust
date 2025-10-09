# Wanderlust 🌍 - Explore and Share Your Travel Experiences

Wanderlust is a platform designed for travelers to discover and share unique travel experiences. It allows users to browse listings of various destinations, read and write reviews, and connect with other travelers. The application provides a seamless experience for planning and documenting travel adventures. Core features include user authentication, listing management, review system, and image storage.

## 🔗 Live Demo
👉 [Visit Arogyam](https://your-live-link.com/)

## 🚀 Key Features

- **User Authentication:** Secure user registration, login, and session management using Passport.js.
- **Listing Management:** Create, read, update, and delete listings with detailed descriptions, images, and pricing.
- **Review System:** Users can leave reviews and ratings for listings, fostering a community-driven platform.
- **Image Storage:** Utilizes Cloudinary for efficient and scalable image storage.
- **Interactive Maps:** (Future Enhancement) Integration with map APIs to display listing locations visually.
- **Responsive Design:** Ensures a consistent user experience across various devices.
- **Asynchronous Error Handling:** Implements `wrapAsync` utility for streamlined error management in asynchronous operations.
- **Authorization Middleware:** Employs `isOwner` middleware to restrict listing modifications to authorized users.

## 🛠️ Tech Stack

- **Frontend:**
    - HTML
    - CSS
    - JavaScript
    - EJS (Templating Engine)
    - Bootstrap (CSS Framework)
- **Backend:**
    - Node.js
    - Express.js (Web Framework)
- **Database:**
    - MongoDB (NoSQL Database)
    - Mongoose (ODM)
- **Authentication:**
    - Passport.js
    - passport-local
    - passport-local-mongoose
- **Image Storage:**
    - Cloudinary
    - multer-storage-cloudinary
    - Multer
- **Middleware:**
    - express-session
    - connect-mongo
    - connect-flash
    - method-override
- **Utilities:**
    - dotenv (Environment Variables)
    - path (Node.js Module)
    - wrapAsync (Custom Error Handling)
    - ExpressError (Custom Error Class)
- **Other:**
    - ejs-mate (Template Engine)

## 📦 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)
- MongoDB installed and running
- Cloudinary account and API keys
- Basic understanding of JavaScript, Node.js, and Express.js

### Installation

1.  Clone the repository:

    ```bash
    git clone <repository-url>
    cd Wanderlust
    ```

2.  Install dependencies:

    ```bash
    npm install
    ```

3.  Set up environment variables:

    - Create a `.env` file in the root directory.
    - Add the following environment variables, replacing the placeholders with your actual values:

    ```
    CLOUDINARY_CLOUD_NAME=<your_cloudinary_cloud_name>
    CLOUDINARY_API_KEY=<your_cloudinary_api_key>
    CLOUDINARY_API_SECRET=<your_cloudinary_api_secret>
    MONGO_URL=mongodb://localhost:27017/wanderlust
    SESSION_SECRET=<your_session_secret>
    ```

### Running Locally

1.  Start the MongoDB server:

    ```bash
    mongod
    ```

2.  Start the application:

    ```bash
    npm start
    ```

3.  Open your browser and navigate to `http://localhost:3000` (or the port specified in your `app.js` file).

## 💻 Project Structure

```
📂 Wanderlust
├── 📁 controllers
│   ├── 📄 listing.js
│   ├── 📄 reviews.js
│   └── 📄 users.js
├── 📁 middlewares
│   ├── 📄 isLoggedin.js
│   └── 📄 isOwner.js
├── 📁 models
│   ├── 📄 listing.js
│   ├── 📄 review.js
│   └── 📄 user.js
├── 📁 routes
│   ├── 📄 listing.js
│   ├── 📄 review.js
│   └── 📄 user.js
├── 📁 utils
│   ├── 📄 ExpressError.js
│   └── 📄 wrapAsync.js
├── 📄 cloudConfig.js
├── 📄 app.js
├── 📄 package.json
├── 📄 package-lock.json
└── 📄 README.md
```

## 📸 Screenshots

(Add screenshots of your application here to showcase its features and UI)

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute to this project, please follow these steps:

1.  Fork the repository.
2.  Create a new branch for your feature or bug fix.
3.  Make your changes and commit them with descriptive commit messages.
4.  Push your changes to your fork.
5.  Submit a pull request.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📬 Contact

If you have any questions or suggestions, feel free to contact me at [Your Email].

💖 Thanks for checking out Wanderlust! Happy travels!

This is written by [readme.ai](https://readme-generator-phi.vercel.app/).
