# oddball-code-challenge-repo-1754930913782

# Coding Challenge

## Problem Description
You are tasked with building a simple form management system for a federal website. The system will allow users to create, validate, and submit forms dynamically. The forms will consist of various input types (text, number, email, checkbox, etc.) that will be rendered based on a JSON schema. The user experience should be intuitive, and the application must comply with accessibility standards (WCAG, Section 508).

## Requirements
1. **Frontend Development**:
   - Create reusable React components for different form elements (TextInput, Checkbox, Select, etc.).
   - Implement a form builder that takes a JSON schema as input and generates the corresponding form dynamically.
   - Manage form validation based on the schema (required fields, data types, etc.).
   - Ensure all components are accessible.

2. **Backend Development**:
   - Set up a Ruby on Rails API to manage form submissions.
   - Implement endpoints for creating, retrieving, and validating forms.
   - Ensure secure API endpoints with appropriate authentication.
   - Return validation errors from the API if form submission fails.

3. **Testing**:
   - Write unit tests for both frontend components and backend API endpoints.
   - Ensure that all tests pass before submission.

## Technical Specifications
- **Frontend**: React (version 17 or higher), JavaScript (ES6+)
- **Backend**: Ruby on Rails (version 6 or higher)
- **Database**: SQLite for local development (can be changed to PostgreSQL in production)
- **Cloud Deployment**: Optional (AWS or Heroku)
- **Testing Framework**: Jest for React, RSpec for Rails
- **Accessibility**: Follow WCAG, Section 508 guidelines

## Evaluation Criteria
- Code Quality: Clean, modular, and well-documented code.
- Functionality: The application should meet all specified requirements and handle edge cases.
- Performance: The application should be optimized for performance and load times.
- Accessibility: The application should comply with accessibility standards.
- Testing: Adequate test coverage with all tests passing.

## Submission Instructions
1. Fork the provided repository (link to be provided).
2. Implement the solution as per the requirements.
3. Regularly commit your changes with meaningful commit messages.
4. Once complete, create a pull request against the main branch of the original repository.
5. Include a README.md file that explains how to set up and run the project, along with any additional notes.

## Starter Code Files
Below are the starter files for you to work with. Please note that there are some bugs included for you to discover and fix.

### `frontend/src/components/FormBuilder.js`
```javascript
import React, { useState } from 'react';
import TextInput from './TextInput';
import Checkbox from './Checkbox';

const FormBuilder = ({ schema }) => {
    const [formData, setFormData] = useState({});

    const handleChange = (e) => {
        setFormData({
            ...formData,
            [e.target.name]: e.target.value,
        });
    };

    const renderField = (field) => {
        switch (field.type) {
            case 'text':
                return <TextInput name={field.name} onChange={handleChange} />;
            case 'checkbox':
                return <Checkbox name={field.name} onChange={handleChange} />;
            default:
                return null;
        }
    };

    return (
        <form>
            {schema.fields.map((field) => (
                <div key={field.name}>
                    {renderField(field)}
                </div>
            ))}
            <button type="submit">Submit</button>
        </form>
    );
};

export default FormBuilder;
```

### `frontend/src/components/TextInput.js`
```javascript
import React from 'react';

const TextInput = ({ name, onChange }) => {
    return (
        <input
            type="text"
            name={name}
            onChange={onChange}
            required
        />
    );
};

export default TextInput;
```

### `frontend/src/components/Checkbox.js`
```javascript
import React from 'react';

const Checkbox = ({ name, onChange }) => {
    return (
        <input
            type="checkbox"
            name={name}
            onChange={onChange}
        />
    );
};

export default Checkbox;
```

### `backend/app/controllers/forms_controller.rb`
```ruby
class FormsController < ApplicationController
    def create
        # Simulate saving form data to the database
        form_data = params.require(:form).permit(:name, :email)
        # Validate data here
        render json: { message: 'Form submitted successfully' }, status: :created
    end

    def index
        # Simulate retrieving forms
        render json: { forms: [] }, status: :ok
    end
end
```

### `backend/config/routes.rb`
```ruby
Rails.application.routes.draw do
    resources :forms, only: [:create, :index]
end
```

Good luck with the coding challenge! We look forward to seeing your implementation.