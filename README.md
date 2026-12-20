# Selenium Python Tests

Selenium WebDriver + Python + Pytest practice repository by Varikuppala Sai Krishna, Fresher QA Engineer based in Hyderabad, India.

## What this repository covers
- Login tests: valid login, invalid password, empty fields and error-message validation
- Search tests: keyword search, no-results handling and result verification
- Form validation tests: required fields, invalid email format and boundary values
- Smoke tests: quick checks that key pages load and main user flows work

## Tech stack
- Python
- Selenium WebDriver
- Pytest
- Page Object Model (learning)

## Setup
1. Clone this repository.
2. Install dependencies:

```bash
pip install selenium pytest
```

3. Make sure a compatible browser driver is available (Selenium Manager can handle drivers in recent Selenium versions).

## Run tests

```bash
pytest -v
```

Run a single test file:

```bash
pytest -v tests/test_login.py
```

## Sample test structure

```text
selenium-python-tests/
  tests/
    test_login.py
    test_search.py
    test_form_validation.py
    test_smoke.py
  pages/
    login_page.py
    search_page.py
  conftest.py
  requirements.txt
  README.md
```

Example test idea:

```python
def test_valid_login(driver):
    driver.get("https://example.com/login")
    # enter valid credentials, submit, and assert the dashboard is visible
```

## Learning goals
- Write readable, maintainable automation tests
- Use explicit waits instead of fixed sleeps
- Build towards a Selenium automation framework with reporting
