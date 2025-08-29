# Contact Book Application

A React-based contact management application with Redux Toolkit and async operations.

## Features

- Add, delete, and search contacts
- Async operations with loading states and error handling
- Memoized selectors for performance optimization
- Form validation with Formik and Yup
- Modern UI with CSS modules

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Set up MockAPI.io backend

1. Go to [mockapi.io](https://mockapi.io) and sign up with your GitHub account
2. Create a new project
3. Create a resource called "contacts" with the following fields:
   - `name` (String, required)
   - `phoneNumber` (String, required)
4. Copy your API endpoint URL

### 3. Configure API endpoint

Update the `API_BASE_URL` in `src/config/api.js` with your mockapi.io endpoint:

```javascript
const API_BASE_URL = "https://your-project-id.mockapi.io";
```

### 4. Run the application

```bash
npm run dev
```

## Project Structure

```
src/
├── components/
│   ├── App.jsx              # Main application component
│   ├── Contact/             # Individual contact display
│   ├── ContactForm/         # Contact creation form
│   ├── ContactList/         # List of contacts
│   └── SearchBox/           # Contact search functionality
├── redux/
│   ├── contactsOps.js       # Async operations (API calls)
│   ├── contactsSlice.js     # Contacts state management
│   ├── filtersSlice.js      # Filter state management
│   └── store.js            # Redux store configuration
└── helpers/
    └── formSchema.js        # Form validation schema
```

## Redux State Structure

```javascript
{
  contacts: {
    items: [],        // Array of contacts
    loading: false,   // Loading state
    error: null       // Error state
  },
  filters: {
    name: ""          // Search filter
  }
}
```

## Contact Model

The application expects contacts to have the following structure:

```javascript
{
  id: "1",
  name: "John Doe",
  phoneNumber: "111-11-11",
  createdAt: "2025-08-28T15:31:40.938Z"
}
```

## Async Operations

- `fetchContacts` - GET request to retrieve all contacts
- `addContact` - POST request to create a new contact
- `deleteContact` - DELETE request to remove a contact

All operations include proper error handling and loading states.
