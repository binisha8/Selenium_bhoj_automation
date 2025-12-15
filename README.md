# 🚀 Selenium Bhoj Automation

Automated web testing framework built using **Selenium WebDriver** and **Python**, following the **Page Object Model (POM)** design pattern. This project automates key user workflows of the *Nepali Bhoj Deals* web application such as login, location search, restaurant/food selection, cart operations, checkout, password change, and logout.

---

## 📌 Project Highlights

* ✅ Selenium WebDriver with Python
* ✅ Page Object Model (POM) architecture
* ✅ pytest test framework
* ✅ End‑to‑end functional test scenarios
* ✅ Reusable and maintainable test structure
* ✅ Automated regression-ready setup

---

## 🧠 Automated Test Scenarios

* User Login
* Location Selection
* Restaurant Search
* Food Item Selection
* Add to Cart
* Checkout Flow
* Change Password
* Logout

---

## 📁 Project Structure

```plaintext
Selenium_bhoj_automation/
│
├── install/                # Dependency or driver setup files
├── setup/                  # Browser and test configuration
├── page_objects/           # Page Object classes (locators & actions)
├── test_cases/             # pytest test scripts
├── reports/                # Test execution reports
├── pytest.ini              # pytest configuration file
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

## 🛠️ Prerequisites

Make sure you have the following installed:

* Python **3.8 or above**
* pip (Python package manager)
* Google Chrome browser
* ChromeDriver (compatible with Chrome version)

> Ensure `chromedriver` is added to your system PATH or configured in the setup folder.

---

## 📦 Installation Steps

Clone the repository:

```bash
git clone https://github.com/binisha8/Selenium_bhoj_automation.git
cd Selenium_bhoj_automation
```

Install required Python packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run Tests

Run all test cases:

```bash
pytest
```

Run a specific test file:

```bash
pytest test_cases/test_login.py
```

---

## 🧩 Sample Test Case

```python
def test_login_valid_user(browser):
    login = LoginPage(browser)
    login.open()
    login.login("user@example.com", "password")
    assert login.is_login_successful()
```

---

## 📊 Test Reports

* Execution results are stored in the `reports/` directory
* pytest configurations can be extended for HTML or JUnit reports

---

## 🔍 Design Pattern Used

### Page Object Model (POM)

* Separates test logic from UI locators
* Improves code reusability
* Simplifies maintenance when UI changes

---


## 📜 License

This project is open‑source and available for learning and educational purposes.


---

⭐ If you find this project helpful, don’t forget to star the repository!
