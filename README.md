# Step 1: Create virtual environment

```bash
py -m venv venv
```
# Step 2: Activate virtual environment

## 👉 For Linux / Mac

```bash
source venv/bin/activate
```

## 👉 For Windows (PowerShell)

```bash
venv\Scripts\Activate
```

## 👉 For Windows (CMD)

```bash
venv\Scripts\activate.bat
```

# Step 3: Install required package

```bash
pip install tiktoken
```

# Step 4: Save all installed dependencies

```bash
pip freeze > requirements.txt
```

# Step 5: Install dependencies from requirements.txt (on any machine)

## Make sure virtual environment is activated before running this

```bash
pip install -r requirements.txt
```
# Step 6: Verify installed packages

```bash
pip list
```
