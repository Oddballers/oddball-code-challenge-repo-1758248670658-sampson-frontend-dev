# oddball-code-challenge-repo-1758248670658-sampson-frontend-dev

# Coding Challenge

## Problem Description
Hello Bryce! This coding challenge is designed for a frontend dev position and is set at a junior level. You will be tasked with building a simple React application that displays a list of users.

## Requirements
- Create a React application that fetches user data from a provided API endpoint.
- Display the user data in a list format, showing each user's name and email.
- Implement error handling for the API request.
- Style the application using basic CSS for better presentation.

## Technical Specifications  
- Use React version 17 or higher.
- Fetch data using the Fetch API.
- The application should be responsive and visually appealing.
- You have 90 minutes to complete the challenge.

## Starter Files

### File 1: `App.js`
```javascript
import React, { useEffect, useState } from 'react';
import './App.css';

function App() {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(response => response.json())
      .then(data => {
        setUsers(data);
      })
      .catch(err => {
        setError('Failed to fetch users');
      });
  }, []);

  return (
    <div className="App">
      <h1>User List</h1>
      {error && <p className="error">{error}</p>}
      <ul>
        {users.map(user => (
          <li key={user.id}>
            <h2>{user.name}</h2>
            <p>{user.email}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;
```

### File 2: `App.css`  
```css
.App {
  text-align: center;
  font-family: Arial, sans-serif;
}

h1 {
  color: #333;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  background: #f4f4f4;
  margin: 10px;
  padding: 15px;
  border-radius: 5px;
}

.error {
  color: red;
}
```

### File 3: `index.js`
```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness: The application should fetch and display user data properly.
- Error Handling: Proper handling of API errors should be implemented.
- Code Quality: Code should be clean, well-organized, and easy to read.
- Responsiveness and Styling: The application should look good on various screen sizes.

## Submission Instructions
Please submit your completed code as a zipped folder containing all the files. Make sure to include a README file with instructions on how to run your application. The submission should be in a .zip format.