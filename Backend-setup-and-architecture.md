# Setup and Architecture

## Backend Architecture
The backend system is built using Node.js with Express.js framework, connecting to a MySQL database. The system handles assignment management and student submission processing.

### Technologies Used
- Node.js
- Express.js
- MySQL2
- Multer (for file uploads)
- CORS
- dotenv (for environment variables)

### Project Structure

server/                                                                                                                                                        
├── config/                                                                                                                                                  
│   └── db.js         # Database configuration                                                                                                                   
├── uploads/          # Directory for file uploads                                                                                                                  
├── index.js         # Main server file                                                                                                                            
├── package.json     # Dependencies and scripts                                                                                                                         
└── .env            # Environment variables                                                                                                                     
### Installation and Setup

1. Install Dependencies:
```bash
npm install express mysql2 cors multer dotenv
```

2. Database Configuration (db.js):
```javascript
import mysql from 'mysql2';
import dotenv from 'dotenv';

dotenv.config();

const connection = mysql.createConnection({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
});

export default connection.promise();
```

3. Environmental Variables (.env)
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=submissions_management
PORT=3000
```

4. Create uploads directory:
```bash
mkdir uploads
```

## Database Schema

### Assignment table
```sql
CREATE TABLE assignments (
    assignment_id INT NOT NULL AUTO_INCREMENT,
    assignment_title VARCHAR(255) NOT NULL,
    module_name VARCHAR(255) NOT NULL,
    due_date DATE NOT NULL,
    image_filepath VARCHAR(255),
    vcpu_value INT NOT NULL,
    memory_value INT NOT NULL,
    PRIMARY KEY (assignment_id)
);
```

### Student submission table
```sql
CREATE TABLE assignments (
    assignment_id INT NOT NULL AUTO_INCREMENT,
    assignment_title VARCHAR(255) NOT NULL,
    module_name VARCHAR(255) NOT NULL,
    due_date DATE NOT NULL,
    image_filepath VARCHAR(255),
    vcpu_value INT NOT NULL,
    memory_value INT NOT NULL,
    PRIMARY KEY (assignment_id)
);
```

## Running the server
```bash
node index.js
```

