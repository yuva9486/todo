# To-Do List App

This is a MERN stack application that allows users to manage their to-do items. The application consists of a client-side built with React and a server-side built with Node.js and Express.

## Project Structure

```
todo-mern-app
├── client                # Client-side application
│   ├── public            # Public assets
│   │   └── index.html    # Main HTML file
│   ├── src               # Source files for React app
│   │   ├── components     # React components
│   │   ├── pages         # React pages
│   │   ├── services      # API service functions
│   │   ├── hooks         # Custom hooks
│   │   ├── contexts      # Context API for global state
│   │   ├── styles        # CSS styles
│   │   └── utils         # Utility functions
│   └── package.json      # Client-side dependencies
├── server                # Server-side application
│   ├── src               # Source files for Node.js app
│   │   ├── controllers    # Request handlers
│   │   ├── models        # Mongoose models
│   │   ├── routes        # API routes
│   │   ├── config        # Database configuration
│   │   └── middleware    # Middleware functions
│   └── package.json      # Server-side dependencies
├── .env.example          # Example environment variables
├── package.json          # Overall project dependencies
└── README.md             # Project documentation
```

## Getting Started

### Prerequisites

- Node.js
- MongoDB

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the client directory and install dependencies:
   ```
   cd client
   npm install
   ```

3. Navigate to the server directory and install dependencies:
   ```
   cd ../server
   npm install
   ```

### Running the Application

1. Start the server:
   ```
   cd server
   npm start
   ```

2. Start the client:
   ```
   cd ../client
   npm start
   ```

### Features

- Add, edit, and delete to-do items.
- Mark to-do items as completed.
- Responsive design for mobile and desktop.

### Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or features.

### License

This project is licensed under the MIT License.