
# 💸 Split & Share

### Smart Expense Management & Bill Splitting System

Split & Share is a responsive web application designed to simplify group expense management. It allows users to add participants, record shared expenses, calculate individual contributions, and track outstanding balances.

## 🚀 Features

- Dynamic participant management
- Group expense tracking
- Equal bill splitting
- Selective participant-based splitting
- Automatic individual share calculation
- Real-time balance calculation
- Expense history and deletion
- Duplicate participant validation
- Indian Rupee (₹) currency support
- Responsive and minimalist user interface

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| React.js | Frontend development |
| JavaScript | Application logic |
| Vite | Build tool |
| HTML5 | Web structure |
| CSS3 | Styling and responsiveness |
| Lucide React | Icons |
| ESLint | Code quality |

## ⚙️ How It Works

1. Add participants to the application.
2. Enter the expense name and amount.
3. Select the person who paid.
4. Select the participants sharing the expense.
5. Calculate individual contributions automatically.
6. View total expenses and individual balances.

## 📊 Calculation Logic

Individual Share = Total Expense / Selected Participants

Net Balance = Total Amount Paid - Individual Expense Share

- Positive balance: Money to receive.
- Negative balance: Money to pay.
- Zero balance: Settled.

## 📁 Project Structure

    Split-and-Share/
    ├── public/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── ExpenseForm.jsx
    │   │   ├── ExpenseList.jsx
    │   │   ├── PersonCard.jsx
    │   │   └── Summary.jsx
    │   ├── App.jsx
    │   ├── App.css
    │   ├── index.css
    │   └── main.jsx
    ├── package.json
    ├── package-lock.json
    ├── vite.config.js
    ├── eslint.config.js
    ├── index.html
    ├── .gitignore
    └── README.md

## 💻 Installation and Setup

Clone the repository:

    git clone https://github.com/Anamika-67/Split-and-Share.git

Navigate to the project directory:

    cd Split-and-Share

Install dependencies:

    npm install

Start the development server:

    npm run dev

Create a production build:

    npm run build

## 🎯 Use Cases

- Friends and group outings
- College students
- Shared accommodation
- Travel and vacations
- Restaurant bill splitting
- Group events

## 🔮 Future Enhancements

- User authentication
- Database integration
- Persistent expense storage
- Payment settlement recommendations
- UPI payment integration
- Expense analytics and visualization
- PDF and CSV report generation
- Shareable expense summaries
- Multi-currency support

## 📌 Current Limitations

The current version is a frontend application.
Expense data is stored in React state and resets
when the page is refreshed.

## 📜 License

This project is intended to be released under
the MIT License.

## 👩‍💻 Developer

Anamika Bhattacharjee

GitHub: https://github.com/Anamika-67

---

Split expenses. Share memories.
